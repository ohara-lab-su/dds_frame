# dds_frame

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](README.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fdds_frame-181717?logo=github)](https://github.com/ohara-lab-su/dds_frame/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/dds_frame/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)


> **TESTING PHASE — NOT PRODUCTION READY.** Basic functionality has undergone minimal testing, but comprehensive
> verification has not been completed. Reliability under practical operating conditions has not been established.
> This software is not yet intended for production use.

A small DDS communication frame alongside `grpc_frame` and `ese774_frame`. It does not replace the SUSANOO architecture
or impose a uniform device API. Device classes are independent of transport.

- Transparent RPC with `DeviceServer`, `DeviceClient`, and `AsyncDeviceClient`.
- Native DDS pub/sub with `Publisher` and `Subscriber`, independent of RPC.

## Installation

Python 3.10 or later is required. If the package is available on your index, run

```bash
pip install dds-frame
```

[Source installation](https://ohara-lab-su.github.io/dds_frame/en/guide/install.html) ·
[Examples](examples/README.md) · [Design](docs/en/design.md) ·
[Changelog](CHANGELOG.md)

## Timeouts

`client.increment(2, timeout=1.0)` waits up to one second for a reply.
With `timeout=None`, RPC uses the client setting, while
`subscriber.receive()` waits indefinitely.
See [timeout behavior](https://ohara-lab-su.github.io/dds_frame/en/compatibility.html).

**Known limitations:** The wire IDL is not ROS 2 compatible. Strict exactly-once execution is not guaranteed. QoS
configuration and generated device-specific `.pyi` stubs are not yet provided.

## Author

K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp)

K.OHARA (ohara@mat.shimane-u.ac.jp)
