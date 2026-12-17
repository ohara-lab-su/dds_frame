# Compatibility and limitations

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/dds_frame/en/compatibility.html)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://ohara-lab-su.github.io/dds_frame/ja/compatibility.html)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fdds_frame-181717?logo=github)](https://github.com/ohara-lab-su/dds_frame/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/dds_frame/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

## Timeouts

Version 0.0.2 uses `Optional[float]` for both timeout annotations. The Python
3.10 minimum and the following behavior are unchanged.

| Method | Omitted or `None` | Seconds | On expiry |
| --- | --- | --- | --- |
| `DeviceClient.call()` | Client setting (default 5 seconds) | Positive | `RequestTimeout` |
| `Subscriber.receive()` | Wait indefinitely | Nonnegative. Zero polls without waiting. | `TimeoutError` |

Out-of-range values raise `ValueError`. `AsyncDeviceClient` delegates to the
synchronous client and uses the same timeout settings.

| Feature | 0.0.2 |
| --- | --- |
| Native DDS RPC and Pub/Sub | Package-specific topic conventions |
| CycloneDDS Python | Default backend |
| Fast DDS Python and DDS Security | Unsupported |
| ROS 2 topics, services and actions | Unsupported |
| C++ and other languages | Matching IDL and MessagePack conventions required. Untested. |

## Operational considerations

- With default QoS, samples sent before discovery completes may be lost.
  An initial RPC may time out.
- Run one server per device name. Multiple servers may execute the same request.
- The client resends a request while awaiting a reply. The server reuses a reply
  for the same sender and request IDs only while it remains cached. An operation
  may already have run when a timeout occurs. Check device state before retrying.
- Restrict published methods explicitly with `allowed_methods`.
- Check network reachability, multicast, firewall rules, domain ID and native
  library availability in the target environment.
- Releasing references with `close()` leaves the timing of resource reclamation
  to Python and the DDS runtime.

## ROS 2 interoperability

ROS 2 uses an RMW abstraction, often backed by DDS. Native DDS topics do not automatically match ROS 2 topics, services or actions: names, IDL type identifiers, encodings and QoS must be compatible. This package does not implement ROS 2 message interoperability.
