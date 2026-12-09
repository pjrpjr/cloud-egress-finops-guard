# Cloud Egress & R2 2027 FinOps Guard

Zero-dependency Python 3.12+ CLI, GitHub Action (`@v1`), and Streamable-HTTP MCP companion for auditing **AWS S3 / CloudFront / NAT Gateway**, **GCP GCS**, **Azure Blob**, **Cloudflare R2 2027 (+23.3% storage update, Dec 8, 2026)**, and **Backblaze B2 Bandwidth Alliance** data transfer & storage costs right inside OpenTofu / Terraform / Infracost pull requests.

- **Interactive Exact-Fraction Calculator & Free 15-Min Migration Quote**: [https://empire.fastmesh.dev/egress](https://empire.fastmesh.dev/egress)
- **Keyless Remote MCP Server (Official MCP Registry `v2.1.0`)**: `https://empire.fastmesh.dev/mcp` (`r2_2027_egress_quote`, `audit_domain_egress_sla`, `channel_partner_program`)
- **Live Domain Egress & Dec 1-8 SLA Header Audit**: `https://empire.fastmesh.dev/audit/<domain>`
- **AWS MSP / Independent FinOps Partner Program (15%–20% Lifetime Split, $0 to Join)**: [https://empire.fastmesh.dev/partners](https://empire.fastmesh.dev/partners)
- **Direct FinOps Desk**: `finops@fastmesh.dev` (<15m reply | Corporate Card, Invoice/ACH/Wire, Escrow.com, or $0-upfront contingency)

## Why This Exists (Dec 8, 2026 R2 Pricing Update)

Cloudflare's December 8, 2026 changelog announced a **+23.33% R2 Standard storage increase** (`$0.015` -> `$0.0185/GB-mo`, effective Jan 1 / Mar 15, 2027) while keeping egress `$0.00/GB`. Meanwhile, AWS S3/CloudFront remains `$0.090/GB` egress (`$0.023/GB-mo` storage) and Backblaze B2 via Cloudflare Bandwidth Alliance stays at `$0.006/GB-mo` storage with `$0.00/GB` egress.

At **100 TB stored + 50 TB/mo egress**:
| Architecture | Monthly USD | Annual USD | Notes |
|---|---:|---:|---|
| AWS S3 + CloudFront | `$6,800` | `$81,600` | Retail `$0.09/GB` egress + `$0.023/GB-mo` storage |
| Cloudflare R2 (2026 Legacy) | `$1,500` | `$18,000` | Ends Jan 1 / Mar 15, 2027 |
| Cloudflare R2 (2027 Updated) | `$1,850` | `$22,200` | `+$4,200/yr` (+23.3% storage hike) |
| Backblaze B2 + Bandwidth Alliance | `$600` | `$7,200` | Saves `$15,000/yr` vs R2 2027 |
| Spend-Capped 30%-of-AWS Managed Zero-Egress | `$1,080` | `$12,960` | Hard spend cap, zero migration engineering |

This pure-stdlib tool uses exact rational (`fractions.Fraction`) arithmetic to:
1. Parse `infracost breakdown --format json` outputs (supports both OpenTofu and Terraform) in CI/CD and detect internet egress, CloudFront, NAT Gateway, and storage line items.
2. Output exact monthly & annual cost deltas across AWS, GCP, R2 2026, **R2 2027**, Backblaze B2 Bandwidth Alliance, and spend-capped Managed Zero-Egress (`30%` of AWS rate).
3. Include drop-in **LiteLLM**, **Portkey**, and **Helicone** FinOps routing adapters (`AI_GATEWAY_INTEGRATIONS.md`).

## Quickstart (CLI)

```bash
# Pipe Infracost JSON directly into a PR Markdown table:
infracost breakdown --path . --format json | python3 infracost_egress_guard.py --markdown

# Or run standalone exact-Fraction comparison (50 TB/mo egress, 100 TB stored):
python3 infracost_egress_guard.py --egress-gb 50000 --storage-gb 100000 --markdown
```

## GitHub Action Usage (`@v1`)

```yaml
- name: Cloud Egress & R2 2027 FinOps Guard
  uses: pjrpjr/cloud-egress-finops-guard@v1
  with:
    infracost-json: infracost.json
```

## Remote MCP Usage (Claude Code / Cursor / VS Code — Keyless)

```bash
claude mcp add --transport http cloud-egress-finops https://empire.fastmesh.dev/mcp
```

## License

MIT
