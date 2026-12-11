# The Modular star

Updated 2026-12-11 15:43 UTC by GitHub Actions. It reads the current code of 109 Ventusltd repositories.

Every unique line of code has a permanent number. Each file version is stored as its list of line numbers. Functions and classes are numbered as **elements**, and elements with the same logic, ignoring layout and comments, share a numbered **family**. Numbers never change, so a link to line, element or family #N stays valid.

## Totals

| | count |
|---|---|
| Unique lines | 615,697 |
| File versions | 11,921 |
| Elements (functions and classes) | 45,288 |
| Families (same logic) | 44,069 |
| Families written in two or more different files (duplicate work) | 12,075 |
| Families only copied between versions of one file | 3,069 |
| Self-contained functions compiled into the library | 876 |

Check: 300 randomly chosen files were rebuilt from their numbered lines, and all matched GitHub byte for byte.

History walked: 9,482 of 9,482 commits across 112 repositories (112 complete). Each run continues where the last one stopped.

## Work already done more than once

The same logic written in two or more different files. Copies of one file in timestamped release folders are counted as versions, not here. Before writing something similar, reuse one of these.

| Family | Name | Different files | Places | Repositories | Self-contained | First written | A copy |
|---|---|---|---|---|---|---|---|
| #8770 | `initialBearingDeg` | 22 | 272 | 8 | no | 2026-08-31 | [grid-distance-maths/src/geodesy.mjs](https://github.com/Ventusltd/grid-distance-maths/blob/8e91b07d8312acca5bcaef43e839f06a3b1d642a/src/geodesy.mjs#L132-L138) |
| #511 | `distanceKm` | 22 | 265 | 8 | no | 2026-09-01 | [claude/sessions/202609031559-skin-architecture/prototype/engine.js](https://github.com/Ventusltd/claude/blob/df9da02425fdf0c65d11a84f32cd9b3ef927b309/sessions/202609031559-skin-architecture/prototype/engine.js#L35-L41) |
| #1586 | `invariant` | 59 | 560 | 7 | yes | 2026-08-28 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L58-L60) |
| #8767 | `representativePoint` | 20 | 266 | 7 | yes | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1557-L1575) |
| #8768 | `voltagesKv` | 20 | 266 | 7 | yes | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1583-L1601) |
| #8769 | `destinationPoint` | 20 | 262 | 7 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1615-L1625) |
| #8946 | `normalise` | 17 | 186 | 7 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L6622-L6626) |
| #8285 | `sha256Hex` | 45 | 404 | 6 | no | 2026-08-29 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L124-L127) |
| #8782 | `(anonymous)` | 14 | 365 | 6 | no | 2026-09-01 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L1965-L1969) |
| #8401 | `layerIdForBucket` | 14 | 132 | 6 | no | 2026-09-04 | [testcode/sandbox/202609051152/atlas/cartridges/202609050354-sld-sandbox-v9-8.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609050354-sld-sandbox-v9-8.js#L1785-L1789) |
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
| #975 | `sha256` | 67 | 366 | 5 | no | 2026-08-22 | [data-gridatlas/atman/202608291237-verify-live-data-release.py](https://github.com/Ventusltd/data-gridatlas/blob/203f9dc3764c05153c2b95f8ace88eb543f26c1e/atman/202608291237-verify-live-data-release.py#L27-L32) |
| #5168 | `escapeHTML` | 26 | 199 | 5 | yes | 2026-04-03 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L18-L22) |
| #8299 | `rowObject` | 26 | 174 | 5 | yes | 2026-08-29 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L277-L279) |
| #5609 | `(anonymous)` | 22 | 195 | 5 | no | 2026-04-07 | [testcode/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609051152-substation-intelligence.js#L127-L132) |
| #8288 | `(anonymous)` | 19 | 156 | 5 | no | 2026-09-04 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L162-L178) |
| #8289 | `(anonymous)` | 19 | 156 | 5 | no | 2026-09-04 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L180-L182) |
| #8290 | `sharedDuckDBRuntime` | 19 | 156 | 5 | no | 2026-09-04 | [testcode/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js](https://github.com/Ventusltd/testcode/blob/a8a215982b13d6e2f6019b40bf0bef5755719773/sandbox/202609051152/atlas/cartridges/202609041945-place-global-search-v9-5.js#L158-L184) |

## Same name, different code

These names mean different things in different repositories, so check which version is meant before relying on one.

| Name | Different versions | Repositories |
|---|---|---|
| `__init__` | 113 | 26 |
| `build` | 169 | 24 |
| `load` | 92 | 24 |
| `check` | 93 | 23 |
| `setUp` | 79 | 22 |
| `fetch` | 54 | 22 |
| `verify` | 28 | 20 |
| `draw` | 188 | 19 |
| `validate` | 38 | 17 |
| `classify` | 30 | 17 |
| `require` | 20 | 17 |
| `close` | 42 | 15 |
| `walk` | 40 | 15 |
| `measure` | 38 | 15 |
| `normalise` | 17 | 15 |
| `start` | 110 | 14 |
| `write` | 38 | 14 |
| `write_json` | 24 | 14 |
| `index` | 22 | 14 |
| `open` | 75 | 13 |
| `step` | 58 | 13 |
| `refresh` | 55 | 13 |
| `sha256` | 29 | 13 |
| `sha256_file` | 23 | 13 |
| `record` | 29 | 12 |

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
- Not scanned this run: Ventusltd/cc001-road-data-08, Ventusltd/cc001-road-data-09, Ventusltd/cc001-road-data-10 (see `modular/source.json`).
