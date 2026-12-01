# TVbox-Configs

[![update](https://img.shields.io/github/actions/workflow/status/looomix/TVbox-Configs/update.yml?label=update&style=flat-square)](https://github.com/looomix/TVbox-Configs/actions/workflows/update.yml)
[![sites](https://img.shields.io/badge/sites-77-blue?style=flat-square)](https://github.com/looomix/TVbox-Configs/blob/main/api/tvbox.json)
[![sources](https://img.shields.io/badge/sources-104-blue?style=flat-square)](https://github.com/looomix/TVbox-Configs/blob/main/sources/sources.json)
[![links](https://img.shields.io/badge/links-30-blue?style=flat-square)](https://github.com/looomix/TVbox-Configs/blob/main/api/mirror.json)
[![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

Aggregates public video endpoints, probes and deduplicates them, and generates subscriptions that TVBox, YSC and MoonTV clients can import. Badges are a snapshot of the latest generation.

[中文](README.md) · English · [Admin page](https://looomix.github.io/TVbox-Configs/) · [Live status](api/status.json)

## Quick start

Paste this URL into "Settings → Config URL" in TVBox / YSC:

```
https://ghproxy.net/https://raw.githubusercontent.com/looomix/TVbox-Configs/main/api/tvbox.json
```

Change routes in order if it fails:

| Route | URL |
| :-- | :-- |
| gh-proxy | `https://gh-proxy.org/https://raw.githubusercontent.com/looomix/TVbox-Configs/main/api/tvbox.json` |
| ghfast | `https://ghfast.top/https://raw.githubusercontent.com/looomix/TVbox-Configs/main/api/tvbox.json` |
| Raw direct | `https://raw.githubusercontent.com/looomix/TVbox-Configs/main/api/tvbox.json` |
| Pages | `https://looomix.github.io/TVbox-Configs/api/tvbox.json` |

YSC: enable the repository in "Repository Management" after import; delete the old config and clear the cache before changing URLs; use Raw / Pages when a proxy is rejected.

## Subscription files

| File | Clients | How to import |
| :-- | :-- | :-- |
| `api/tvbox.json` | TVBox / YSC | Single-repo config URL |
| `api/tvbox.txt` | Multi-repo TVBox / YSC | Multi-repo TXT entry |
| `api/moontv.json` | MoonTV / LunaTV / KatelyaTV / DecoTV / MoonTVPlus | Paste JSON |
| `api/list.json` | OuonnkiTV / KVideo / LibreTV | JSON-array source list |
| `api/sources.txt` | Clients accepting `name\|API` | Plain text |
| `api/healthy.json` | Scripts / dashboards | Verified sources only, with latency, group and searchable flag |

`status.json`, `mirror.json`, `index.json` and `probe.json` are internal data — do not use them as a client config.

## Features

- Pulls endpoints from public lists and manual entries, verifying each against a real CMS response; Spider and remote-API sites that need a jar are skipped on import.
- Probes, deduplicates and classifies (general / film / anime / variety / short drama / mature / kids / sports / news), keeping the last 8 checks and the failure streak.
- One source list feeds six subscription formats.
- Static admin page: add, bulk import, test, edit, delete, batch enable/disable, copy the filtered list, language switch.
- Edits only write `sources/sources.json`; "Regenerate now" or the daily schedule publishes them via Actions. Read-only without a token.

## Self-host

1. Fork the repo and enable the workflows under Actions.
2. Settings → Pages: `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Make the repo Public; create a fine-grained token with `Contents` and `Actions` read/write on this repo, then enter it in the admin page.
4. Add or import sources and wait for `Update Configs`. Subscription URLs follow your repository automatically.

Admin page: `https://<username>.github.io/<repo>/`

## Disclaimer

This is a config text generation and management tool. It only outputs JSON / TXT for clients to read and does not store, cache, proxy or distribute any audio or video content. Endpoints are entered by the user or fetched from third-party public lists configured by the user; the project does not own them and gives no warranty on their content, copyright status, legality or availability. Use at your own risk and make sure your usage complies with local law.
