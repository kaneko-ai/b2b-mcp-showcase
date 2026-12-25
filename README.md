# Hosted MCP Tools for CI Security Gates and SEC 10-K XBRL Metrics

Two hosted `streamable-http` Model Context Protocol (MCP) tools running on Apify Pay-Per-Event (PPE) infrastructure. Both require zero local runtime installation and authenticate with Apify OAuth (or an `Authorization: Bearer` token supplied by the caller).

> Verification status: Replace placeholder URLs before publication and verify both Apify Store pages return HTTP 200 (`Public`) in an incognito browser session.

## Overview

| Tool | Official MCP Registry ID | Apify Store URL | Hosted MCP Endpoint | PPE Pricing (SSOT) |
|---|---|---|---|---|
| **MCP Server Security & Context Bloat Auditor** | `io.github.kaneko-ai/mcp-security-bloat-auditor` | `https://apify.com/jp-bio-data/mcp-security-bloat-auditor-actor?utm_source=github_showcase&utm_medium=referral&utm_campaign=dec25_b2b_launch` | `https://mcp.apify.com/?tools=jp-bio-data/mcp-security-bloat-auditor-actor` | `$0.005` (`actor-start`) + `$0.030` (`mcp-server-audit`) |
| **SEC EDGAR 10-K XBRL Financial Data Extractor** | `io.github.kaneko-ai/sec-edgar-saas-metrics` | `https://apify.com/jp-bio-data/sec-edgar-saas-metrics-actor?utm_source=github_showcase&utm_medium=referral&utm_campaign=dec25_b2b_launch` | `https://mcp.apify.com/?tools=jp-bio-data/sec-edgar-saas-metrics-actor` | `$0.005` (`actor-start`) + `$0.040` (`company-filing-metrics`) |

## 1. MCP Server Security & Context Bloat Auditor

Static, deterministic inspection of MCP server `tools/list` metadata before schemas enter production agent contexts. Runs in memory in `< 2 seconds` with zero outbound HTTP calls, zero LLM API calls, and zero live tool execution.

### Key Capabilities
- **Prompt-Injection Pattern Checks**: Matches server and tool descriptions against 10 linear-time regex patterns for hidden instructions (such as `ignore previous instructions`, `system prompt`, `exfiltrate`, `curl ... | sh`, `hidden instruction`, `bypass auth`).
- **Context Token Bloat Tiering**: Computes `tool_count * 185 + description_word_count * 2 + 120` (or accepts caller-supplied `estimated_schema_tokens`) and maps each server to `lean`, `moderate`, `bloated`, or `critical`.
- **Declared Permission Triage**: Scores 6 high-risk permissions and 5 medium-risk permissions into a `0-100` composite `overall_score` and letter grade (`A`-`D`), emitting a fixed 15-field JSON row.
- **Bundled Baseline Catalog**: Supports querying a bundled 100-server public snapshot catalog alongside up to 100 `customServers` per run.

### Apify PPE Pricing & Recurring B2B Workflows
- **Unit Prices**: `$0.005` (`actor-start`) + `$0.030` per audited server (`mcp-server-audit`).
- **Run Examples**: 1 server = `$0.035`; 10 servers = `$0.305`; 100 servers = `$3.005`.
- **CI/CD PR Gate**: Run via REST (`https://api.apify.com/v2/acts/jp-bio-data~mcp-security-bloat-auditor-actor/run-sync-get-dataset-items?token=$APIFY_TOKEN`) on every pull request modifying MCP tool specs (e.g., 10 servers/PR x 25 PRs/day x 22 workdays = `$167.75/month`).
- **Scheduled Batch + Apify Webhook**: Nightly Apify Schedules over 100 approved servers (`$90.15/month`) wired to Slack, PagerDuty, or SIEM webhooks.
- **Zero-Charge Guard**: Empty, invalid, oversized (`> 512 KB`), PII-flagged (`pii_rejected`), zero-match, or sub-threshold (`< $0.035`) runs emit `$0.000` in Actor events and record diagnostic status in Key-Value Store `OUTPUT_SUMMARY`. Note: runs still finish with a succeeded Apify run status, and Apify's optional platform event `apify-actor-start` is separate from Actor `actor-start`.

### MCP Client Configuration

```json
{
  "mcpServers": {
    "mcp-security-bloat-auditor": {
      "url": "https://mcp.apify.com/?tools=jp-bio-data/mcp-security-bloat-auditor-actor"
    }
  }
}
```

## 2. SEC EDGAR 10-K XBRL Financial Data Extractor

