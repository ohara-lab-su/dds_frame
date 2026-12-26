# Publish/Subscribe

先に`python examples/subscriber.py`を起動し、別プロセスで`python examples/publisher.py`を起動します。

`Publisher(topic).publish(value)`で配信し、`Subscriber(topic).receive(timeout=...)`で受信します。Topic名は`dds_frame/pubsub/`を接頭辞としてDDSに登録します。

初期実装ではDDS QoSの詳細設定を公開していません。遅れて参加したSubscriberに過去のサンプルが届く保証はありません。リアルタイム制御への利用ではDeadline、Reliability、Durabilityなどの明示的な設計が必要です。

## 配信する値と待ち時間

配布例は既定ドメインの `counter/state` を使います。
送信側は `{"value": 0}` から `{"value": 9}` までを1秒間隔で配信します。
受信側は受け取った辞書を表示し、送信終了後も次の値を待ちます。

`receive()` は時間制限なしで待ちます。`timeout` は秒単位で、0 なら直ちに確認します。
指定時間内に値を取得できないと `TimeoutError` が発生します。
