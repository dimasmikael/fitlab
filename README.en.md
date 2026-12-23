<p align="center"><img src="assets/capa.png" alt="FitLab: workouts, progress and management for personal trainers and their clients" width="100%"></p>

# FitLab

[Leia em português](README.md)

A multi-tenant platform for personal trainers to build workouts, follow their clients and run their business, with a mobile app for the client. I designed and built it on my own: mobile app (Flutter), web dashboard (Vue 3), backend (Firebase), billing (Mercado Pago) and CI/CD pipeline.

## Status

| Feature | State |
|---|---|
| Web dashboard and backend | In production |
| Android and iOS app, trainer subscription, on-device posture analysis | In testing |
| AI workout generation | In development |
| Quality and security pipeline | Implemented, under review |

## DevSecOps

The pipeline is designed so that every change goes through tests and security checks before it can reach production, and publishing requires human approval. As of 2026-12-23, quality and security checks (analysis, tests, database rules tests, secret scanning, dependency scanning, SBOM, CodeQL, hardening) pass on the pull request but are not yet merged into `main`. Release, approval, signed build, provenance and keyless deploy are written but have never run. DAST is planned.

[A public pipeline of mine, running](https://github.com/dimasmikael/3033-bloc-com-cubit/actions/workflows/seguranca.yml)

The details (screens, architecture, challenges) are in the [Portuguese README](README.md).

---

**Proprietary code. I can walk you through the project and code excerpts in a conversation.** [LinkedIn](https://www.linkedin.com/in/dimasmikaelsouza) · All rights reserved, see [LICENSE](LICENSE).
