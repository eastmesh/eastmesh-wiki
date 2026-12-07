---
title: changelog
description: Track major changes to the wiki content and structure
published: true
date: 2026-12-07T00:00:00.000Z
tags: changelog, meta
---

# Changelog

Track major changes to the wiki content and structure.

---

## 2026-12-07

**Accuracy review against MeshCore firmware v1.19.0**

- Packet structure: documented the path length byte encoding (hop count + 1/2/3-byte path hashes, max 63 hops), corrected transport code fields, advert signature coverage (includes appdata), `txt_type` values, TRACE and ANON_REQ layouts.
- Encryption and room servers: corrected the claim that logins use an ephemeral key — `ANON_REQ` carries the sender's real public key, so logins are linkable to the client identity.
- Routing and radio: corrected defaults (50% duty cycle, `flood.max` 64, `flood.max.advert` 8, random retransmit delay with `txdelay` 0.5 / `direct.txdelay` 0.3, SNR receive delay and hardware CAD off by default), single 160-entry duplicate table, loop detection, supported radio chips, and current Australian app presets.
- Node roles and firmware: updated contact/queue/channel limits as board-dependent, client repeat on companions, room server ACL size (32), sensor behaviour, KISS modem scope, WiFi TCP port (5000), `MAX_FRAME_SIZE` (176), and current CLI stats commands.
- Companion protocol: added commands 61–66 and newer response/push codes, corrected stats frame layouts and QR code URI formats, removed the outdated `CMD_DEVICE_QEURY` note.
- General pages: replaced deprecated `set af` advice with `set dutycycle`, reworded transmit power and RF exposure guidance, fixed getting-started numbering/typos and flasher link, aligned build guide battery advice with the Power page.
- Updated the Victorian radio profile example to CR 4/7, matching the app's "Australia (Narrow)" preset.

---

## 2026-11-24

**Local-mesh wording and scope clarification**

- Clarified that EastMesh is a documentation website, not an authority over a single MeshCore network.
- Replaced authority-style channel and radio wording with guidance to confirm local settings and credentials with community members who participate in the relevant mesh.
- Updated examples, map labels, safety guidance, and contribution guidance to refer to independent local meshes.

---

## 2026-11-22

**MeshCore freshness and buildability audit**

- Removed obsolete duplicate protocol material from `meshcore/general`; it now points readers to the maintained local and upstream references.
- Corrected current MeshCore channel-key size (16 bytes), board-dependent channel capacity, CLI radio syntax, transmit-power command, remote-management wording, and duty-cycle guidance (`set dutycycle`; legacy `set af` is deprecated).
- Replaced the static generic radio-preset table with the maintained MeshCore source and documented that an active local-mesh profile takes precedence for local interoperability.

- Verified the public EastMesh site, wiki, and map resolve successfully during the audit.
- Removed retired EastMesh forum and IRC references; the site does not publish a replacement public community-contact destination.
- Made `build-zensical.sh` work in non-interactive environments and preserve host file ownership.

---


## 2026-04-11

**Landing page/file layout and dark-mode investigation**

- Renamed wiki entry pages so `index.md` is now the welcome/home page and onboarding content moved to `getting-started.md`.
- Moved repository meta docs out of `wiki/` to root: `README.md`, `CONTRIBUTING.md`, and `CHANGELOG.md`.
- Updated internal links affected by the page/file moves (including home and hardware references).
- Investigated dark mode configuration: `zensical.toml` already defines both `theme` and `themeDark` palettes; no explicit dark-mode toggle setting exists in this repo config, suggesting mode switching is controlled by Zensical runtime/theme behavior rather than markdown content files.
- Added explicit `link` and `linkHover` theme colors in both light and dark palettes so hyperlink styling follows the EastMesh green accent consistently.
- Switched to Zensical-native custom palette wiring (`primary/accent = "custom"` + `extra_css`) and mapped the full EastMesh light/dark token set into CSS variables so grey surfaces/text and green links apply consistently across the site.

---

## 2026-04-11

**Zensical migration cleanup across the repo**

- Removed WikiJS-only frontmatter keys (`editor`, `dateCreated`) from all Markdown pages to align metadata with the Zensical format used by this repository.
- `README`: updated platform references and clarified the standard frontmatter keys to keep for Zensical.
- `contributing`: refreshed the frontmatter template to match Zensical metadata expectations.

---

## 2026-02-21

**Content quality pass and stub expansion**

- `README`: rewritten from a short placeholder to a practical repository guide (purpose, layout, writing style, linking conventions, and contribution workflow).
- `home`: refreshed landing page structure and tone, added clearer sectioning and a terminology link for quicker navigation.
- `hardware/recommended`: expanded with role-based hardware selection guidance, improved tradeoff language, and a related pages section.
- General wording pass to make key pages read more naturally and consistently.

---

## 2026-02-19

**Content expansion pass — overview pages**

- `getting-started`: expanded with full step-by-step workflow, first validation tests, common first-time problems table, and corrected links (`rf/overview` → `radio/overview`).
- `build-guides/overview`: removed user-submission section; expanded with build type categories (companion, fixed node, rooftop repeater), design principles, testing and commissioning steps.
- `enclosures/overview`: expanded from stub to full page covering IP ratings, materials, cable glands, drip loops, moisture control, thermal management, and connector weatherproofing.
- `faq`: expanded with organised sections (setup, troubleshooting, operations, protocol questions), adding ten additional Q&A entries.
- `community/rules-and-safety`: expanded from brief bullet list to full page with detailed RF compliance, deployment safety, community conduct, and privacy sections.
- `reference/terminology`: expanded with routing terms, cryptography terms, and operations terms in addition to MeshCore and RF terms.
- `rf/overview`: updated stale stub with proper frontmatter and redirect to `radio/overview`.
- `contributing`: populated previously empty page with wiki maintenance guidelines, writing standards, frontmatter requirements, and link conventions.
- `home`: removed contribution-standard/user-submission language.
- Links: fixed all `rf/overview` references in `getting-started`, `meshcore/overview`, and `meshcore/radio-layer` to point to `radio/overview`.

---

## 2026-02-16

- Added welcome page and initial section stubs.

---

## Unreleased (initial)

- Initial wiki skeleton created.
