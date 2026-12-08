# Miguel Castuera García

**Detection Engineering · SOC Platform Engineering · Security Automation**

I build and extend security platforms: bringing telemetry into a usable shape,
turning security questions into testable detections, and connecting findings to
investigation workflows. I enjoy the software engineering behind security
operations, especially when an integration or missing capability needs to be built.

## Featured engineering work

### [Detection Continuity](https://github.com/miguelcastu/Detection-Continuity)

A CI gate that checks whether parser, routing, or ingestion changes break
security detections. Replay the same labeled scenario before and after a change
to find missed alerts, new false positives, lost evidence, and delivery lag.
**Python · JSONL · GitHub Actions.** The fault benchmark includes synthetic
exports from SentinelOps MXDR and Google SecOps Lab.

[Run the regression demo](https://github.com/miguelcastu/Detection-Continuity#try-a-real-regression)
· [CI integration](https://github.com/miguelcastu/Detection-Continuity#integrate-with-a-parser-or-ingestion-repository)

### [SentinelOps MXDR](https://github.com/miguelcastu/SentinelOps-MXDR)

A Microsoft Sentinel engineering lab connecting detection-as-code, scoped Azure
deployment, telemetry health, risk correlation and controlled case handling.
**Python · KQL · Azure · Bicep · GitHub Actions / OIDC.** Dated cloud evidence is
separated from synthetic replay; the security detections remain disabled.

[Architecture](https://github.com/miguelcastu/SentinelOps-MXDR/blob/main/docs/architecture/overview.md)
· [Offline demonstration](https://github.com/miguelcastu/SentinelOps-MXDR#try-it-in-one-command)
· [Engineering decisions](https://github.com/miguelcastu/SentinelOps-MXDR/blob/main/docs/portfolio/engineering-decisions.md)

### [Google SecOps Lab](https://github.com/miguelcastu/GoogleSecOps-Lab)

A local detection engineering lab that maps Google Cloud audit telemetry to a
UDM-shaped schema, replays synthetic events, and presents findings in a SOC
console. Its IAM investigation connects a sensitive grant to subsequent Storage
activity by the beneficiary. **Python · SQLite · Terraform · YARA-L.** Native
YARA-L validation and tenant execution are pending.

[Offline demo](https://github.com/miguelcastu/GoogleSecOps-Lab#quick-start) · [IAM investigation](https://github.com/miguelcastu/GoogleSecOps-Lab/blob/main/docs/iam-investigation.md)

### [ForgeSOC](https://github.com/miguelcastu/ForgeSOC)

An experimental detection and response platform built from the inside out:
source normalization, stateful rules, durable event evidence, an analyst console
and case management. **Python · PostgreSQL · SQLAlchemy / Alembic · FastAPI.**
The focus is explicit contracts and reproducible behavior, not production scale.

[Architecture](https://github.com/miguelcastu/ForgeSOC/blob/main/docs/architecture/overview.md)
· [Try the pipeline](https://github.com/miguelcastu/ForgeSOC#quick-start)
· [Tests](https://github.com/miguelcastu/ForgeSOC/blob/main/docs/development/testing.md)

### [BrandWatch Lab](https://github.com/miguelcastu/BrandImpersonation)

Explainable investigation of possible brand impersonation: candidate discovery,
provenance, DNS/RDAP context, rendered browser evidence and local review reports.
**Python · SQLite · Playwright.** Candidates and scores are leads for an analyst;
the application does not submit takedowns or classify a domain as proven malicious.

[Design decisions](https://github.com/miguelcastu/BrandImpersonation/tree/main/docs/adr)
· [Offline example](https://github.com/miguelcastu/BrandImpersonation#run-the-offline-example)
· [Collection walkthrough](https://github.com/miguelcastu/BrandImpersonation/blob/main/docs/sprints/02-collection.md)

## Engineering toolkit

The repositories demonstrate **Python backend development**, **SQL/PostgreSQL**,
**KQL detection-as-code**, **Azure/Bicep**, **REST integrations**, **GitHub Actions**,
**Docker-based local workflows**, and deterministic tests. I use these to explore
telemetry quality, detection behavior, investigation evidence and failure handling.
I am extending this work to **Google Security Operations** through local UDM
normalization, synthetic investigations, and YARA-L authoring.

## Foundations and contact

[Project directory](PROJECTS.md) — earlier software, AI, data and security exercises,
with their educational scope kept explicit.

[Ciber Semanal](https://miguelcastu.github.io/ciber-semanal/) — every week I publish
the cybersecurity and AI-security news I find most interesting (in Spanish, prepared
with AI assistance), with one detection written in KQL, YARA-L, CQL and AQL.

Reach me at [miguelcastu27@gmail.com](mailto:miguelcastu27@gmail.com).
