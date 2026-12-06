# The Modular star

Updated 2026-12-06 04:16 UTC by GitHub Actions. It reads the current code of 97 Ventusltd repositories.

Every unique line of code has a permanent number. Each file version is stored as its list of line numbers. Functions and classes are numbered as **elements**, and elements with the same logic, ignoring layout and comments, share a numbered **family**. Numbers never change, so a link to line, element or family #N stays valid.

## Totals

| | count |
|---|---|
| Unique lines | 551,299 |
| File versions | 11,219 |
| Elements (functions and classes) | 40,012 |
| Families (same logic) | 38,824 |
| Families written in two or more different files (duplicate work) | 7,828 |
| Families only copied between versions of one file | 3,035 |
| Self-contained functions compiled into the library | 790 |

Check: 300 randomly chosen files were rebuilt from their numbered lines, and all matched GitHub byte for byte.

History walked: 9,371 of 9,371 commits across 97 repositories (97 complete). Each run continues where the last one stopped.

## Work already done more than once

The same logic written in two or more different files. Copies of one file in timestamped release folders are counted as versions, not here. Before writing something similar, reuse one of these.

| Family | Name | Different files | Places | Repositories | Self-contained | First written | A copy |
|---|---|---|---|---|---|---|---|
| #8770 | `initialBearingDeg` | 19 | 266 | 7 | no | 2026-08-31 | [grid-distance-maths/src/geodesy.mjs](https://github.com/Ventusltd/grid-distance-maths/blob/8e91b07d8312acca5bcaef43e839f06a3b1d642a/src/geodesy.mjs#L132-L138) |
| #511 | `distanceKm` | 19 | 262 | 7 | no | 2026-09-01 | [claude/sessions/202609031559-skin-architecture/prototype/engine.js](https://github.com/Ventusltd/claude/blob/df9da02425fdf0c65d11a84f32cd9b3ef927b309/sessions/202609031559-skin-architecture/prototype/engine.js#L35-L41) |
| #1586 | `invariant` | 58 | 551 | 6 | yes | 2026-08-28 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L58-L60) |
| #8767 | `representativePoint` | 17 | 263 | 6 | yes | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1557-L1575) |
| #8768 | `voltagesKv` | 17 | 263 | 6 | yes | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1583-L1601) |
| #8769 | `destinationPoint` | 17 | 259 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1615-L1625) |
| #8782 | `(anonymous)` | 14 | 365 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1965-L1969) |
| #8946 | `normalise` | 14 | 183 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L6622-L6626) |
| #8772 | `voltageOf` | 13 | 189 | 6 | yes | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1723-L1727) |
| #8773 | `ratingsOf` | 13 | 189 | 6 | yes | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1731-L1739) |
| #8775 | `parametersOf` | 13 | 189 | 6 | yes | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1790-L1797) |
| #8776 | `land` | 13 | 189 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1822-L1826) |
| #8777 | `siteOf` | 13 | 189 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1836-L1839) |
| #8781 | `resolve` | 13 | 189 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1876-L1880) |
| #8778 | `nodeSiteCode` | 13 | 185 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1855-L1858) |
| #8779 | `nodesOfSite` | 13 | 185 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1862-L1869) |
| #8780 | `graph` | 13 | 185 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1850-L1874) |
| #8783 | `at` | 12 | 178 | 6 | no | 2026-09-03 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1889-L2006) |
| #8784 | `index` | 12 | 178 | 6 | no | 2026-09-03 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1803-L2020) |
| #591 | `require` | 12 | 12 | 6 | no | 2026-08-29 | [code-generator/apps/substation-finder/Dt/202608291410-verify-repd-routing-release.py](https://github.com/Ventusltd/code-generator/blob/3897d83efcd0259d21dce87704b0c33118fe2c2e/apps/substation-finder/Dt/202608291410-verify-repd-routing-release.py#L22-L24) |
| #144051 | `require` | 9 | 9 | 6 | no | 2026-09-25 | [globalgrid2050-ip-and-mac-addresses/registry.py](https://github.com/Ventusltd/globalgrid2050-ip-and-mac-addresses/blob/2ba77a48351e70648ab8d122c187a87c47d0f6fc/registry.py#L19-L21) |
| #975 | `sha256` | 67 | 366 | 5 | no | 2026-08-22 | [data-grid-gb/chatgpt/ingest_etys.py](https://github.com/Ventusltd/data-grid-gb/blob/4a9cef6c7c791f76d416c8b2fbafac8265f7a263/chatgpt/ingest_etys.py#L43-L48) |
| #8285 | `sha256Hex` | 44 | 395 | 5 | no | 2026-08-29 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L124-L127) |
| #5168 | `escapeHTML` | 26 | 199 | 5 | yes | 2026-04-03 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L18-L22) |
| #5609 | `(anonymous)` | 22 | 195 | 5 | no | 2026-04-07 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L127-L132) |
| #8328 | `(anonymous)` | 16 | 90 | 5 | no | 2026-08-30 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L786-L796) |
| #8319 | `numberOrNull` | 14 | 86 | 5 | no | 2026-09-04 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L616-L621) |
| #8320 | `textOrNull` | 14 | 86 | 5 | no | 2026-09-04 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L622-L625) |
| #8321 | `suppliedArrivalFields` | 14 | 86 | 5 | yes | 2026-09-04 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L615-L638) |
| #8323 | `retryExactRepdDeepLink` | 14 | 86 | 5 | no | 2026-09-04 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L733-L742) |

## Same name, different code

These names mean different things in different repositories, so check which version is meant before relying on one.

| Name | Different versions | Repositories |
|---|---|---|
| `__init__` | 91 | 25 |
| `build` | 152 | 24 |
| `load` | 81 | 24 |
| `check` | 85 | 22 |
| `setUp` | 78 | 20 |
| `draw` | 158 | 19 |
| `fetch` | 50 | 19 |
| `verify` | 24 | 18 |
| `validate` | 38 | 17 |
| `classify` | 27 | 17 |
| `require` | 20 | 17 |
| `measure` | 32 | 15 |
| `start` | 100 | 14 |
| `close` | 42 | 14 |
| `normalise` | 17 | 14 |
| `refresh` | 54 | 13 |
| `write` | 33 | 13 |
| `walk` | 30 | 13 |
| `sha256` | 28 | 13 |
| `write_json` | 24 | 13 |
| `open` | 62 | 12 |
| `step` | 50 | 12 |
| `collect` | 27 | 12 |
| `describe` | 23 | 12 |
| `read` | 22 | 12 |

## How to check for earlier work before writing code

```
npm install
node modular-star/find-prior.mjs path/to/your-file.js
```
This lists every function in the file that already exists, either word for word or with the same logic in a different layout, with links to where it lives.

## Use in the Spider

`modular/graph.json` is a Spider graph: the most repeated families wired to the repositories they appear in. Green means self-contained; amber means the function needs something from outside itself, which the node lists.

## Coverage

- Current default branch of each repository scanned; earlier history is not yet included. Numbers from earlier runs are kept, so history builds up with every run.
- JavaScript, HTML inline scripts and Python only. Files over 1 MiB, minified files and vendored folders are skipped.
- Public repositories only, by design: this repository is public, so private code is never read into it.
