# RPC

サーバー: `python examples/counter_server.py`、別プロセスでクライアント: `python examples/counter_client.py`。

`DeviceClient.call(method, *args, timeout=None, **kwargs)`で呼び出します。`DeviceServer(name, device, allowed_methods={"increment", "read"})` と指定すると、この2操作だけを公開します。省略時は公開の呼び出し可能な属性すべてが対象です。

返り値・引数はMessagePack対応型を使用してください。通信タイムアウトは`RequestTimeout`、デバイス側例外は`RemoteError`です。サーバー側の例外クラス自体は転送しません。

RPCはDDS標準のServiceではなく、独自のRequest/Response Topicを用いるプロトコルです。複数サーバーを同名で動かさないでください。


## カウンターの値を確認する

クライアントは `counter` に対して10秒間応答を待ちます。
`client.increment(2)` は加算後の値を返し、`client.read()` は値を変えずに読み出します。
起動直後のサーバーにクライアントが1回だけ接続した場合、どちらの出力も 2 です。
サーバーを起動したまま再実行すると前回の値から加算します。
タイムアウト時は、再度加算する前に値を読み出してください。
