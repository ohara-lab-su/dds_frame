# Architecture

`dds_frame` provides remote device calls and data distribution over DDS topics.
A DomainParticipant joins the DDS domain. The device class defines the same
methods, arguments and results for local and remote use. DDS discovery alone
does not provide multi-hop routing.


## Current limitations

This initial implementation uses native CycloneDDS participants and provides synchronous RPC and pub/sub. It does not implement DDS routing, automatic cross-domain bridging, ROS 2 Service/Action interoperability, or OMG DDS-RPC. Exactly one RPC server per device name is assumed. By default, the server exposes all public callables. Set `allowed_methods` to restrict access. Discovery is asynchronous; requests sent before endpoint matching may be lost under volatile QoS. MessagePack payloads are opaque bytes rather than fully typed DDS data models.

## Request handling

`DeviceServer.serve_once()` processes requests in sequence. A client may
resend a request before the reply arrives. The server reuses the reply
while the sender and request IDs remain in its cache (4,096 entries by
default). Eviction or a server restart removes that protection. A timeout
leaves the outcome unknown.

`AsyncDeviceClient` runs the synchronous call with `asyncio.to_thread`.
The caller can await the result while the event loop handles other work.
The server still invokes each device method synchronously.
