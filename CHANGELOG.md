# Changelog

[![en](https://img.shields.io/badge/lang-en-red.svg)](CHANGELOG.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](CHANGELOG.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fdds_frame-181717?logo=github)](https://github.com/ohara-lab-su/dds_frame/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/dds_frame/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

## v0.0.4 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.3 (2026-12-22)

- Exposed the installed distribution version through the package
  `__version__` and `version.py`'s `version()`. Manage the version in
  pyproject.toml.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## 0.0.2

- Changed the `timeout` annotations on `DeviceClient.call()` and
  `Subscriber.receive()` from `float | None` to `Optional[float]` to avoid
  evaluating the Python 3.10 union operator at import time. Accepted values,
  wait times and exceptions are unchanged. Existing calls need no changes.
  The package still requires Python 3.10 or later.
- Set both the distribution version and `dds_frame.__version__` to `0.0.2`.

## 0.0.1 (Git tag)

- Updated the testing notice in both READMEs and added `.gitignore`.
  The implementation was unchanged. The distribution metadata and
  `__version__` still reported `0.0.0`.

## 0.0.0

- Updated CycloneDDS dependency to 11.0.1 or later, below 12.
- Kept Sphinx/MyST GitHub Pages workflow and bilingual navigation.
- Fixed dropped samples in pub/sub subscriber and removed unused RPC response cache.
- Require explicit RPC method allowlist.
- Documented implementation limits and DDS discovery considerations.