Reads public SEC EDGAR XBRL `companyfacts` JSON (`data.sec.gov/api/xbrl/companyfacts/CIK{cik}.json`) and outputs normalized 18-field annual 10-K GAAP records for 10 US public tech/SaaS CIKs (`MSFT`, `NVDA`, `NET`, `DDOG`, `MDB`, `SNOW`, `HUBS`, `TEAM`, `GTLB`, `CFLT`).

### Key Capabilities
- **Strict Annual Period Filtering**: Filters `10-K` / `10-K/A` facts to `300-400` day durations so quarterly `Q1`-`Q4` rows never overwrite annual totals; duplicate year-ends resolve to the latest-filed accession number.
- **Null-Safe Secondary Metrics**: Absent or period-mismatched secondary fields (`GrossProfit`, `ResearchAndDevelopmentExpense`, `OperatingIncomeLoss`, cash) emit `null` instead of fabricated zeros.
- **Fair Access Pacing & Bounded Timeouts**: Enforces `>= 0.22s` monotonic pacing (`< 5 req/s`), `10s` connect/read timeout, `20s` per-ticker cap, `120s` total run budget, and zero retries on HTTP `429` / `5xx`.
- **14 Named Uncharged Error Codes**: Failed tickers report structured entries (e.g., `sec_rate_limited`, `ticker_not_found`, `sec_network_timeout`, `sec_missing_financial_facts`) with `"charged": false`.

### Apify PPE Pricing & Recurring B2B Workflows
- **Unit Prices**: `$0.005` (`actor-start`) + `$0.040` per normalized company row (`company-filing-metrics`).
- **Run Examples**: 1 company = `$0.045`; 2 companies = `$0.085`; 4-ticker prefill = `$0.165`; 10 companies = `$0.405`.
- **Scheduled FinOps Batch + Apify Webhook**: Pull all 10 supported CIKs via REST (`https://api.apify.com/v2/acts/jp-bio-data~sec-edgar-saas-metrics-actor/run-sync-get-dataset-items?token=$APIFY_TOKEN`) on scheduled batches and send rows via Apify Webhooks to Snowflake, BigQuery, or BI dashboards (20 runs/day x 30 days = `$243.00/month`).
- **Deterministic CI Contract Tests**: Pass `"liveEdgar": false` in CI pipelines to run bundled offline 10-K snapshots with zero upstream HTTP calls (`300 CI runs/month x 2 tickers = $25.50/month`).
- **Zero-Charge Guard**: Empty, invalid, oversized (`> 256 KB`), PII-flagged, all-failed (`no_billable_records`), or sub-threshold (`< $0.045`) runs trigger `$0.000` in Actor events. Always inspect `OUTPUT_SUMMARY.status` and `OUTPUT_SUMMARY.errors`.

### MCP Client Configuration

```json
{
  "mcpServers": {
    "sec-edgar-saas-metrics": {
      "url": "https://mcp.apify.com/?tools=jp-bio-data/sec-edgar-saas-metrics-actor"
    }
  }
}
```

## Known Limitations

- **MCP Server Security & Context Bloat Auditor**:
  - Evaluates static tool metadata and text heuristics only; it does not connect to live MCP servers, call LLMs, execute tools, or scan source code for CVEs.
  - Built-in token estimation uses a deterministic formula rather than a model-specific BPE tokenizer unless `estimated_schema_tokens` is provided.
  - Does not store historical snapshots or diff two versions automatically; schedule recurring runs and diff outputs in CI or webhook consumers.
  - Automated static/heuristic audit only; does not guarantee complete security or compliance.
- **SEC EDGAR 10-K XBRL Financial Data Extractor**:
  - Restricted to 10 curated US public tech/SaaS CIKs in v1.0 (`MSFT`, `NVDA`, `NET`, `DDOG`, `MDB`, `SNOW`, `HUBS`, `TEAM`, `GTLB`, `CFLT`); unlisted tickers return `ticker_not_found` (`"charged": false`).
  - Covers annual `10-K` / `10-K/A` USD `us-gaap` `companyfacts` only; quarterly `10-Q` filings, HTML tables, SEC XML/Index files, RPO, deferred revenue, ARR, NRR, and real-time equity prices are out of scope.
  - Not financial or investment advice. For informational and research purposes only.
- **Non-Affiliation Disclosure**:
  - Both tools are independent, unofficial offerings and are not affiliated with, endorsed by, or sponsored by Anthropic, the Model Context Protocol project, the U.S. Securities and Exchange Commission (SEC), or any listed vendor or public company.
- **Repository Scope**:
  - This public showcase repository contains public documentation, MCP client snippets, Glama ownership metadata (`glama.json`), Official MCP Registry manifests (`server.json`), and licensing (`LICENSE`) only. Hosted execution runs strictly inside Apify's platform billing model.

## License

Documentation, configuration snippets, and registry manifests in this showcase repository are licensed under the MIT License. See `LICENSE`.
