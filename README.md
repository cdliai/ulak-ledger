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

## Status (updated 2027-01-02 05:05 UTC)

- Forecasts registered: **25455** (official files only)
- Resolved so far: **5026**

| File | Forecasts | Resolved | Brier (resolved) |
|---|---|---|---|
| prereg_bench_20261018T093507Z.jsonl | 252 | 48 | — |
| prereg_bills_20261017T112200Z.jsonl | 203 | 40 | 0.0219 |
| prereg_bills_20261017T113200Z.jsonl | 203 | 40 | 0.0191 |
| prereg_bills_20261018T043003Z.jsonl | 203 | 40 | 0.0191 |
| prereg_bills_20261019T043003Z.jsonl | 203 | 40 | 0.0191 |
| prereg_bills_20261020T043002Z.jsonl | 213 | 41 | 0.0199 |
| prereg_bills_20261021T043003Z.jsonl | 212 | 41 | 0.0199 |
| prereg_bills_20261022T043003Z.jsonl | 217 | 42 | 0.0421 |
| prereg_bills_20261023T043003Z.jsonl | 216 | 40 | 0.0398 |
| prereg_bills_20261024T043003Z.jsonl | 217 | 40 | 0.0398 |
| prereg_bills_20261025T043003Z.jsonl | 217 | 40 | 0.0398 |
| prereg_bills_20261026T043003Z.jsonl | 217 | 40 | 0.0398 |
| prereg_bills_20261027T043003Z.jsonl | 217 | 40 | 0.0398 |
| prereg_bills_20261028T043004Z.jsonl | 222 | 40 | 0.0398 |
| prereg_bills_20261029T043003Z.jsonl | 231 | 40 | 0.0398 |
| prereg_bills_20261030T043003Z.jsonl | 229 | 40 | 0.0398 |
| prereg_bills_20261031T043003Z.jsonl | 230 | 41 | 0.0468 |
| prereg_bills_20261101T043003Z.jsonl | 230 | 41 | 0.0467 |
| prereg_bills_20261102T043003Z.jsonl | 230 | 41 | 0.0467 |
| prereg_bills_20261103T043003Z.jsonl | 237 | 41 | 0.0467 |
| prereg_bills_20261104T043003Z.jsonl | 235 | 22 | 0.0717 |
| prereg_bills_20261105T043003Z.jsonl | 244 | 22 | 0.0717 |
| prereg_bills_20261106T043003Z.jsonl | 244 | 22 | 0.0717 |
| prereg_bills_20261107T043003Z.jsonl | 257 | 20 | 0.0161 |
| prereg_bills_20261108T043004Z.jsonl | 257 | 20 | 0.0161 |
| prereg_bills_20261109T043003Z.jsonl | 257 | 20 | 0.0161 |
| prereg_bills_20261110T043003Z.jsonl | 258 | 20 | 0.0161 |
| prereg_bills_20261111T043003Z.jsonl | 262 | 20 | 0.0161 |
| prereg_bills_20261112T043004Z.jsonl | 260 | 20 | 0.0161 |
| prereg_bills_20261113T043006Z.jsonl | 274 | 21 | 0.0209 |
| prereg_bills_20261114T043003Z.jsonl | 274 | 21 | 0.0209 |
| prereg_bills_20261115T043003Z.jsonl | 274 | 21 | 0.0209 |
| prereg_bills_20261116T043003Z.jsonl | 274 | 21 | 0.0209 |
| prereg_bills_20261117T043003Z.jsonl | 274 | 21 | 0.0209 |
| prereg_bills_20261118T043003Z.jsonl | 275 | 21 | 0.0209 |
| prereg_bills_20261119T043003Z.jsonl | 295 | 22 | 0.02 |
| prereg_bills_20261120T043003Z.jsonl | 296 | 22 | 0.02 |
| prereg_bills_20261121T043003Z.jsonl | 298 | 22 | 0.02 |
| prereg_bills_20261122T043003Z.jsonl | 298 | 22 | 0.02 |
| prereg_bills_20261123T043003Z.jsonl | 298 | 22 | 0.02 |
| prereg_bills_20261124T043003Z.jsonl | 303 | 22 | 0.02 |
| prereg_bills_20261126T043003Z.jsonl | 299 | 24 | 0.0204 |
| prereg_bills_20261127T043003Z.jsonl | 299 | 24 | 0.0204 |
| prereg_bills_20261128T043003Z.jsonl | 298 | 24 | 0.0204 |
| prereg_bills_20261129T043002Z.jsonl | 298 | 24 | 0.0204 |
| prereg_bills_20261130T043003Z.jsonl | 298 | 24 | 0.0204 |
| prereg_bills_20261201T043002Z.jsonl | 298 | 24 | 0.0203 |
| prereg_bills_20261202T043003Z.jsonl | 319 | 24 | 0.0203 |
| prereg_bills_20261203T043003Z.jsonl | 323 | 24 | 0.0203 |
| prereg_bills_20261204T043003Z.jsonl | 334 | 3 | 0.0701 |
| prereg_bills_20261205T043003Z.jsonl | 339 | 4 | 0.1303 |
| prereg_bills_20261206T043003Z.jsonl | 339 | 4 | 0.1303 |
| prereg_bills_20261207T043003Z.jsonl | 303 | 4 | 0.1303 |
| prereg_bills_20261208T043003Z.jsonl | 300 | 4 | 0.1303 |
| prereg_bills_20261209T043003Z.jsonl | 315 | 4 | 0.1304 |
| prereg_bills_20261210T043003Z.jsonl | 314 | 4 | 0.1304 |
| prereg_bills_20261211T043003Z.jsonl | 306 | 4 | 0.1304 |
| prereg_bills_20261212T043003Z.jsonl | 306 | 4 | 0.1304 |
| prereg_bills_20261213T043003Z.jsonl | 306 | 4 | 0.1304 |
| prereg_bills_20261214T043003Z.jsonl | 306 | 4 | 0.1304 |
| prereg_bills_20261215T043002Z.jsonl | 310 | 4 | 0.1305 |
| prereg_bills_20261216T043003Z.jsonl | 313 | 4 | 0.1305 |
| prereg_bills_20261217T043003Z.jsonl | 301 | 4 | 0.1305 |
| prereg_bills_20261218T043003Z.jsonl | 291 | 4 | 0.1305 |
| prereg_bills_20261219T043003Z.jsonl | 308 | 4 | 0.1305 |
| prereg_bills_20261220T043003Z.jsonl | 308 | 4 | 0.1306 |
| prereg_bills_20261221T043003Z.jsonl | 308 | 4 | 0.1306 |
| prereg_bills_20261222T043003Z.jsonl | 322 | 0 | — |
| prereg_bills_20261223T043004Z.jsonl | 324 | 0 | — |
| prereg_bills_20261224T043006Z.jsonl | 310 | 0 | — |
| prereg_bills_20261225T043003Z.jsonl | 307 | 0 | — |
| prereg_bills_20261226T043003Z.jsonl | 314 | 0 | — |
| prereg_bills_20261227T043004Z.jsonl | 314 | 0 | — |
| prereg_bills_20261228T043003Z.jsonl | 314 | 0 | — |
| prereg_bills_20261229T043003Z.jsonl | 320 | 0 | — |
| prereg_bills_20261230T043003Z.jsonl | 319 | 0 | — |
| prereg_bills_20261231T043003Z.jsonl | 321 | 0 | — |
| prereg_bills_20270101T043003Z.jsonl | 324 | 0 | — |
| prereg_bills_20270102T043004Z.jsonl | 299 | 0 | — |
| prereg_cpi_20261018T085936Z.jsonl | 2 | 2 | 0.089 |
| prereg_cpi_20261102T043607Z.jsonl | 2 | 2 | 0.0879 |
| prereg_cpi_20261103T043606Z.jsonl | 2 | 2 | 0.0857 |
| prereg_cpi_20261116T043608Z.jsonl | 2 | 2 | 0.1624 |
| prereg_cpi_20261202T043607Z.jsonl | 2 | 2 | 0.2568 |
| prereg_cpi_20261203T043607Z.jsonl | 2 | 2 | 0.302 |
| prereg_cpi_20270102T043607Z.jsonl | 2 | 0 | — |
| prereg_index_20261019T065540Z.jsonl | 386 | 384 | 0.0354 |
| prereg_index_20261026T065301Z.jsonl | 388 | 386 | 0.035 |
| prereg_index_20261102T064606Z.jsonl | 388 | 386 | 0.0349 |
| prereg_index_20261109T070113Z.jsonl | 388 | 386 | 0.0351 |
| prereg_index_20261116T064823Z.jsonl | 388 | 386 | 0.0347 |
| prereg_index_20261123T064252Z.jsonl | 388 | 386 | 0.0348 |
| prereg_index_20261130T064310Z.jsonl | 388 | 386 | 0.0357 |
| prereg_index_20261207T064304Z.jsonl | 388 | 388 | 0.0355 |
| prereg_index_20261214T065300Z.jsonl | 388 | 388 | 0.0355 |
| prereg_rg_20261023T044024Z.jsonl | 2 | 2 | 0.1997 |
| prereg_rg_20261107T044024Z.jsonl | 2 | 2 | 0.1428 |
| prereg_rg_20261120T044023Z.jsonl | 2 | 2 | 0.0713 |
| prereg_rg_20261205T044024Z.jsonl | 2 | 2 | 0.2142 |
| prereg_rg_20261222T044024Z.jsonl | 4 | 2 | 0.0278 |
| prereg_rg_20261225T044025Z.jsonl | 2 | 1 | 0.25 |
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
