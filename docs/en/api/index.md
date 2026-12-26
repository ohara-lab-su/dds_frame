# API Reference

Import the following classes from `dds_frame`. The device object defines
the operations. Match the DDS domain on all participants (default 0).

| Class | Purpose |
| --- | --- |
| `DeviceServer(name, device)` | Serve the device's public methods. Set `allowed_methods` to expose a subset. |
| `DeviceClient(name)` | Call a named operation synchronously. The default timeout is five seconds. |
| `AsyncDeviceClient(name)` | Await the result of a named operation without blocking the event loop. |
| `Publisher(topic)` | Send a MessagePack-compatible value with `publish(value)`. |
| `Subscriber(topic)` | Read the next value with `receive(timeout=...)`. |

See the [generated module reference](modules.rst) for signatures and defaults.
