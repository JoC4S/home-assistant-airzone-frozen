# Upstream source and versions

## Exact Home Assistant version

The user's installed Home Assistant Core version is **2026.11.3**. This candidate uses the exact official Core tag `2026.11.3`, not an approximate release.

- Upstream repository: https://github.com/home-assistant/core
- Source path: `homeassistant/components/airzone/`
- Source tag: `2026.11.3`
- Source commit: `92da9f154079459b9e547126f9bd9fce726de16a`
- Upstream integration manifest requirement: `aioairzone==1.0.5`

## Python client

- Project: https://github.com/Noltari/aioairzone
- Release: https://github.com/Noltari/aioairzone/releases/tag/1.0.5
- Exact manifest requirement: `aioairzone==1.0.5`
- The `aioairzone 1.0.5` project metadata declares `aiohttp` as its runtime dependency.

## Licensing and attribution

The Home Assistant Core integration source is redistributed under Apache License 2.0; see [LICENSE](LICENSE). Original Home Assistant and Airzone library attribution should be retained. The Airzone client library is installed as a pinned dependency and is not copied into this repository.
