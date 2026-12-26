# dds_frame ドキュメント

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/dds_frame/en/index.html)
[![ja](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/dds_frame/ja/index.html)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fdds_frame-181717?logo=github)](https://github.com/ohara-lab-su/dds_frame/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/dds_frame/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.html)

DDSネイティブの分散通信フレームです。ROS 2には依存しません。RPCとPublish/Subscribeを提供します。DDSのParticipantは対等であり、サーバー間通信も実現できます。

操作の結果を呼び出し元で受け取る場合は RPC を使います。
例えば `client.increment(2)` は加算後のカウンターの値を返します。
複数の参加者に状態の変化を配信する場合は Publish/Subscribe を使います。
同じ DDS ドメインで両方を独立に利用できます。

```{toctree}
:maxdepth: 2
:caption: 目次

guide/install
guide/rpc
guide/pubsub
design
compatibility
api/index
api/modules
```
