# ScenarioPlayer のライフタイム管理と op 遷移を修正する

- Created: 2026-08-27
- Completed: {YYYY-MM-DD}
- Branch: feature/refactor-scenario-player-lifetime-and-state
- Polished: 2026-11-30

## 目的

`ScenarioPlayer` に以下の問題があり、シナリオが仕様通りに進まない / 破棄後のオブジェクトを触るリスクを孕む。
まとめて修正する。

- `DoNext` の `boost::asio::post`、`OP_SLEEP` の `async_wait`、`OP_EXIT` の `Close` コールバックが raw `this` キャプチャ
- OP_EXIT の case で `return` せず末尾の `Next(client_id)` に落ちて次 op が実行される
- OP_DISCONNECT / OP_RECONNECT を投げっぱなしで完了を待たずに次 op に進む
- `Play(client_id, ...)` を既に動作中の client に対して呼ぶと、既存の DoNext post が残って二重発火する
- OpSleep の `engine_() % (op.max_time_ms - op.min_time_ms + 1)` は `min > max` のとき、
  `max - min + 1` が 0 になれば剰余の第二引数が 0 で UB、0 未満なら [min, max] の範囲外の値になる

## 現状

`src/scenario_player.h` の該当箇所。

- `DoNext` は `boost::asio::post(*config_.ioc, std::bind(&ScenarioPlayer::OnNext, this, client_id));` として raw `this` を bind
- `OP_SLEEP` は `info.timer.async_wait([this, client_id](...) { ... Next(client_id); });` として raw `this` をキャプチャ
- `OP_EXIT` の case は `(*config_.vcs)[client_id]->Close([this, client_id](std::string message) {...});` として
  raw `this` をキャプチャし、`break;` するのみ。switch を抜けて末尾の `Next(client_id)` に到達し、次 op を実行してしまう
- `OP_DISCONNECT` / `OP_RECONNECT` も `(*config_.vcs)[client_id]->Close();` / `Connect();` を呼んで `break;` するのみで、
  実際の切断・接続完了を待たない
- `Play` は `timer.cancel();` を呼ぶが、既に `boost::asio::post` されている DoNext は cancel できず、次サイクルで二重発火する。
  `OnNext` の `OP_PLAY_SUB_SCENARIO` は `sub_scenario_[op.name]->Play(...)` を呼び、親の `loop_op_index` により
  同じ sub-scenario へ `Play` が繰り返し呼ばれるため、この二重発火の経路は実際に踏む
- 生成側の `src/zakuro.cpp` は `ScenarioPlayer scenario_player(spc);` としてスタック上に構築しており、
  `enable_shared_from_this` による寿命保証を使うには所有権の変更が必要
- `src/fake_audio_key_trigger.h` は `ScenarioPlayer* sp_;` として ScenarioPlayer を raw ポインタで保持している

## 設計方針

- `ScenarioPlayer` を `std::enable_shared_from_this<ScenarioPlayer>` にし、コールバック内では `weak_from_this()` を
  lock して有効時のみ実行する (無効なら何もしない) ことで寿命を保証する
- プレイヤー本体は `src/zakuro.cpp` で `std::make_shared<ScenarioPlayer>(spc)` により shared_ptr 管理にする
  (`enable_shared_from_this` は shared_ptr 管理されたオブジェクトでのみ機能する。スタック構築のままだと
  `weak_from_this()` は常に空になり、post / async_wait / Close / Connect コールバックが一切発火しない)
- `src/fake_audio_key_trigger.h` の `ScenarioPlayer* sp_` は `std::weak_ptr<ScenarioPlayer>` に変更し、
  `boost::asio::post` するラムダ内で `sp_.lock()` してから `PauseAll()` / `ResumeAll()` を呼ぶ
  (lock が空なら何もしない)
  - `std::shared_ptr` にしない理由: FakeAudioKeyTrigger が ScenarioPlayer の寿命を延ばすと、
    宣言順序の変更で io_context より後に ScenarioPlayer が残り、`ClientInfo::timer` が破棄済みの
    io_context を触る経路ができるため
  - `sub_scenario_` は既に `std::shared_ptr<ScenarioPlayer>` なのでそのまま
  - `FakeAudioKeyTrigger` のスレッドと破棄順序の UAF は `issues/closed/0005-bug-fake-audio-key-trigger-lifetime.md`
    で対応済み (2026-09-25)。本 issue ではポインタの種類の変更のみを行う
  - `issues/0054-remove-keyboard-number-voice.md` は `FakeAudioKeyTrigger` 自体を削除する。
    0054 が先に実装された場合は `sp_` の変更は不要になるため、実装時に 0054 の状態を確認する
