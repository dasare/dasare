# 🧠 [Daniel Asare](https://www.linkedin.com/in/danielaasare/)'s IT & Cybersecurity Project Portfolio

---

## 🔐 About These Projects

I'm genuinely interested in cybersecurity and enjoy solving real-world challenges through hands-on work. Whether it's vulnerability management or tracking down threats, these projects have helped me build practical skills and explore different areas of the field. Feel free to take a look. Each one reflects my effort to strengthen security operations and processes.

---

## 🧰 Tools & Technologies Used in Projects

![Microsoft Defender for Endpoint](https://img.shields.io/badge/Microsoft_Defender-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![KQL](https://img.shields.io/badge/KQL-Kusto_Query_Language-blueviolet?style=for-the-badge)
![Tenable](https://img.shields.io/badge/Tenable-Vulnerability_Scanning-0052CC?style=for-the-badge)
![Azure](https://img.shields.io/badge/Azure-Cloud_Lab_Environment-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Scripting-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Auth0](https://img.shields.io/badge/Auth0-Identity_Provider-EB5424?style=for-the-badge&logo=auth0&logoColor=white)
![SAML 2.0](https://img.shields.io/badge/SAML_2.0-Enterprise_SSO-0052CC?style=for-the-badge)
![OAuth 2.0 / OIDC](https://img.shields.io/badge/OAuth_2.0_%2F_OIDC-Federation-6B46C1?style=for-the-badge)
![Salesforce](https://img.shields.io/badge/Salesforce-Service_Provider-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![midPoint](https://img.shields.io/badge/midPoint-IGA_Platform-1F4E79?style=for-the-badge)
![OpenLDAP](https://img.shields.io/badge/OpenLDAP-Directory-2E75B6?style=for-the-badge)

<br>

### 🧱 Frameworks

![DISA STIG](https://img.shields.io/badge/DISA_STIG-System_Hardening-red?style=for-the-badge)
![RBAC](https://img.shields.io/badge/RBAC-Access_Control-blue?style=for-the-badge)


---

## ✅ Project Progress

<details>
  <summary>🛡️ <strong><a href="https://github.com/dasare/VulnerabilityManagementProject">Vulnerability Management Program Implementation</a></strong> – Completed  
  <br><img src="https://img.shields.io/badge/Status-Completed-brightgreen" /> <img src="https://img.shields.io/badge/Tool-Tenable-blue" /> <img src="https://img.shields.io/badge/Platform-Azure-blue" /></summary>

Simulates a complete vulnerability management program, from policy creation to remediation. Uses Tenable, Azure VMs, PowerShell, and Bash to identify and resolve vulnerabilities across multiple rounds.

</details>

<details>
  <summary>🚨 <strong><a href="https://github.com/dasare/ThreatHuntingProject/blob/main">Threat Hunting Scenario (Tor Browser Usage)</a></strong> – Completed  
  <br><img src="https://img.shields.io/badge/Status-Completed-brightgreen" /> <img src="https://img.shields.io/badge/Tool-Defender-blue" /> <img src="https://img.shields.io/badge/Query-KQL-blueviolet" /></summary>

End-to-end threat hunt using Microsoft Defender for Endpoint and KQL to detect unauthorized TOR usage. Includes log analysis, process tracing, and documented response actions.

</details>

<details>
  <summary>🛠️ <strong><a href="https://github.com/dasare/dasare/tree/main/STIGS">STIG Remediation Lab (DISA Hardening & Compliance)</a></strong> – In Progress  
  <br><img src="https://img.shields.io/badge/Status-In%20Progress-orange" /> <img src="https://img.shields.io/badge/Automation-PowerShell-blue" /> <img src="https://img.shields.io/badge/Tool-Tenable-blue" /> <img src="https://img.shields.io/badge/Platform-Azure-blue" /> <img src="https://img.shields.io/badge/Framework-DISA_STIG-red" /></summary>

This lab will simulate real-world DISA STIG compliance scenarios. Using Tenable scans with DISA/STIG templates on Azure-hosted VMs, the project focuses on identifying failed controls and applying remediations via PowerShell. Remediation efforts will be tracked using an experience log. The lab may also explore manually triggered vulnerabilities based on Tenable plugin IDs, followed by scripted hardening techniques. Ideal for building hands-on compliance and system hardening experience.

</details>

<details>
  <summary>🔑 <strong><a href="https://github.com/dasare/iam-portfolio#saml-enterprise-sso">IAM Implementation Portfolio: SAML 2.0 Enterprise SSO (Auth0 + Salesforce)</a></strong> – Completed  
  <br><img src="https://img.shields.io/badge/Status-Completed-brightgreen" /> <img src="https://img.shields.io/badge/IdP-Auth0-EB5424" /> <img src="https://img.shields.io/badge/SP-Salesforce-00A1E0" /> <img src="https://img.shields.io/badge/Protocol-SAML_2.0-blue" /> <img src="https://img.shields.io/badge/Tool-SAML--tracer-blueviolet" /></summary>

Full SP-initiated SAML 2.0 federation between Auth0 (IdP) and Salesforce Developer Edition (SP). Covers IdP Metadata XML & X.509 certificate exchange, HTTP POST ACS callback configuration, immutable `user_id` -> `<saml:NameID>` -> `Federation ID` mapping, and annotated `AuthnRequest` / `SAMLResponse` inspection in SAML-tracer. View full write-up, screenshots, and redacted XML artifact in the <a href="https://github.com/dasare/iam-portfolio">IAM Implementation Portfolio</a>.

</details>

<details>
  <summary>🪪 <strong><a href="https://github.com/dasare/iam-portfolio#oidc-single-sign-on-to-a-real-application">IAM Implementation Portfolio: OIDC Single Sign-On (Auth0 + Grafana Cloud)</a></strong> – Completed  
  <br><img src="https://img.shields.io/badge/Status-Completed-brightgreen" /> <img src="https://img.shields.io/badge/IdP-Auth0-EB5424" /> <img src="https://img.shields.io/badge/App-Grafana_Cloud-F46800" /> <img src="https://img.shields.io/badge/Protocol-OIDC_%2B_PKCE-blue" /> <img src="https://img.shields.io/badge/Token-JWT_(RS256)-blueviolet" /></summary>

Configured Auth0 as an OpenID Provider for Grafana Cloud using Authorization Code flow with PKCE, wiring `/authorize`, `/oauth/token`, and `/userinfo` discovery endpoints, testing end-to-end login without sharing passwords, and decoding the signed `RS256` ID token (`iss`, `aud`, `sub`) on `jwt.io`.

</details>

<details>
  <summary>💳 <strong><a href="https://github.com/dasare/iam-portfolio#oauth-delegated-access-to-a-real-api">IAM Implementation Portfolio: OAuth 2.0 Delegated API Access (GitHub API)</a></strong> – Completed  
  <br><img src="https://img.shields.io/badge/Status-Completed-brightgreen" /> <img src="https://img.shields.io/badge/Protocol-OAuth_2.0-blue" /> <img src="https://img.shields.io/badge/API-GitHub_REST-181717" /> <img src="https://img.shields.io/badge/Scope-read:user-blueviolet" /></summary>

Implemented an end-to-end OAuth 2.0 Authorization Code flow against the GitHub API: captured the `read:user` consent screen, exchanged the one-time code for a scoped access token, proved the scope boundary (profile read allowed, private repos blocked), and verified instant `401 Unauthorized` denial after revoking the app.

</details>

<details>
  <summary>🛡️ <strong><a href="https://github.com/dasare/iam-portfolio#consent-custom-claims-and-the-jwt">IAM Implementation Portfolio: Consent, Custom Claims &amp; JWT Governance (Auth0 Actions)</a></strong> – Completed  
  <br><img src="https://img.shields.io/badge/Status-Completed-brightgreen" /> <img src="https://img.shields.io/badge/IdP-Auth0_Actions-EB5424" /> <img src="https://img.shields.io/badge/Protocol-OIDC_Custom_Claims-blue" /> <img src="https://img.shields.io/badge/Governance-GDPR_Data_Minimization-blueviolet" /></summary>

Separated user-editable `user_metadata` from admin-only `app_metadata` in Auth0, wrote a Post-Login Action to inject namespaced custom claims (`role`, `terms_accepted`, `terms_version`) into signed `RS256` OIDC ID tokens, and verified that GDPR audit fields (`consent_audit_id`, `marketing_consent`) stayed out of the JWT. View the Action script and annotated token in the <a href="https://github.com/dasare/iam-portfolio">IAM Implementation Portfolio</a>.

</details>

<details>
  <summary>🏢 <strong><a href="https://github.com/dasare/iam-portfolio#hr-driven-identity-onboarding-joiner">IAM Implementation Portfolio: IGA Lifecycle, RBAC & Access Certification</a></strong> – Coming Soon  
  <br><img src="https://img.shields.io/badge/Status-Coming%20Soon-yellow" /> <img src="https://img.shields.io/badge/IGA-midPoint-1F4E79" /> <img src="https://img.shields.io/badge/Directory-OpenLDAP-2E75B6" /> <img src="https://img.shields.io/badge/Platform-Docker-2496ED" /></summary>

End-to-end Identity Governance & Administration (IGA) implementation connecting SimplifyHR -> midPoint -> OpenLDAP for automated Joiner/Mover/Leaver provisioning, department-driven RBAC, access request workflows, access certification campaigns, and non-human identity (NHI) ownership.

</details>

---

## 📡 Connect With Me

<p align="left">
  <a href="https://www.linkedin.com/in/danielaasare/">
    <img src="https://img.shields.io/badge/LinkedIn-Daniel%20Asare-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Badge"/>
  </a>
</p>

