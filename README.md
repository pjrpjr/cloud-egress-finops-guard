# Cloud Egress & R2 2027 FinOps Guard

Zero-dependency Python 3.12+ CLI and GitHub Action for auditing **AWS S3 / CloudFront / NAT Gateway**, **GCP GCS**, **Azure Blob**, **Cloudflare R2 2027 (+23.3% storage update, Dec 8, 2026)**, and **Backblaze B2 Bandwidth Alliance** data transfer & storage costs right inside Terraform/Infracost pull requests.

- **Interactive Exact-Fraction Calculator**: [https://empire.fastmesh.dev/egress](https://empire.fastmesh.dev/egress)
- **Live Domain Egress & SLA Header Audit**: `https://empire.fastmesh.dev/audit/<domain>`
- **AWS MSP / FinOps Consultancy Partner Program (15%–20% Rev-Share)**: [https://empire.fastmesh.dev/partners](https://empire.fastmesh.dev/partners)

## Why This Exists (Dec 8, 2026 R2 Pricing Update)

Cloudflare's December 8, 2026 changelog announced a **+23.33% R2 Standard storage increase** (`$0.015` -> `$0.0185/GB-mo`, effective Jan 1 / Mar 15, 2027) while keeping egress `$0.00/GB`. Meanwhile, AWS S3/CloudFront remains `$0.090/GB` egress (`$0.023/GB-mo` storage) and Backblaze B2 via Bandwidth Alliance stays at `$0.006/GB-mo` storage with `$0.00/GB` egress.

This pure-stdlib tool uses exact rational (`fractions.Fraction`) arithmetic to:
1. Parse `infracost breakdown --format json` outputs in CI/CD and detect internet egress, CloudFront, NAT Gateway, and storage line items.
2. Output exact monthly & annual cost deltas across AWS, GCP, R2 2026, **R2 2027**, Backblaze B2 Bandwidth Alliance, and spend-capped Managed Zero-Egress (`30%` of AWS rate).
3. Include drop-in **LiteLLM**, **Portkey**, and **Helicone** FinOps routing adapters (`AI_GATEWAY_INTEGRATIONS.md`).

## Quickstart (CLI)

```bash
# Pipe Infracost JSON directly into a PR Markdown table:
infracost breakdown --path . --format json | python3 infracost_egress_guard.py --markdown

# Or run standalone exact-Fraction comparison (50 TB/mo egress, 100 TB stored):
python3 infracost_egress_guard.py --egress-gb 50000 --storage-gb 100000 --markdown
```

## GitHub Action Usage

```yaml
- name: Cloud Egress & R2 2027 FinOps Guard
  uses: pjrpjr/cloud-egress-finops-guard@main
  with:
    infracost-json: infracost.json
```

## License

MIT
