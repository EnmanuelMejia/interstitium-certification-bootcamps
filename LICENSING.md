# Licensing — what covers what

This repository is published by Interstitium Labs for the benefit of the
world. Two licenses apply, plus an explicit list of things that are **not
licensed at all**. If a file falls under an exclusion below, the exclusion
wins over both grants.

## Code — MIT

The source code in this repository is licensed under the **MIT License**
(see [`LICENSE`](LICENSE)):

- `engine/*.js` and `engine/*.css`,
- `generator/`, `templates/`, `tools/`, `test/` and `deploy/`,
- `media/*.py` and `resources/*.py`,
- the builder and validator scripts,
- `site/bootcamps/_shell/`,
- the surrounding code in the content-bearing Python files listed in the
  next section,

except anything excluded below.

## Educational content — CC BY 4.0

The original learning content in this repository is licensed under the
**Creative Commons Attribution 4.0 International** license (see
[`LICENSE-CONTENT`](LICENSE-CONTENT)):

- `content/*.json` and the track content under `content/`, including the
  SVG diagrams under `content/<track>/assets/diagrams/`,
- `site/bootcamps/*/content.json` and the track READMEs,
- `catalog.json`,
- `docs/`,
- `engine/math.json` and `engine/foundation-tracks.json`,
- the **educational text** in the content-bearing generator data files —
  `cbt_data_*.py`, `gen_*.py`, `rebuild_*.py`, `scen_batch*.py`,
  `expand_batch*.py`, `_build/`, `.work/`, `worker5/` and `build-scripts/`.
  These files are Python in form but lesson and scenario text in substance:
  the educational text in them is CC BY 4.0 and the surrounding code is MIT,
- stale content copies such as `docs/backups/*.bak` and `content.json.bak`,
  whose license follows the content they copy,

in every case **except the material excluded below**, which is not licensed
at all.

### Attribution

> **"Interstitium Labs" by Enmanuel D. Mejia, licensed under CC BY 4.0 (content) / MIT (code) — https://interstitiumlabs.dev**

Reusers should link CC BY 4.0 to https://creativecommons.org/licenses/by/4.0/
and indicate any changes they made, without suggesting endorsement. Code
copies must keep the MIT copyright and permission notice.

## What is NOT licensed

### Excluded from the CC BY 4.0 grant — all rights reserved

The following named-vendor material is **expressly excluded from the
CC BY 4.0 grant** (and is not licensed under the MIT License either). **All
rights are reserved** in it, and its presence in this repository grants no
right to copy, redistribute or adapt it:

- `site/bootcamps/threatlocker-assessment-prep/`
- `site/bootcamps/tl-interview/`
- `site/bootcamps/tl-infra-assessment-prep/`
- `build_tl_scenarios.py`
- any other `tl-*` or `threatlocker-*` named track or ThreatLocker-named
  material in this repository.

### Brand art — expressly excluded from both licenses

`assets/banner.png`, and all other brand marks, brand art and character art
(including Noah AI and Genesis AI character/avatar art and any file matching
`*sigil*`), are **NOT licensed under either license** — not under the MIT
License and not under CC BY 4.0 — and all rights in them are reserved.

The names **Interstitium Labs** and **Interstitium Advisory**, all associated
logos, wordmarks, brand marks and brand art, and the **Noah AI and Genesis AI**
character art, likenesses, voices and character identity are **not licensed
under either license**. All rights are reserved in them. A fork or adaptation
may reuse the licensed code and content; it may not use these brands or
characters as if it were Interstitium Labs, or in a way that suggests
endorsement. No trademark rights are granted by either license.

Personal data, client material, the private Noah/Genesis platform code, and
anything on the hosted service that is not published code or original
learning content are likewise not licensed.

## Third-party material and vendor marks

This is independent practice and study material. Certification, product
and company names and marks named in the tracks — including, without
limitation, ALEKS (a McGraw Hill mark), Turing, ThreatLocker, Android, AWS,
Cisco, CompTIA, ISC2 and Microsoft — belong to their respective owners and
are used for **nominative identification only**, to identify what a track
prepares you for. Their use implies **no affiliation, sponsorship or
endorsement**, confers no certificate, and **no trademark rights are granted**
by either license. No vendor exam content or other copied vendor material is
reproduced; all licensed scenarios and lessons are original. Any other
third-party material remains under its own license and is not covered by the
grants above.

If you believe something in this repository is yours and should not be
here, open an issue — it will be removed promptly.
