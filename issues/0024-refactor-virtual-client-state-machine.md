# VirtualClient の状態遷移を明示化し raw this キャプチャを修正する

- Created: 2026-08-27
- Completed: {YYYY-MM-DD}
- Branch: feature/refactor-virtual-client-state-machine
- Polished: 2026-11-30
- Updated: 2026-11-30

## 目的

`VirtualClient` は `closing_` / `need_reconnect_` / `on_close_` / `retry_count_` の暗黙の状態機械で動いており、
読解しづらい。加えて次の実害が残っている。

- `OnDisconnect` の `retry_timer_.async_wait` が raw `this` キャプチャで shared_from_this / weak_from_this を使っていない
- `Connect` と `Close` の再入時の遷移が変数の組み合わせで決まっており、コード全体を追わないと分からない

`Close` の 2 段階呼び出しで `std::bad_function_call` を投げる経路は
`issues/closed/0078-bug-duration-exit-abort.md` で修正済み (2026-09-30) である。
本 issue はその修正を退行させない形で状態遷移を `enum class State` に明示化し、raw `this` キャプチャを潰す。

## 現状

### raw this キャプチャ

`src/virtual_client.cpp` の `OnDisconnect` は次のとおり raw `this` をキャプチャしている。

```cpp
retry_timer_.async_wait([this](boost::system::error_code ec) {
  if (ec) {
    return;
  }
  need_reconnect_ = false;
  if (on_close_ == nullptr) {
    Connect();
  }
});
```

`VirtualClient` は `enable_shared_from_this` を継承しているのに `weak_from_this` を使っていない。

タイマーの破棄や `cancel()` は保留中のハンドラを破棄しない。Boost.Asio の `basic_waitable_timer` の
仕様では、キャンセルされたハンドラは `boost::asio::error::operation_aborted` で `io_context` に積まれ、
期限切れ後にキャンセルされたハンドラは成功の error code のまま積まれる。したがってハンドラは
`retry_timer_` より長生きしうる。現行のラムダは `ec` が立っている場合は `this` に触れずに return するが、
`ec` が空のまま発火する経路は `need_reconnect_` の更新と `Connect()` (`shared_from_this()` を
呼ぶ) で `this` を触るため、`VirtualClient` の破棄後に発火すると dangling する。

現行の `Zakuro::Run` は `ioc.run()` から戻った後に `Clear()` してから `vcs` を破棄するため、
現時点では破棄後にハンドラが実行されることはない。`io_context` の実行と破棄の順序が変わると踏む。

なお、`retry_timer_` が `io_context` より長寿命になる UB は
`issues/closed/0007-bug-retry-timer-outlives-io-context.md` で対応済み (2026-09-25) であり、
本 issue の対象外とする。

### 状態機械の暗黙性

`Close` / `Connect` / `OnDisconnect` の相互作用が変数の組み合わせで動作しており、
どの状態遷移が有効かがコード全体を追わないと分からない。テストも書けない。

### 修正済み: bad_function_call の経路

`issues/closed/0078-bug-duration-exit-abort.md` で `Close` の `on_close` 呼び出しにガードが入り、
引数無し `Close()` で空の `std::function` を呼ばなくなった。現行の `src/virtual_client.cpp` の
`Close` は `already closing` と `already closed` のどちらの経路も `on_close != nullptr` を
確認してから呼ぶ。

```cpp
if (closing_) {
  if (on_close_ == nullptr) {
    on_close_ = on_close;
  } else if (on_close != nullptr) {
    on_close("already closing");
  }
  return;
}
if (signaling_) {
  closing_ = true;
  on_close_ = on_close;
  signaling_->Disconnect();
} else if (on_close != nullptr) {
  on_close("already closed");
}
```

`on_close_` の登録と `signaling_` の有無による分岐はこのまま残す。リファクタでガードを外さないこと。

## 設計方針

- `enum class State { Idle, Connecting, Connected, Closing };` を導入し、遷移を明示化する
  - 状態を表す `closing_` は State に置き換える。`need_reconnect_` は「Closing 中の再接続要求」、
    `retry_count_` は「接続失敗回数のカウンタ」として残す
  - `State` を変更するのは `Connect` / `Close` / `OnSetOffer` / `OnDisconnect` だけにする。
    これらはすべて `io_context` 上で実行される (`OnSetOffer` と `OnDisconnect` は Sora C++ SDK が
    `io_context` に post する)
  - `Connected` への遷移トリガーは `OnSetOffer` とする。`SoraSignalingObserver` に接続完了専用の
    コールバックは無い。`OnNotify` の `connection.created` は接続完了の通知だが、次の理由で
    状態遷移のトリガーには使わない
    - 他クライアントの接続でも届く (現行の `OnNotify` のコメントが「他人が接続された時も
      リセットされる」と述べている)
    - Sora の `signaling_notify` 設定 (sora.conf の `signaling_notify = false` や認証ウェブフックの
      戻り値) で送られなくなりうる
    - データチャネルシグナリング時は `OnNotify` が PeerConnection のシグナリングスレッドで動くため、
      状態を触るには排他制御が要る
  - `OnSetOffer` は Sora C++ SDK がサーバから受信した offer を setRemoteDescription した後に
    1 接続につき 1 回だけ呼ぶ。answer 送信と ICE 接続確立より前なので、`Connected` は
    「offer を受信してトラックを追加できる状態」を意味し、ICE 接続の確立を意味しない。
    ICE 接続の確立を待つ処理は本 issue の `Connected` を代用にしないこと
