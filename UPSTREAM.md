# Upstream source and versions

## Home Assistant integration

- Upstream repository: https://github.com/home-assistant/core
- Source path: `homeassistant/components/airzone/`
- Source tag used in this candidate: `2026.11.3`
- Source commit: `92da9f154079459b9e547126f9bd9fce726de16a`
- Integration manifest in upstream: `requirements: ["aioairzone==1.0.5"]`

The GitHub repository does not expose a `2026.11.4` tag in its release/tag listing at the time this candidate was assembled. The available November stable tag used for this candidate is `2026.11.3`. Confirm the user's exact Core version from Settings > About before installing.

## Python client

- Project: https://github.com/Noltari/aioairzone
- Release: https://github.com/Noltari/aioairzone/releases/tag/1.0.5
- Exact manifest requirement: `aioairzone==1.0.5`
- The `aioairzone 1.0.5` project metadata declares `aiohttp` as its runtime dependency.

## Licensing

The Home Assistant Core integration source is redistributed under Apache License 2.0; see [LICENSE](LICENSE). The client library is separately maintained by Noltari and is installed as a dependency rather than copied into this repository.
