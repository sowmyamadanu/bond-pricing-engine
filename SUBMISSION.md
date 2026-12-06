# 1 - High-Precision Bond Pricing Engine

- **Candidate Name:** 
Madanu Sowmya
- **Institution & Roll Identifier:** VIT AP University | 23BCE9788
- **GitHub Repository Link:** https://github.com/sowmyamadanu/bond-pricing-engine
- **Target Commit Hash:** 750057ee99bfac2938fedb6a82419e263c3aee40

## 1. Problem Definition
Indian corporate bond and Non-Convertible Debenture (NCD) desks price INR instruments from messy vendor CSV and JSON feeds. Inputs contain varying headers, mixed date and number formats, zero/negative yields, stub periods, matured bonds, missing terms, and ~30% malformed rows. The engine must never guess missing contract terms, never fail a batch on bad rows, and always emit deterministic outputs in input order with SHA-256 verification.

## 2. Solution Approach with Use Case
**User steps:**
1. Run `make run` (or `make run-local`) to price the 12 sample bonds in `data/sample/bond_master.csv` (`10` OK, `2` errors) and emit `target/sample_results.csv` and `target/sample_manifest.json`.
2. Or run `make serve` (`http://localhost:8080`), drop CSV/JSON files onto **Bulk Batch**, inspect the 4-layer mapping preview and ineligible rows, confirm any ambiguous unit (`PERCENT` or `DECIMAL`), and run pricing.
3. For master-plus-quote joins, run CLI `price-batch --trade-file ...` or upload both files together.

**Trade-off:** Core math runs in `double` (`StrictMath`), applying `HALF_UP` rounding (`6` decimals prices/risk, `8` yields) only at output. This avoids `BigDecimal` runtime cost (~50x slower) while `DecimalOracle` (`34`-digit `BigDecimal`) proves parity within `1e-9` across `10,000` random bonds.

**Limits & out of scope:** Rejects bonds missing `issueDate`, `frequency`, `dayCount`, or `settlementLag`, matured issues, and ambiguous numeric dates (`dd/MM` vs `MM/dd`). Will not price floaters, callable/puttable options, or non-INR/non-`IN_MUMBAI` calendars. Databases, auth, live feeds, and shock grids are out of scope.

## 3. User Interface Design
Javalin `6.7.0` serves five offline pages with local Chart.js `4.4.8` (no CDN, `50 MiB` upload cap):
- `index.html`: single-bond pricing, schedule table, cash-flow chart (`/api/price`).
- `bulk.html`: CSV/JSON upload, 4-layer mapping table with confidence/evidence, ineligible breakdown, CSV export (`/api/import/preview`, `/api/import`, `/api/batch`).
- `curves.html` & `orderbook.html`: curves (`/api/curves`) and elasticity (`/api/orderbooks/analyze`).
- `proof.html`: manifest hash and pinned versions (`/api/proof`).

## 4. System Architecture & Technical Approach
```text
[CLI / Javalin] -> [BatchJobService / JoinedBatchService / FlexibleImportService]
                           |                                |
                  [CsvSupport / AliasMappingResolver]  [ScheduleCache (4,096)]
                           |                                |
                           +---> [PURE DOMAIN (ArchUnit)] <-+
                                 DayCountRegistry, DateRoll, ScheduleGenerator,
                                 Pricer, NewtonSolver->BrentSolver, RiskCalculator,
                                 BondValidator, ImportValidator
```
`ColumnMapper` maps headers once to `int[16]`. `JoinedBatchService` indexes masters in an array-backed `CompactMasterIndex` so 1M master+quote joins fit `-Xmx256m`. YTM uses analytic `NewtonSolver` with `BrentSolver` fallback (`[-0.5, 5.0]`, tol `1e-12`, max `100` iterations).

## 5. Invariants, Concurrency & Edge Conditions
- **Finance terms:**
*Accrued interest*: coupon earned since last coupon date.
*Dirty price*: present value of cash flows per 100 face.
*Clean price*: dirty minus accrued. *YTM*: annual yield compounded `f` times/year matching dirty price.
*Modified duration* and *convexity*: first/second yield sensitivities.
*DV01*: `modifiedDuration * dirty * 0.0001`.
- **Invariants (`117` tests):** Round-trip `< 1e-9`, yield monotonicity, zero-coupon closed form, `BigDecimal` parity (`10,000` bonds `< 1e-9`), `eligible + ineligible == dataRowsRead`, 30% bad rows, `29 Feb`, EOM, negative/zero yields, 100-year bonds.
- **Concurrency:** `100,000`-row chunks run lock-free into disjoint `PriceResult[]` indices and serialize in input order.

## 6. Empirical Benchmarks & Performance Metrics
|Machine|Input|Throughput|p50 / p99|Memory|Output SHA-256|
|---|---|---|---|---|---|
|Win11 `amd64`, 12 cores, 16,052 MB, Java 21.0.2|1M bonds, seed `20261205` (`920,975 OK`, `79,025 ERR`)|`171,958 bonds/sec` (`5.815 s`)|`325.44 ms` / `531.70 ms`|Peak `1829.9 MB`, Live GC `6.1 MB`, `-Xmx4014m`|`a2161506df9975bb179bb592ce8baeaa3d0c07de32140b977699d453dcdfe4a8`|

**Assumptions:** `2026-12-06` run, `10` chunks of `100k`, `12` threads, `20k` warmup, `70% YIELD / 30% CLEAN_PRICE`. CLI `-Xmx256m` runs also passed for 1M single CSV (`1000000` rows) and 1M master+quote join (`1000000` rows, `ok=921670`, `err=78330`).

## 7. Trade-Off Analysis & Scalability Limits
Three measured `10x` bottlenecks (`10M+` rows):
1. **Single-threaded `CsvBatchReader` (`34.2%`):** Fix via byte-slice NIO/mmap worker scanning.
2. **`Price+Solve` string churn (`45.5%`):** Fix by parsing numeric primitives directly without per-row `String` allocations.
3. **Sequential `CsvBatchWriter` (`12.8%`) & `FlexibleImportService` buffering:** Fix via worker-sharded outputs and streaming flexible import.

## 8. AI Assistance Audit Log
Built using an LLM pair-programming assistant gated by human review and tests :
1. **Convexity Cancellation:** *Problem:* `h = 1e-6` caused `1.66e-4` finite-difference error. *How found:* `RiskCalculatorTest`. *Fix:* Used $h = 10^{-4}$.
2. **`-Xmx256m` Cache OOM:** *Problem:* `ScheduleCache` (`65,536`) exhausted `-Xmx256m`. *How found:* Bounded-heap run. *Fix:* Capped to `4,096`.
3. **Preview `0/0/0/0` Bug:** *Problem:* Descriptive unrecognized dates (`Next Interest Payment Date`) returned `HTTP 400` with `0` evaluated rows. *How found:* UI/API reproduction. *Fix:* Scoped blocking ambiguity to opaque headers and enforced `eligible + ineligible == dataRowsRead`.
