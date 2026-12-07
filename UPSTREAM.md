# Upstream source and versions

## Home Assistant integration

- Reference Home Assistant Core version: **2026.11.3**.
- Upstream repository: https://github.com/home-assistant/core
- Source path: `homeassistant/components/airzone/`
- Source tag: `2026.11.3`
- Source commit: `92da9f154079459b9e547126f9bd9fce726de16a`

The integration is copied into `custom_components/airzone/` without changing its `airzone` domain. Its library imports have been redirected to the private vendored package documented below.

## Vendored Airzone client

- Project: https://github.com/Noltari/aioairzone
- Upstream release: `1.0.5`
- Source path: https://github.com/Noltari/aioairzone/tree/1.0.5/aioairzone
- Private package namespace: `custom_components.airzone.vendor.aioairzone_frozen`
- Original source modules and relative imports are retained.
- The package's `py.typed` marker is retained.
- The original Apache-2.0 license is included as `custom_components/airzone/vendor/aioairzone_frozen/LICENSE`.

The vendored client imports `aiohttp` and `packaging`. These are supplied by the Home Assistant Core runtime rather than installed as a separate copy for Airzone. The upstream library's own `aiohttp` dependency is therefore satisfied by Home Assistant's shared runtime. Home Assistant Core 2026.11.3 also includes `packaging` in its package constraints. Separately, the integration's unchanged `config_flow.py` imports `probatio` for schema validation; Core 2026.11.3 includes `probatio` in its package constraints. These shared runtime packages are not privately frozen here.

## Licensing and attribution

The Home Assistant Core integration source is redistributed under Apache License 2.0 (see repository `LICENSE`). The vendored aioairzone source retains its upstream Apache-2.0 license and original attribution to Álvaro Fernández Rojas (Noltari). This project is independently maintained and is not affiliated with or endorsed by Home Assistant or Airzone.
