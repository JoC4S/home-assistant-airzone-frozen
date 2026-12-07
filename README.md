# Airzone Frozen

Custom HACS integration based on the official Airzone integration from Home Assistant Core **2026.11.3**.

> **Candidate build — do not install on the production Home Assistant yet.**
>
> This repository is being prepared for a controlled test against an Airzone WebServer with firmware 4.23 and Local API 1.80. It has not yet been validated on that hardware or across later Home Assistant Core releases.

## Frozen components

- Integration domain: `airzone`, intentionally unchanged to retain the built-in integration's config-entry and entity identity.
- Integration source snapshot: Home Assistant Core 2026.11.3.
- Airzone client library: `aioairzone==1.0.5` (exact requirement in `manifest.json`).
- Airzone WebServer firmware/API: not modified by this repository.

## What is and is not frozen

The integration source and the `aioairzone` Python distribution are pinned by this repository. `aioairzone 1.0.5` declares `aiohttp` as a dependency; Home Assistant also uses `aiohttp` itself. Therefore `aiohttp` remains part of Home Assistant's shared Python runtime and is managed by Home Assistant Core, not privately vendored or independently pinned here.

A future Home Assistant Core release may change internal APIs or shared libraries. This custom integration can therefore require compatibility work in a future release, even though its own source and `aioairzone` version remain unchanged.

## Installation status

Do not install this candidate on the production system yet. First make a full Home Assistant backup and test on a separate instance where possible. Installing a custom integration with the same domain as a built-in integration causes it to override the built-in one.

## Source and attribution

See [UPSTREAM.md](UPSTREAM.md) for the exact upstream source reference and licensing. This is an independently maintained community copy. It is not affiliated with or endorsed by Home Assistant or Airzone.
