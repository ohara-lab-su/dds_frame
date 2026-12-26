# dds_frame Documentation

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/dds_frame/en/index.html)
[![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/dds_frame/ja/index.html)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fdds_frame-181717?logo=github)](https://github.com/ohara-lab-su/dds_frame/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/dds_frame/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

A DDS-native distributed communication frame independent of ROS 2. It provides request/reply and publish/subscribe. Participants are peers, allowing server-to-server communication.

Use RPC when a caller needs the result of a particular operation.
For example, `client.increment(2)` returns the new counter value.
Use Publish/Subscribe when several participants need the same stream of
updates. The two patterns share a DDS domain but can run independently.

```{toctree}
:maxdepth: 2
:caption: Contents

guide/install
guide/rpc
guide/pubsub
design
compatibility
api/index
api/modules
```

