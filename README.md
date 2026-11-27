# Aletheia ProofOS Commons

**Independent verification infrastructure for organizations that cannot afford to simply trust.**

Public interest open source reference project • Founder: Ademola “Demo” Adamolekun, Santa Barbara Legal Clinic • Memphis, Tennessee

> Brain may improve; Proof Spine must authorize.
> AI may recommend. People retain responsibility. Independent evidence makes their decisions accountable.

**Status:** reproducible synthetic reference pilot (v17 engine). Proposed project for the 2027–2028 Mozilla Foundation Independent Fellowship. Not a production service, Mozilla award, endorsement, or independent security certification.

## Start here: see the claim fail and succeed

A small legal aid team may use AI to summarize an intake record. Who authorized a consequential release? Did approval bind the exact content? Can another organization examine the resulting evidence without a ProofOS account or the issuer's secret key?

This reference implementation makes one answer executable: a protected release request is denied until the stored policy conditions are satisfied. It then produces a signed evidence packet that can be checked outside the originating service. The included scenario is fictional; the advisory is deterministic simulation, not a live AI model.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/ewhisktennessee/Aletheia-ProofOS-Commons-?quickstart=1)

**No installation of third party npm packages is required.** Use Node.js 22.13 or newer (22.16.0 tested).

```sh
npm run check
```

This runs the 13 application acceptance tests, an executable deny/allow/export/tamper scenario, six browser-script assertions using a simulated DOM, and verification of the included signed sample. Expected: all checks exit successfully. See [validation](VALIDATION.md) for scope and results.

To run the interactive application in a private development environment:

```sh
npm run seed
npm start
```

Open port 4177 in Codespaces (keep visibility **Private**) or visit http://127.0.0.1:4177 locally. Copy the role tokens from `.local/demo-credentials.json`. Follow the [five-minute demo](DEMO.md). Never enter real client information or publish local tokens or signing keys.

A separate [static browser demonstration](docs/index.html) can be served through GitHub Pages from `/docs`. It illustrates the policy and checks the bundled fictional packet without operating the server. Deployment is not required to run the CLI. The static page is not the full application.

## Why this matters

Small public interest organizations bear responsibility for AI assisted decisions without the staff, infrastructure, or purchasing power of large institutions. Conventional application logs and vendor dashboards may be useful, but they do not necessarily give an organization portable evidence of what was reviewed, authorized, and released. ProofOS Commons aims to make independently checkable records practical and affordable, while preserving human control and protecting sensitive information.

## Architecture

```mermaid
flowchart LR
  A[Evidence and simulated advisory] --> H[Human review and scoped consent]
  H --> G[Deterministic release gate]
  G -->|Deny| D[Recorded refusal]
  G -->|Allow| E[Signed evidence packet]
  E --> V[Standalone public key verifier]
```

The current implementation uses Node.js, SQLite and Ed25519. The gate executes inside the actual release path. It does not accept caller-supplied authority flags. The verifier recomputes relevant record bindings and policy decisions from a signed snapshot, using a separately trusted public key. This verifies consistency, not truth or real human identity.

| Capability | Current status |
| --- | --- |
| Role-limited synthetic workflow | Implemented; tested |
| Release denial and permitted release record | Implemented; tested |
| Ed25519 receipt and public-key verification | Implemented; tested |
| Event chain and policy replay | Implemented; tested within stated trust model |
| Static browser exercise | Implemented; script tested in Node, actual browser verification pending |
| Permissioned testing of real AI behavior | Proposed fellowship work |
| Production identity, selective disclosure, external key custody | Not implemented in this pilot |
| Organizational pilots, human independent security audit | Not yet completed |

## What the fellowship would make possible

The proposed twelve-month work develops an openly specified proof record format, a hardened standalone verifier, a permissioned AI behavior testing toolkit, accessible synthetic workflows, reproducible artifacts, an independent assessment and community evaluation with small public interest organizations. Partners are not claimed as confirmed. The public core is intended to remain usable without a hosted ProofOS subscription.

Read the [fellowship brief](FELLOWSHIP.md), [roadmap](ROADMAP.md), [research protocol](docs/RESEARCH_PROTOCOL.md), [community plan](docs/COMMUNITY.md) and [stewardship plan](docs/STEWARDSHIP.md).

## Examine the evidence

| Resource | Purpose |
| --- | --- |
| [DEMO.md](DEMO.md) | Reproduce the denial, authorization and verification workflow |
| [VALIDATION.md](VALIDATION.md) | Test results and what remains unverified |
| [Architecture](docs/ARCHITECTURE.md) | Components and data flow |
| [Proof record profile](docs/PROOF_PROFILE.md) | Implementation-specific encoding, bindings and trust assumptions |
| [Threat model](docs/THREAT_MODEL.md) | Security boundaries and privileged operator limitations |
| [Pilot guide](docs/PILOT_GUIDE.md) | Detailed technical instructions and API |
| [Limitations](LIMITATIONS.md) | Distinguish evidence from ambition |
| [Contributing](CONTRIBUTING.md) | Reproduction reports, improvements and review |
| [Security](SECURITY.md) | Safe reporting and scope |

## License and participation

Intended software license: [Mozilla Public License 2.0](LICENSE), subject to the maintainer confirming rights before public release. This is a proposed repository package, not a representation that rights clearance has already been performed. Contributions should improve portability, independent verification, accessibility, reproducibility and security. No claims of affiliation with Mozilla are made.