- OP_EXIT の case では `Next(client_id)` に到達しないよう `return;` する
  (`paused = true;` を立てる案は、`ResumeAll` が `paused` を false にして OP_EXIT を再実行する点で
  `return` と同じ結果になり、状態を増やす利点がないため採らない。再実行時の `Close` は
  「already closed」で即座に完了し、`exit` は既に真のため実害はない)
- OP_DISCONNECT / OP_RECONNECT は切断・接続完了のコールバックで次 op に進む設計に変更する。
  コールバックを登録したら `break;` ではなく `return;` して末尾の `Next(client_id)` に落ちないようにする
  - 切断完了は `VirtualClient::Close(std::function<void(std::string)>)` のコールバック
    (`OnDisconnect` から呼ばれる) を使う
  - 接続完了のコールバックは `VirtualClient` に追加する。`Connect(std::function<void(std::string)> on_connect = nullptr)`
    を追加し、`on_connect_` をメンバに保持して `OnSetOffer` で通知したらクリアする
    - `on_connect` が nullptr でないときだけ `on_connect_` に登録する。引数無しの `Connect()` は `OnDisconnect` から
      内部で呼ばれるため、そこで保留中の `on_connect_` を消すと再接続後の通知が失われる
    - `OnSetOffer` は Sora C++ SDK が offer を受信して remote description を設定した後に 1 接続につき 1 回だけ呼ぶ
      (`issues/0024-refactor-virtual-client-state-machine.md` の `Connected` 遷移と同じトリガー)。
      接続完了は「offer を受信した状態」を指し、ICE 接続の確立や DataChannel の開通は待たない
    - 接続要求の後に `OnSetOffer` を経ずに `OnDisconnect` が来た場合も、`on_connect_` を失敗メッセージ付きで
      通知してクリアする。通知しないと OP_RECONNECT でシナリオが止まったままになり、`--duration` の
      Exit に到達せずプロセスが終了しなくなる
    - `issues/0024` が先に実装された場合も、`on_connect_` の通知は `State::Connected` への遷移と同じ位置に置く。
      0025 が先に実装された場合は 0024 側で `on_connect_` の通知を残すこと
- `Play` は client 毎の世代番号 (generation counter) を持たせ、再起動時に世代を更新してから op を再開する。
  `Next` / `DoNext` / `OnNext` は世代番号を受け渡し、`OnNext` の先頭で現在の世代と不一致なら return する
  (二重発火の防止)。`OP_SLEEP` の `async_wait` ハンドラと、OP_DISCONNECT / OP_RECONNECT / OP_EXIT の
  コールバックも世代番号を捕獲し、不一致なら何もしない (OP_EXIT は `exit` も更新しない)
  - 世代番号を更新するのは `Play` だけにする (`PauseAll` / `ResumeAll` は更新しない)
  - 起動時の `Play` は `ioc.run()` 開始前、以降の `Play` とコールバックは io_context スレッド上で実行されるため、
    世代番号の読み書きに競合は生じない (atomic は不要)
- OpSleep の `min > max` は、登録時 (`ScenarioData::Sleep`) に `assert(min_time_ms <= max_time_ms)` を置き、
  実行時は `min_time_ms > max_time_ms` なら 2 値を入れ替えて `[lo, hi]` (`lo = min(min,max)`,
  `hi = max(min,max)`) の一様乱数にする。assert は NDEBUG ビルドで無効になるため、実行時の入れ替えを併用する
  (assert を使うため `src/scenario_player.h` に `<cassert>` を追加する)
  - 入れ替えにより `hi - lo + 1` は 1 以上になり、剰余の第二引数が 0 になる経路も無くなる

## 完了条件

- `ScenarioPlayer` に raw `this` キャプチャが 0 件になること
  (post / async_wait / Close / Connect コールバックのすべて。新規に追加するコールバックも含む)
- `ScenarioPlayer` の生成が shared_ptr 管理になり、`FakeAudioKeyTrigger` が ScenarioPlayer の raw ポインタを
  保持しないこと
- OP_EXIT の case が末尾の `Next(client_id)` に到達しないこと (コード上で確認する)。ログでは
  `Client <id> exited:` が client 毎に 1 回だけ出力されることを確認する
- OP_DISCONNECT / OP_RECONNECT の後、切断・接続完了のコールバックを受けてから次 op に進むこと
  (コード上で確認する。実バイナリで観測できる範囲の検証は `issues/0043-test-add-e2e-coverage.md` に委ねる)
- 接続に失敗した場合も OP_RECONNECT でシナリオが止まらず次 op に進むこと (コード上で確認する)
- `Play` を再度呼んでも二重発火しないこと
- OpSleep に `min > max` を渡しても UB を踏まず、待機時間が `[min(min,max), max(min,max)]` の範囲に収まること
