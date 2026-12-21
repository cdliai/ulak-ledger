# ULAK public forecast ledger

**CDLI** ([cdli.ai](https://cdli.ai)) publishes every ULAK forecast here *before* the event it
is about, then scores it once the outcome is known. Misses are published alongside hits.

Each file under `forecasts/` holds one batch of probabilities, for example "Will this TBMM
bill be adopted by the Genel Kurul by date D?" or "Will the CBRT cut rates at the next MPC
meeting?".

## How to verify

1. The **git commit time** of a file shows it existed publicly before the event.
2. Its **SHA-256** in [HASHES.md](HASHES.md) proves the content never changed:
   `sha256sum forecasts/<file>`.
3. Published forecast files are never edited. Withdrawn files stay public under
   `withdrawn/`, with the reason.

## Status (updated 2026-12-21 05:05 UTC)

- Forecasts registered: **21659** (official files only)
- Resolved so far: **968**

| File | Forecasts | Resolved | Brier (resolved) |
|---|---|---|---|
| prereg_bench_20261018T093507Z.jsonl | 252 | 42 | — |
| prereg_bills_20261017T112200Z.jsonl | 203 | 39 | 0.0209 |
| prereg_bills_20261017T113200Z.jsonl | 203 | 39 | 0.018 |
| prereg_bills_20261018T043003Z.jsonl | 203 | 39 | 0.018 |
| prereg_bills_20261019T043003Z.jsonl | 203 | 39 | 0.018 |
| prereg_bills_20261020T043002Z.jsonl | 213 | 40 | 0.0189 |
| prereg_bills_20261021T043003Z.jsonl | 212 | 40 | 0.0189 |
| prereg_bills_20261022T043003Z.jsonl | 217 | 41 | 0.0416 |
| prereg_bills_20261023T043003Z.jsonl | 216 | 20 | 0.0603 |
| prereg_bills_20261024T043003Z.jsonl | 217 | 20 | 0.0603 |
| prereg_bills_20261025T043003Z.jsonl | 217 | 20 | 0.0603 |
| prereg_bills_20261026T043003Z.jsonl | 217 | 20 | 0.0603 |
| prereg_bills_20261027T043003Z.jsonl | 217 | 20 | 0.0603 |
| prereg_bills_20261028T043004Z.jsonl | 222 | 20 | 0.0603 |
| prereg_bills_20261029T043003Z.jsonl | 231 | 20 | 0.0603 |
| prereg_bills_20261030T043003Z.jsonl | 229 | 20 | 0.0603 |
| prereg_bills_20261031T043003Z.jsonl | 230 | 21 | 0.0729 |
| prereg_bills_20261101T043003Z.jsonl | 230 | 21 | 0.0724 |
| prereg_bills_20261102T043003Z.jsonl | 230 | 21 | 0.0724 |
| prereg_bills_20261103T043003Z.jsonl | 237 | 21 | 0.0724 |
| prereg_bills_20261104T043003Z.jsonl | 235 | 21 | 0.0724 |
| prereg_bills_20261105T043003Z.jsonl | 244 | 21 | 0.0724 |
| prereg_bills_20261106T043003Z.jsonl | 244 | 21 | 0.0724 |
| prereg_bills_20261107T043003Z.jsonl | 257 | 19 | 0.014 |
| prereg_bills_20261108T043004Z.jsonl | 257 | 19 | 0.014 |
| prereg_bills_20261109T043003Z.jsonl | 257 | 19 | 0.014 |
| prereg_bills_20261110T043003Z.jsonl | 258 | 19 | 0.014 |
| prereg_bills_20261111T043003Z.jsonl | 262 | 19 | 0.014 |
| prereg_bills_20261112T043004Z.jsonl | 260 | 19 | 0.014 |
| prereg_bills_20261113T043006Z.jsonl | 274 | 20 | 0.0191 |
| prereg_bills_20261114T043003Z.jsonl | 274 | 20 | 0.0191 |
| prereg_bills_20261115T043003Z.jsonl | 274 | 20 | 0.0191 |
| prereg_bills_20261116T043003Z.jsonl | 274 | 20 | 0.0191 |
| prereg_bills_20261117T043003Z.jsonl | 274 | 20 | 0.0191 |
| prereg_bills_20261118T043003Z.jsonl | 275 | 20 | 0.0191 |
| prereg_bills_20261119T043003Z.jsonl | 295 | 21 | 0.0182 |
| prereg_bills_20261120T043003Z.jsonl | 296 | 21 | 0.0182 |
| prereg_bills_20261121T043003Z.jsonl | 298 | 21 | 0.0182 |
| prereg_bills_20261122T043003Z.jsonl | 298 | 1 | 0.1166 |
| prereg_bills_20261123T043003Z.jsonl | 298 | 1 | 0.1166 |
| prereg_bills_20261124T043003Z.jsonl | 303 | 1 | 0.1167 |
| prereg_bills_20261126T043003Z.jsonl | 299 | 2 | 0.0832 |
| prereg_bills_20261127T043003Z.jsonl | 299 | 2 | 0.0832 |
| prereg_bills_20261128T043003Z.jsonl | 298 | 2 | 0.0832 |
| prereg_bills_20261129T043002Z.jsonl | 298 | 2 | 0.0833 |
| prereg_bills_20261130T043003Z.jsonl | 298 | 2 | 0.0833 |
| prereg_bills_20261201T043002Z.jsonl | 298 | 2 | 0.0783 |
| prereg_bills_20261202T043003Z.jsonl | 319 | 2 | 0.0783 |
| prereg_bills_20261203T043003Z.jsonl | 323 | 2 | 0.0783 |
| prereg_bills_20261204T043003Z.jsonl | 334 | 2 | 0.0783 |
| prereg_bills_20261205T043003Z.jsonl | 339 | 0 | — |
| prereg_bills_20261206T043003Z.jsonl | 339 | 0 | — |
| prereg_bills_20261207T043003Z.jsonl | 303 | 0 | — |
| prereg_bills_20261208T043003Z.jsonl | 300 | 0 | — |
| prereg_bills_20261209T043003Z.jsonl | 315 | 0 | — |
| prereg_bills_20261210T043003Z.jsonl | 314 | 0 | — |
| prereg_bills_20261211T043003Z.jsonl | 306 | 0 | — |
| prereg_bills_20261212T043003Z.jsonl | 306 | 0 | — |
| prereg_bills_20261213T043003Z.jsonl | 306 | 0 | — |
| prereg_bills_20261214T043003Z.jsonl | 306 | 0 | — |
| prereg_bills_20261215T043002Z.jsonl | 310 | 0 | — |
| prereg_bills_20261216T043003Z.jsonl | 313 | 0 | — |
| prereg_bills_20261217T043003Z.jsonl | 301 | 0 | — |
| prereg_bills_20261218T043003Z.jsonl | 291 | 0 | — |
| prereg_bills_20261219T043003Z.jsonl | 308 | 0 | — |
| prereg_bills_20261220T043003Z.jsonl | 308 | 0 | — |
| prereg_bills_20261221T043003Z.jsonl | 308 | 0 | — |
| prereg_cpi_20261018T085936Z.jsonl | 2 | 2 | 0.089 |
| prereg_cpi_20261102T043607Z.jsonl | 2 | 2 | 0.0879 |
| prereg_cpi_20261103T043606Z.jsonl | 2 | 2 | 0.0857 |
| prereg_cpi_20261116T043608Z.jsonl | 2 | 2 | 0.1624 |
| prereg_cpi_20261202T043607Z.jsonl | 2 | 2 | 0.2568 |
| prereg_cpi_20261203T043607Z.jsonl | 2 | 2 | 0.302 |
| prereg_index_20261019T065540Z.jsonl | 386 | 0 | — |
| prereg_index_20261026T065301Z.jsonl | 388 | 0 | — |
| prereg_index_20261102T064606Z.jsonl | 388 | 0 | — |
| prereg_index_20261109T070113Z.jsonl | 388 | 0 | — |
| prereg_index_20261116T064823Z.jsonl | 388 | 0 | — |
| prereg_index_20261123T064252Z.jsonl | 388 | 0 | — |
| prereg_index_20261130T064310Z.jsonl | 388 | 0 | — |
| prereg_index_20261207T064304Z.jsonl | 388 | 0 | — |
| prereg_index_20261214T065300Z.jsonl | 388 | 0 | — |
| prereg_rg_20261023T044024Z.jsonl | 2 | 2 | 0.1997 |
| prereg_rg_20261107T044024Z.jsonl | 2 | 2 | 0.1428 |
| prereg_rg_20261120T044023Z.jsonl | 2 | 2 | 0.0713 |
| prereg_rg_20261205T044024Z.jsonl | 2 | 2 | 0.2142 |
| prereg_tcmb_20261017T113447Z.jsonl | 2 | 2 | 0.3209 |
| prereg_tcmb_20261205T111013Z.jsonl | 2 | 2 | 0.3159 |

## Record format

Each line of a `forecasts/*.jsonl` file is one forecast, with these fields:

- `qid`, `statement_tr` (the question);
- `as_of` (when it was made) and `deadline`;
- `p` (the probability of "yes");
- `model_id`;
- bill fields (`esas`, `title`, `page_url`, `stage`) or TCMB inputs.

Scores in `scores/` are recomputed daily from public TBMM and CBRT outcomes.

*Event probabilities for research and information. Not investment, legal or financial
advice.*
