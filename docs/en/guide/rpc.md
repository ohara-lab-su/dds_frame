# RPC

The experimental RPC interface uses the DDS topics
`dds_frame/{name}/request` and `dds_frame/{name}/response`.
Start the counter server from the project root.

```bash
python examples/counter_server.py
```

In a second terminal, run the client.

```bash
python examples/counter_client.py
```

The client connects to `counter` with a ten-second timeout.
`client.increment(2)` adds two and returns the new value. `client.read()`
reads that value without changing it. With a fresh server and one client,
the example prints 2 twice. The counter persists while the server runs.

The generic call is `DeviceClient.call(method, *args, timeout=None, **kwargs)`.
For example, `client.call("read", timeout=2)` waits up to two seconds for the
same value as `client.read()`. The request and reply travel on separate topics.
The server sends exception details without transferring a Python exception class.

Use one server per name and domain. To expose just these two methods,
pass `allowed_methods={"increment", "read"}` to `DeviceServer`. If omitted,
all public callables are available. Arguments and results must be
representable in MessagePack.

A device exception reaches the caller as `RemoteError` with the remote
exception type and message. `RequestTimeout` means no reply arrived in time.
Check the current value before repeating an increment, since the first
request may already have changed it.
