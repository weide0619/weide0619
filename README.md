# Full-Stack Developer specializing in Business Automation, Industrial Data Processing and Internal Tools

I build tools for the moments when normal workflows break. Two people claim one tool, a portal loses a receipt, a worker dies mid-task, or a supplier changes a part number. These projects make the failure reproducible and the recovery visible.

**[Open the interactive portfolio](https://weide0619.github.io/)** — ten projects with real screenshots, benchmarks and test evidence · **[Watch the 3-service walkthrough video](https://github.com/weide0619/autoforge/blob/main/docs/walkthrough.mp4)**

## Featured Projects

### [FlowEngine](https://github.com/weide0619/flowengine/blob/main/README.md) · Durable workflow execution

Pause a worker after it computes a shortage. A second worker takes over on attempt two and the original write is rejected as stale. A Go DAG runner coordinated through PostgreSQL leases; 2,700 receipts and 13,500 node attempts matched the serial reference, and 1/2/4 real worker processes were measured separately. A five-node batch DAG expands one run to 17 shortage lines and returns a versioned `flowengine.receipt/v2` envelope with isolated per-supplier summaries. P7 adds opt-in Bearer/Basic auth, per-IP rate limiting, structured JSON logs, Prometheus `/metrics`, and subpath-safe UI behind Nginx.

[Watch the recovery](https://github.com/weide0619/flowengine/blob/main/docs/demo.gif) · [Read the benchmark](https://github.com/weide0619/flowengine/blob/main/docs/benchmark.json)

### [AutoForge](https://github.com/weide0619/autoforge/blob/main/README.md) · Procurement investigation, crash recovery & full-stack gateway

A local Qwen 2.5 3B drafts a follow-up request from BOMGuard quotes; on an independent 39-question set both tool-assisted and rules pipelines passed 39/39 after a planner fix, so rules remain the default. Multi-line batches split 17 shortage lines into isolated supplier cases (A 11 lines / 540 pieces, B 9 lines / 480 pieces) with per-supplier failure recovery (21 API + 11 Chrome checks). P6 proves crash-window recovery under `os._exit(137)` kills (12/12), live HTTP concurrency races (8/8), and SQLite single-writer bottleneck measurements (12.9→16.7 batches/s). P7 packages the 3-service stack into a 7-container Docker Compose + Nginx gateway + Prometheus deployment verified in GitHub Actions (`stack_e2e` 7/7). P8 adds a locked Orion REV-C 30-question EN/ZH/MS buyer blind eval (19/30 → 30/30 × 3, 0 false accepts; 92 tests, 91.13% coverage) and an external 10-minute trial kit.

[Watch the 3-service walkthrough](https://github.com/weide0619/autoforge/blob/main/docs/walkthrough.mp4) · [Deployment & observability](https://github.com/weide0619/autoforge/blob/main/docs/deployment.md) · [Orion blind eval](https://github.com/weide0619/autoforge/blob/main/docs/blind-orion.md) · [User trial guide](https://github.com/weide0619/autoforge/blob/main/docs/user-trial-guide.md)

### [AssetQR](https://github.com/weide0619/assetqr/blob/main/README.md) · Equipment custody

Two supervisors scan the same toolbox. A conditional update selects one borrower, and the losing client receives a conflict. A snapshot records which parts must come back. In a local PostgreSQL test with 20 connections, one request succeeded and 19 conflicted.

[Watch the handover](https://github.com/weide0619/assetqr/blob/main/docs/demo.gif) · [Inspect the contention benchmark](https://github.com/weide0619/assetqr/blob/main/docs/pg-benchmark.json)

### [ClickFlow](https://github.com/weide0619/clickflow/blob/main/README.md) · Recoverable browser automation

The portal commits row 18 and drops the response. The recovery run looks up its receipt before any retry. The 30-row demo finished with 30 remote records, zero duplicates and zero missing rows.

[Watch the recovery](https://github.com/weide0619/clickflow/blob/main/docs/demo.gif) · [Read the reconciliation data](https://github.com/weide0619/clickflow/blob/main/docs/benchmark-result.json)

### [BOMGuard](https://github.com/weide0619/bomguard/blob/main/README.md) · Supplier quote review & blind-tested intake

Review a substitution and its stock impact independently. Read-only PDF/email intake shows page or line evidence for every field, keeps missing quantities empty, requires explicit acknowledgement on conflicts, and reuses the same audit rules. A batch button submits all 17 shortage lines from both quotes to FlowEngine in one run. P7 adds multi-stage Docker packaging, Bearer/Basic auth, rate limiting, and Prometheus `/metrics`. P8 locks a 30-case third-party-style blind corpus (Orion REV-C PDFs, forwarded emails, and Malay/distributor spreadsheets): Round 1 baseline scored 6/30 (0 false accepts); generalizable parser/loader fixes lifted Round 2 to 30/30 with 0 false accepts (85 backend tests, 94.55% coverage, 4 Chrome flows).

[Watch the review](https://github.com/weide0619/bomguard/blob/main/docs/demo.gif) · [P8 blind evaluation](https://github.com/weide0619/bomguard/blob/main/docs/blind-eval.md) · [Intake design](https://github.com/weide0619/bomguard/blob/main/docs/intake.md)

### [DocFind](https://github.com/weide0619/docfind/blob/main/README.md) · Multilingual offline retrieval

Search English, Chinese and Malay files and land on a page, cell or OCR region. SQL filters visible locations before counting. On a generated 10,000-document corpus, the intended file appeared in the top five for 70/70 queries and the correct location ranked first for 69/70.

[Watch the search](https://github.com/weide0619/docfind/blob/main/docs/demo.gif) · [Review the benchmark](https://github.com/weide0619/docfind/blob/main/docs/benchmark.json)

## Specialized Engineering Tools

| Project | What to try | Evidence |
|---|---|---|
| [SitePulse](https://github.com/weide0619/sitepulse/blob/main/README.md) | Break the cart on a healthy HTTP endpoint. Separate application failures from probe crashes. | [Incident replay](https://github.com/weide0619/sitepulse/blob/main/docs/demo.gif) |
| [SiteSnap](https://github.com/weide0619/sitesnap/blob/main/README.md) | Reopen a field job offline, fill a missing photo slot and export a signed multilingual PDF. | [Field workflow](https://github.com/weide0619/sitesnap/blob/main/docs/demo.gif) |
| [ImportReady](https://github.com/weide0619/importready/blob/main/README.md) | Trace one rejected transfer line back to the quantity that blocked the entire document. | [ERP preflight](https://github.com/weide0619/importready/blob/main/docs/demo.gif) |
| [RevGuard](https://github.com/weide0619/revguard/blob/main/README.md) | Reject a conflicting drawing set, then reopen the corrected ZIP and verify every approved hash. | [Release review](https://github.com/weide0619/revguard/blob/main/docs/demo.gif) |

## Pick a role

| Role | Recommended walkthrough |
|---|---|
| Full-stack / internal systems | [FlowEngine](https://github.com/weide0619/flowengine/blob/main/README.md) → [AssetQR](https://github.com/weide0619/assetqr/blob/main/README.md) → [DocFind](https://github.com/weide0619/docfind/blob/main/README.md) → [SiteSnap](https://github.com/weide0619/sitesnap/blob/main/README.md) |
| AI automation / RPA | [AutoForge](https://github.com/weide0619/autoforge/blob/main/README.md) → [ClickFlow](https://github.com/weide0619/clickflow/blob/main/README.md) → [DocFind](https://github.com/weide0619/docfind/blob/main/README.md) → [ImportReady](https://github.com/weide0619/importready/blob/main/README.md) |
| QA / SDET | [SitePulse](https://github.com/weide0619/sitepulse/blob/main/README.md) → [ClickFlow](https://github.com/weide0619/clickflow/blob/main/README.md) → [RevGuard](https://github.com/weide0619/revguard/blob/main/README.md) → [FlowEngine](https://github.com/weide0619/flowengine/blob/main/README.md) |
| Manufacturing / ERP | [BOMGuard](https://github.com/weide0619/bomguard/blob/main/README.md) → [AutoForge](https://github.com/weide0619/autoforge/blob/main/README.md) → [ImportReady](https://github.com/weide0619/importready/blob/main/README.md) → [RevGuard](https://github.com/weide0619/revguard/blob/main/README.md) → [AssetQR](https://github.com/weide0619/assetqr/blob/main/README.md) |
