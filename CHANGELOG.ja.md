# 変更履歴

[![en](https://img.shields.io/badge/lang-en-red.svg)](CHANGELOG.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](CHANGELOG.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fdds_frame-181717?logo=github)](https://github.com/ohara-lab-su/dds_frame/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/dds_frame/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.html)

## v0.0.4 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.3 (2026-12-22)

- パッケージの `__version__` と `version.py` の `version()` で、
  インストールした配布物の版を取得できる。版番号は pyproject.toml で管理する。
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## 0.0.2

- `DeviceClient.call()` と `Subscriber.receive()` の `timeout` の型注釈を
  `float | None` から `Optional[float]` に変更し、注釈の評価に Python 3.10 の
  Union 演算子を使わないようにしました。指定できる値、待ち時間、例外は変わりません。
  呼び出し側の変更は不要です。配布条件は引き続き Python 3.10 以上です。
- 配布メタデータと `dds_frame.__version__` を `0.0.2` に揃えました。

## 0.0.1（Git タグ）

- 日英 README の検証状況に関する注意書きと `.gitignore` を更新しました。
  実装に変更はなく、配布メタデータと `__version__` は `0.0.0` のままでした。

## 0.0.0

- CycloneDDS依存関係を11系へ変更しました。
- Sphinx/MySTによるGitHub Pagesと日英ナビゲーションを維持しました。
- Subscriberの複数サンプル受信時の取りこぼしを修正しました。
- RPC公開メソッドの明示指定を必須としました。
- DDS Discoveryと実装上の制約を記載しました。
