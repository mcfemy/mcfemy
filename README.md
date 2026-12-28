# Oluwafemi Adebayo

**Lead Engineer, [Femylabs LLC](https://femylabs.com)** · Full-stack, security & AI engineering · M.Eng. Cybersecurity, University of Maryland

I design, build and run production platforms end to end: architecture and data modeling through deployment, security and day-to-day operation. My work pairs full-stack engineering with a security-first mindset: multi-tenant isolation, encryption of sensitive data, and LLM features treated as untrusted components.

> 🔒 My product source code is private. Live demos, a guided code walkthrough or temporary read-only repository access are available on request.

---

## Selected work

### [Veraphos](https://veraphos.com): HIPAA-compliant care management SaaS
A platform for Maryland developmental-disabilities waiver providers.
- Strict per-agency multi-tenant isolation; PHI encrypted at the application layer and kept out of logs.
- MFA, refresh-token rotation and Redis-backed login lockout. Feature-gated pricing tiers, audit-packet PDF export, family portal, care-plan versioning.
- An LLM-generated daily compliance digest (Claude Haiku) runs as an untrusted component behind a kill switch.
- v3.7 · 51 schema migrations · 135-test smoke suite.

`React` `Vite` `Node/Express` `PostgreSQL` `Prisma` `Redis` `AWS S3 & CloudFront`

### [AdVantage AI](https://suite.getadvantageai.com): AI growth platform for small business
One connected system that replaces six disconnected tools for cafés, salons and boutiques: customer records, review generation, loyalty, AI marketing, automations and an AI business advisor.
- The owner stays in control: AI drafts replies, posts and campaigns, and nothing publishes without approval.
- Metrics trace back to real activity; business data is encrypted and never sold or shared.

`Next.js` `React` `SSR` `LLM content & advisory features`

### [ShadowBrowse](https://shadowbrowse.com): secure browser delegation
Hand off work inside your own logged-in cloud browser without sharing a password. A helper gets one link with no install, and the owner revokes access in one tap.
- Credentials, cookies and MFA never leave the server; revocation kills the session in milliseconds.
- Access tiers (view-only, full assist, live WebRTC), domain fencing, password masking, optional regional egress. About 40,000 lines.

`Dockerized Chromium` `WebRTC` `AWS` `Session vault` `Stripe`

### [BreachReplay](https://breachreplay.com): real-incident cybersecurity game
Players work through real incidents (Colonial Pipeline, SolarWinds, MGM Resorts, Log4Shell, WannaCry) with a 30-entry MITRE ATT&CK dossier and escalation mechanics.
- Rate limiting on every public endpoint and PII-safe error monitoring.
- In production I fixed a proxy-IP flaw that let clients bypass rate limiting, recovered a failed migration rollback, and replaced a certificate-renewal gap with systemd timers that survive scale-to-zero.
- Agent-based CI loop with enforced PR review.

`Python` `SQLAlchemy` `Alembic` `AWS EC2` `Sentry` `GitHub Actions`

### [AWSGuard](https://awsguard.com): AWS security posture platform
An actionable layer over AWS Config, Security Hub, GuardDuty and IAM Access Analyzer that turns raw findings into prioritized remediation for teams without a dedicated security function. Shift-left scanning of Terraform and CloudFormation catches misconfigurations in CI/CD before they reach production.

`AWS Security Hub` `GuardDuty` `Config` `IAM Access Analyzer` `Terraform` `CloudFormation`

### [KindRide](https://kindride.app) and ZKRP: Zero-Knowledge Route Promise
A humanitarian rideshare platform built around verifiable trust. ZKRP is a cryptographic protocol I designed to prove a location-based promise (for example, a caregiver being on-site at check-in) without revealing the private location data. It is covered by a USPTO provisional patent application and runs in production in Veraphos for visit verification.

---

## Certifications
AWS Certified Cloud Practitioner · CompTIA Security+ · CompTIA CySA+ · Cisco Certified CyberOps Associate · Cisco Certified Specialist, Security Core · Cisco Meraki Solutions Specialist · Cisco CCNP Security (in progress)

## Education
- **M.Eng., Cybersecurity**, University of Maryland, College Park (GPA 3.9, expected May 2027)
- **B.Sc., Computer Science**, Federal University of Agriculture, Abeokuta

## Contact
[LinkedIn](https://www.linkedin.com/in/afemi) · [femylabs.com](https://femylabs.com) · [Personal site](https://mcfemy.github.io)