- `OnDisconnect` の `async_wait` を
  `[weak = weak_from_this()](auto ec) { auto self = weak.lock(); if (!self) return; ... }` に変更する
- 状態遷移表を以下に明記し、実装時には同じ表をコード内のコメントにも残す

### 状態遷移表

| 遷移元 | イベント | 遷移先 | 補足 |
| --- | --- | --- | --- |
| Idle | `Connect()` | Connecting | `retry_timer_` を cancel し、`SoraSignaling` を作成して接続を開始する |
| Idle | `Close(callback)` | Idle (遷移なし) | `signaling_` が無いため切断する対象が無い。callback があれば `already closed` を即座に通知する (OP_EXIT はこの通知で終了判定を行う)。`retry_timer_` は止めない |
| Connecting | `OnSetOffer` | Connected | offer を受信してトラックを追加できる状態にする |
| Connecting / Connected | `Close(callback)` | Closing | `on_close_` を登録して `Disconnect()` する |
| Connecting / Connected | `Connect()` | Closing | `need_reconnect_ = true` にして `Disconnect()` する (再接続要求) |
| Connecting / Connected | 予期しない `OnDisconnect` | Idle | `retry_count_ < max_retry` なら `retry_count_` を増やし、`retry_timer_` で待機する |
| Closing | `Close(callback)` | Closing (遷移なし) | `on_close_` が空なら登録し、登録済みなら `already closing` を通知する。引数無し `Close()` は no-op |
| Closing | `Connect()` | Closing (遷移なし) | `need_reconnect_ = true` にして再接続要求を記録する |
| Closing | `OnDisconnect` | Connecting / Idle | `need_reconnect_` が真かつ `on_close_` が空なら `Connect()` して Connecting。それ以外は Idle。`on_close_` があればメッセージを通知して破棄する |
| Idle (retry 待機中) | `retry_timer_` 発火 | Connecting | `State == Idle` のときだけ `Connect()` する。期限切れ済みのハンドラは cancel で止まらず成功の error code で発火するため、State で判定する |

- `on_close_` は `Closing` への遷移時だけ設定し、`OnDisconnect` で通知したら null にする
- `Idle` では `signaling_` が無いため `OnSetOffer` と `OnDisconnect` は発生しない
- `SendMessage` の `closing_` 判定は `State == Closing` に置き換える (`State != Idle` にすると
  Connecting / Connected で送信しなくなり、現行の挙動が変わる)
- `OnNotify` の `connection.created` では `retry_count_` を 0 にする (現行どおり。状態は変えない)。
  データチャネルシグナリング時は `OnNotify` が PeerConnection のシグナリングスレッドで動くため
  `retry_count_` の読み書きには競合が残るが、本 issue では扱わない
- `Clear()` は `io_context` の `run()` が戻った後の破棄専用で、`retry_timer_` の停止と `signaling_` の
  解放だけを行う。状態は変更しない (直後に `VirtualClient` が破棄されるため)
- 状態遷移の単体テストは追加しない。C++ 単体テスト基盤 (GoogleTest / doctest / Catch2 のいずれか) の導入は
  issues/0043 から外れ、issues/0066 で CTest を撤去してテストは実バイナリを起動する pytest に一本化する
  方針になった。pytest からは `VirtualClient` の内部状態を観測できないため単体テストは対象外とする
- 実バイナリ経由で観測できる範囲 (切断と再接続の挙動) の検証は issues/0043 の項目 3 に委ねる

## 完了条件

- `Close` を任意の順序で複数回呼んでも `std::bad_function_call` が投げられないこと
  (`issues/closed/0078-bug-duration-exit-abort.md` で対応済み。リファクタで退行させないこと)
- `retry_timer_` のコールバックが raw `this` を保持しないこと
- `closing_` メンバが削除され、状態が `State` で表現されていること
- 状態遷移表 (上記) の遷移が `State` として実装され、コード内のコメントにも明記されていること
  (遷移そのものを検証する単体テストは C++ 単体テスト基盤の撤去 (issues/0066) により追加できないため対象外。
  実バイナリ経由で観測できる範囲は issues/0043 の項目 3 が扱う)
- `python3 run.py build <target>` が成功すること (CI は `ubuntu-24.04_x86_64` と `macos_arm64` をビルドする)
