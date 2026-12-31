# Full-Stack Developer specializing in Business Automation, Industrial Data Processing and Internal Tools

I build tools for the moments when normal workflows break. Two people claim one tool, a portal loses a receipt, or a supplier changes a part number. These projects make the failure reproducible and the recovery visible.

**[Open the interactive portfolio](https://weide0619.github.io/)** — eight projects with real screenshots, benchmarks and test evidence.

## Featured Projects

### [AssetQR](https://github.com/weide0619/assetqr/blob/main/README.md) · Equipment custody

Two supervisors scan the same toolbox. A conditional update selects one borrower, and the losing client receives a conflict. A snapshot records which parts must come back. In a local PostgreSQL test with 20 connections, one request succeeded and 19 conflicted.

[Watch the handover](https://github.com/weide0619/assetqr/blob/main/docs/demo.gif) · [Inspect the contention benchmark](https://github.com/weide0619/assetqr/blob/main/docs/pg-benchmark.json)

### [ClickFlow](https://github.com/weide0619/clickflow/blob/main/README.md) · Recoverable browser automation

The portal commits row 18 and drops the response. The recovery run looks up its receipt before any retry. The 30-row demo finished with 30 remote records, zero duplicates and zero missing rows.

[Watch the recovery](https://github.com/weide0619/clickflow/blob/main/docs/demo.gif) · [Read the reconciliation data](https://github.com/weide0619/clickflow/blob/main/docs/benchmark-result.json)

### [BOMGuard](https://github.com/weide0619/bomguard/blob/main/README.md) · Supplier quote review

Review a substitution and its stock impact independently. On line 004, quotes for 60 and 40 pieces both fail the 100-piece requirement. The reviewer can trace each decision to a quote, source row and BOM revision.

[Watch the review](https://github.com/weide0619/bomguard/blob/main/docs/demo.gif) · [Explore the rules](https://github.com/weide0619/bomguard/blob/main/docs/engineering-decisions.md)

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
| Full-stack / internal systems | [AssetQR](https://github.com/weide0619/assetqr/blob/main/README.md) → [DocFind](https://github.com/weide0619/docfind/blob/main/README.md) → [SiteSnap](https://github.com/weide0619/sitesnap/blob/main/README.md) |
| AI automation / RPA | [ClickFlow](https://github.com/weide0619/clickflow/blob/main/README.md) → [DocFind](https://github.com/weide0619/docfind/blob/main/README.md) → [ImportReady](https://github.com/weide0619/importready/blob/main/README.md) |
| QA / SDET | [SitePulse](https://github.com/weide0619/sitepulse/blob/main/README.md) → [ClickFlow](https://github.com/weide0619/clickflow/blob/main/README.md) → [RevGuard](https://github.com/weide0619/revguard/blob/main/README.md) |
| Manufacturing / ERP | [BOMGuard](https://github.com/weide0619/bomguard/blob/main/README.md) → [ImportReady](https://github.com/weide0619/importready/blob/main/README.md) → [RevGuard](https://github.com/weide0619/revguard/blob/main/README.md) → [AssetQR](https://github.com/weide0619/assetqr/blob/main/README.md) |
