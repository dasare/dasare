![Daniel Asare IAM & SaaS Support Banner](assets/banner.svg)

<p align="left">
  <a href="https://www.linkedin.com/in/danielaasare/"><img src="https://img.shields.io/badge/LinkedIn-Daniel%20Asare-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/dasare/iam-portfolio"><img src="https://img.shields.io/badge/IAM_Portfolio-Live_Labs-1F4E79?style=for-the-badge&logo=github&logoColor=white" alt="IAM Portfolio"/></a>
</p>

---

## About These Projects

I work in enterprise SaaS technical support across 150+ healthcare, university, and legal client accounts, troubleshooting live SAML 2.0 and OAuth 2.0 federation, AD FS to Microsoft Entra ID migrations, role-based access control, administrator lifecycle, and GDPR requests.

This GitHub is where I document my hands-on lab work outside of day-to-day support. Every project here includes real configurations, redacted protocol traces, screenshots, and write-ups of what I built and why it works.

---

## Lab Architecture Overview

```mermaid
flowchart LR
    subgraph CIAM["CIAM & Federation (4/4 Completed)"]
        A["Auth0 IdP / OP"] -->|"SAML 2.0 (XML + X.509)"| B["Salesforce SP"]
        A -->|"OIDC + PKCE (RS256 JWT)"| C["Grafana Cloud RP"]
        A -->|"Post-Login Action (Custom Claims)"| D["JWT Governance"]
        E["OAuth 2.0 App"] -->|"Scoped Access Token (read:user)"| F["GitHub REST API"]
    end

    subgraph IGA["IGA Lifecycle Stack (1/7 Completed)"]
        G["SimplifyHR (Source of Truth)"] -->|"Inbound Mapping + Correlation"| H["midPoint IGA (RBAC + Certification)"]
        H -->|"Provisioning + DN Routing"| I["OpenLDAP Directory"]
    end
```

---

## Featured: IAM Implementation Portfolio

All labs, redacted XML/JWT artifacts, Auth0 Action scripts, and full write-ups live in **[dasare/iam-portfolio](https://github.com/dasare/iam-portfolio)**.

| Lab | Stack & Protocols | What I Built | Status |
| :--- | :--- | :--- | :--- |
| **[SAML 2.0: Enterprise SSO](https://github.com/dasare/iam-portfolio#saml-20-enterprise-sso)** | Auth0 (IdP), Salesforce (SP), SAML-tracer | IdP metadata XML & X.509 cert exchange, HTTP POST ACS callback, immutable `user_id` -> `NameID` -> `Federation ID` mapping, live assertion trace | ✅ Completed |
| **[OIDC: Single Sign-On](https://github.com/dasare/iam-portfolio#oidc-single-sign-on-to-a-real-application)** | Auth0 (OP), Grafana Cloud (RP), PKCE, JWT | Authorization Code + PKCE flow, OIDC discovery endpoints, decoded `RS256` ID token claims (`iss`, `aud`, `sub`) | ✅ Completed |
| **[OAuth 2.0: Delegated API Access](https://github.com/dasare/iam-portfolio#oauth-20-delegated-access-to-a-real-api)** | GitHub REST API, OAuth 2.0 | `read:user` consent flow, scoped token proof (profile read allowed, private repos blocked), instant `401` denial on revocation | ✅ Completed |
| **[Consent, Custom Claims & JWT Governance](https://github.com/dasare/iam-portfolio#consent-custom-claims-and-the-jwt)** | Auth0 Actions, `app_metadata`, OIDC | Post-Login Action injecting namespaced claims (`role`, `terms_accepted`, `terms_version`) while keeping GDPR audit data out of the JWT | ✅ Completed |
| **[HR-Driven Identity Onboarding (Joiner)](https://github.com/dasare/iam-portfolio#hr-driven-identity-onboarding-joiner)** | midPoint, SimplifyHR, Groovy, Docker | CSV HR connector, inbound Groovy username/email normalization (`basic.norm`), `employeeNumber` correlation, sync reactions, automated import + audit trail | ✅ Completed |
| **[IGA Provisioning, RBAC & Certification](https://github.com/dasare/iam-portfolio#identity-governance-iga-roadmap)** | midPoint, OpenLDAP, Docker | OpenLDAP directory provisioning, Joiner/Mover/Leaver lifecycle, department RBAC, approval workflows, access certification campaigns | 🚧 In Progress |

---

## Security Operations & Hardening Labs

| Project | Tools | Summary | Status |
| :--- | :--- | :--- | :--- |
| **[Vulnerability Management Program](https://github.com/dasare/VulnerabilityManagementProject)** | Tenable, Azure VMs, PowerShell, Bash | End-to-end lab covering scanning, baseline policy, scripted remediation across multiple rounds, and verification. | ✅ Completed |
| **[Threat Hunting: Tor Browser Usage](https://github.com/dasare/ThreatHuntingProject/blob/main)** | Microsoft Defender for Endpoint, KQL | Threat hunt detecting unauthorized Tor usage with KQL log analysis, process tracing, and documented response actions. | ✅ Completed |
| **[DISA STIG Remediation Lab](https://github.com/dasare/dasare/tree/main/STIGS)** | Tenable, PowerShell, Azure VMs, DISA STIG | Identifying failed STIG compliance controls and automating system hardening remediations in PowerShell. | 🚧 In Progress |

---

## Tech Stack

**IAM & Federation**  
![Auth0](https://img.shields.io/badge/Auth0-EB5424?style=flat-square&logo=auth0&logoColor=white)
![SAML 2.0](https://img.shields.io/badge/SAML_2.0-0052CC?style=flat-square)
![OIDC](https://img.shields.io/badge/OIDC_%2F_JWT-6B46C1?style=flat-square)
![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-2B6CB0?style=flat-square)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=flat-square)
![RBAC](https://img.shields.io/badge/RBAC-1F4E79?style=flat-square)
![midPoint](https://img.shields.io/badge/midPoint_IGA-2C5282?style=flat-square)
![OpenLDAP](https://img.shields.io/badge/OpenLDAP-2E75B6?style=flat-square)

**Security, Cloud & Automation**  
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Defender](https://img.shields.io/badge/Microsoft_Defender-0078D4?style=flat-square)
![KQL](https://img.shields.io/badge/KQL-6B46C1?style=flat-square)
![Tenable](https://img.shields.io/badge/Tenable-0052CC?style=flat-square)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
