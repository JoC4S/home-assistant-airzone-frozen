# Airzone Frozen

Custom Home Assistant integration based on the official Airzone integration from Home Assistant Core **2026.11.3**.

> **Candidate build — do not install on the production Home Assistant yet.**
>
> This candidate is intended for controlled testing with an Airzone WebServer running firmware 4.23 and Local API 1.80. It has not yet been validated on that hardware or across later Home Assistant Core releases.

## Frozen components

- Integration domain: `airzone`, intentionally unchanged.
- Integration source snapshot: Home Assistant Core 2026.11.3.
- Airzone client source: vendored `aioairzone 1.0.5` under `custom_components.airzone.vendor.aioairzone_frozen`.
- The global Python package `aioairzone` is not declared in `requirements` and is not used by this integration.
- Shared runtime dependencies: Home Assistant-managed `aiohttp` and `packaging` for the vendored client, plus `probatio` for the unchanged config-flow schema validation.
- Airzone WebServer firmware and Local API are not modified.

## Why the client is vendored

Home Assistant Core releases may require a newer global `aioairzone`. This integration therefore includes the 1.0.5 Python source under a private namespace, and its modules import that copy directly. A Core dependency update cannot replace the vendored Airzone client.

The client still uses shared packages supplied and managed by Home Assistant, including `aiohttp` and `packaging`. The integration's config flow also uses Home Assistant's shared `probatio` package. Future changes to these packages or to Home Assistant internal APIs may still affect compatibility.

## Installation status

Do not install this candidate on the production system yet. First make a full Home Assistant backup and test on a separate instance. The custom integration intentionally uses the same `airzone` domain as the built-in integration and is designed to override it.

## Branding

A local integration icon is provided at `custom_components/airzone/brand/icon.png`, following the Home Assistant custom-integration branding layout.

## Source and attribution

See [UPSTREAM.md](UPSTREAM.md). The vendored aioairzone source retains its upstream Apache 2.0 license in its package directory.
