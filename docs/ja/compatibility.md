# 互換性と制約

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/dds_frame/en/compatibility.html)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://ohara-lab-su.github.io/dds_frame/ja/compatibility.html)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fdds_frame-181717?logo=github)](https://github.com/ohara-lab-su/dds_frame/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/dds_frame/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.html)

## タイムアウトの指定

0.0.2 では両メソッドの型注釈を `Optional[float]` に統一しました。
Python 3.10 以上という要件と、次の動作は従来どおりです。

| メソッド | 省略または `None` | 秒数の指定 | 期限切れ |
| --- | --- | --- | --- |
| `DeviceClient.call()` | クライアントの設定値（既定 5 秒） | 正の値 | `RequestTimeout` |
| `Subscriber.receive()` | 無期限に待機 | 0 以上。0 は待たずに受信を試行 | `TimeoutError` |

範囲外の秒数を指定すると `ValueError` が発生します。
`AsyncDeviceClient` も内部で同期クライアントの待ち時間を使います。

| 対象 | 0.0.2 |
| --- | --- |
| DDSネイティブRPC | 独自Topic規約で実装 |
| DDSネイティブPub/Sub | 独自Topic規約で実装 |
| CycloneDDS Python | 初期バックエンド |
| Fast DDS Python | 未対応 |
| ROS 2 Topic | 未対応 |
| ROS 2 Service | 未対応 |
| ROS 2 Action | 未対応 |
| C++/他言語クライアント | IDLとMessagePack規約を合わせれば実装可能。未検証 |
| DDS Security | 未対応 |

## 運用上の注意

- DDS Discoveryが完了する前に送ったデータは既定QoSでは届かない場合があります。RPCもサーバー起動直後の最初の要求はタイムアウトし得ます。
- 同じデバイス名のサーバーが複数あると、同じ要求が複数回実行され得ます。制御系では単一サーバー構成を前提にしてください。
- クライアントは応答を待つ間、同じ要求を再送します。サーバーは送信者 ID と要求 ID が
  一致する応答をキャッシュに保持している間だけ再利用します。タイムアウト後も操作が
  実行済みの可能性があるため、再度指令する前に機器の状態を確認してください。
- 公開対象メソッドは`allowed_methods`で明示的に制限してください。
- DDSの通信可能範囲、マルチキャスト、ファイアウォール、domain ID、ネイティブライブラリの有無は実行環境に依存します。
- `close()`は参照を解放しますが、PythonランタイムやDDSライブラリによる実際のリソース解放タイミングには注意してください。
