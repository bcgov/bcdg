# GitHub Shared Responsibility Model

## Purpose

This document clarifies who is responsible for what when using GitHub within the B.C. government's GitHub Enterprise environment.

GitHub is a shared responsibility platform: security, access, and configuration are split between Microsoft/GitHub and internal teams.

This model helps support:

- Consistent and secure use of GitHub
- Clear accountability across teams
- Audit, privacy, and risk management

---

## 1. GitHub / Microsoft

!!! note
    The Government of British Columbia operates under a valid GitHub agreement and remains compliant with the applicable GitHub terms and conditions. As long as the current contract remains in effect, the service cannot be replaced or substituted outside of the terms and obligations established under that agreement. Refer to the [GitHub Customer Agreements](https://github.com/customer-terms) and [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service).

**Role:** Platform provider  
**Scope:** GitHub.com, GitHub Enterprise Cloud, Copilot, and platform services

**Responsibilities:**

- Operate and maintain the GitHub platform
- Ensure availability, scalability, and resilience based on the [GitHub Online Services SLA](https://github.com/customer-terms/github-online-services-sla)
- Provide baseline platform security (infrastructure, hosting, patching)
- Deliver security tooling (e.g., Dependabot, CodeQL, Defender for GitHub)
- Manage Copilot service operation and model hosting
- Publish feature rollouts, defaults, and deprecations

**Not responsible for:**

- Organization access decisions
- Repository content or configuration
- How Copilot features are governed internally
- Compliance with B.C. government policies

---

## 2. DevX team

**Role:** GitHub Enterprise and organization administrators  
**Scope:** GitHub Enterprise account, organizations ([`bcgov` and `bcgov-c`](bc-government-organizations-in-github.md)), and licenses

**Responsibilities:**

- Manage the GitHub Enterprise account
- Manage GitHub organizations
- Define and enforce enterprise and org-level policies, including:
    - Authentication (SSO where applicable)
    - Repository creation rules
    - GitHub Apps installation rules
    - Feature enablement (e.g., Copilot, Actions, agents)
- Monitor license usage and provision licenses, including GitHub Enterprise licenses, Advanced Security licenses, and GitHub Copilot licenses
- Govern GitHub Pages (`github.io`) capabilities, including enabling controls, monitoring usage, and enforcing platform policies across the B.C. government GitHub environment
- Ensure GitHub Enterprise settings align with B.C. government [IM/IT standards](https://www2.gov.bc.ca/gov/content/governments/services-for-government/policies-procedures/im-it-standards) and policies, in consultation with CSBC policy and cybersecurity partners
- Assist teams with recovering repository access and reviewing audit logs to support investigation and resolution in exceptional circumstances
- Act as the escalation point for GitHub platform issues

**Not responsible for:**

- Making code or configuration changes in repositories
- Day-to-day repository maintenance
- Application-specific security fixes
- Reviewing every PR or repository change

---

## 3. Cyber Technology and Cloud Security (CTCS) team

**Role:** Security oversight and risk advisory  
**Scope:** Security posture across GitHub usage

**Responsibilities:**

- Review dashboards in GitHub Advanced Security to monitor changes to the application security posture
- Identify risks:
    - Vulnerabilities
    - Secrets
    - Misconfigurations
- Work with repository owners and the Vulnerability, Exposure and Crypto Management (VECM) team to:
    - Assess risks
    - Prioritize remediation
- Define acceptable security baselines and expectations for the GitHub platform and its repositories
- Advise the DevX team on secure configuration for:
    - Repositories
    - CI/CD (GitHub Actions)
    - Copilot usage
- Escalate high-risk findings when required

**Not responsible for:**

- Applying fixes directly in repositories
- Managing GitHub access or teams
- Blocking or approving PRs
- Repo-specific architectural decisions

---

## 4. Repository Owner / Maintainer

**Role:** Operational owner of a repository  
**Scope:** Individual repositories and their content

**Responsibilities:**

- Maintain repository content (code, IaC, GitOps, configs)
- Configure repository-level controls, including:
    - Branch protection rules
    - Required reviews
    - `CODEOWNERS`
- Review and merge pull requests
- Respond to security findings raised by the Cyber Technology and Cloud Security (CTCS) team
- Ensure GitHub Pages (`github.io`) sites remain current, accessible, and aligned with organizational governance requirements and the B.C. government [Web Content Standards](https://www2.gov.bc.ca/gov/content/governments/services-for-government/service-experience-digital-delivery/web-content-development-guides/web-standards)
- Apply the principle of least privilege when granting contributor access and review it periodically

**Not responsible for:**

- Enterprise or organization-wide GitHub settings
- Adding users directly to organizations
- Platform availability or tooling issues

### 4.1 Repository Owner vs. Product Owner responsibilities in a team

!!! note
    Repository Owner and Product Owner roles may be combined in smaller teams, but their responsibilities remain distinct.

**Repository Owner:**

- Accountable for repository health and compliance
- Manages access, branch protection, security settings, and lifecycle (archive/delete)
- Ensures the repository meets organizational policies and audit requirements

**Product Owner:**

- Accountable for the value and direction of the product in the repository
- Defines acceptance criteria and approves pull requests/releases from a product perspective
- Ensures code meets business, quality, and user needs
- Owns backlog, issues, and GitHub Projects prioritization
- Ensures releases, tags, and milestones align with roadmap and stakeholder value
- Balances feature delivery, technical debt, and security work with the team
- Ensures documentation and release notes meet user and business needs
- Plans, monitors, and forecasts GitHub Copilot AI usage and associated costs

---

## 5. Contributor

**Role:** GitHub users and contributors  
**Scope:** Day-to-day use of GitHub features

**Responsibilities:**

- Use GitHub in accordance with governing policies and standards:
    - [Appropriate Use Policy](https://www2.gov.bc.ca/gov/content/governments/services-for-government/policies-procedures/appropriate-use-policy)
    - [Information Security Policy](https://www2.gov.bc.ca/gov/content/governments/services-for-government/policies-procedures/information-security-policy-and-guidelines)
    - [IM/IT standards, guidelines, and policies](https://www.gov.bc.ca/gov/content/governments/services-for-government/policies-procedures/im-it-standards/find-a-guideline-policy)
    - [GitHub Customer Agreements](https://github.com/customer-terms) (apply alongside B.C. government requirements)
- Protect credentials and access tokens
- Follow secure coding practices:
    - [OWASP Top 10](https://owasp.org/projects/top-ten)
    - [GitHub security and code quality documentation](https://docs.github.com/en/code-security)
    - [OWASP Secure Coding Practices](https://owasp.org/projects/secure-coding-practices-quick-reference-guide)
    - [Microsoft Security Development Lifecycle (SDL) Practices](https://www.microsoft.com/en-us/securityengineering/sdl/practices)
- Use Copilot responsibly and review outputs
- Raise issues and submit changes via pull requests
- Report suspected security issues or misuse

**Not responsible for:**

- Granting access to others
- Changing repository or organization settings
- Responding directly to audit or security tooling

---

## Special topics

### 1. GitHub Apps and integrations (including AI tools)

AI-enabled apps should align with the [B.C. Public Service Policy on the use of generative AI](https://digital.gov.bc.ca/ai/gen-ai-policy/).

Before submitting a request to install a third-party GitHub App, the requester must ensure that the application has undergone the required Privacy Impact Assessment (PIA), Security Threat and Risk Assessment (STRA), and legal review processes. See the [PIA guidance](https://www2.gov.bc.ca/gov/content/governments/services-for-government/information-management-technology/privacy/privacy-impact-assessments) and [STRA requirements and resources](https://www.gov.bc.ca/gov/content/governments/services-for-government/information-management-technology/information-security/cyber-bc/risk-management) for more information.

#### Not yet installed

| Responsibility | Owner |
| --- | --- |
| Identify need and request app | Requester (Repo Owner / Team) |
| Privacy (PIA), STRA, legal review | Requester (with guidance from DevX / CTCS) |
| Risk evaluation | CTCS (Consulted) |
| Approval and governance decision | DevX |

#### Installed apps

| Responsibility | Owner |
| --- | --- |
| Ongoing monitoring | Repo Owner / DevX |
| Permissions management | DevX |
| Secure usage | Repo Owner / User |

---

### 2. GitHub Copilot (current / future)

| Responsibility area | Owner |
| --- | --- |
| Licensing and enablement | DevX |
| Cost management | DevX |
| Governance / acceptable use | DevX (+ enterprise governance bodies) |
| Privacy and policy alignment | DevX + CTCS |
| Output validation | Users / Repo Owners |
| Sensitive data prevention | Users |

#### 2.1 GitHub Copilot AI model approval

| Responsibility area | Owner |
| --- | --- |
| Initial assessment | DevX |
| Notify / request further assessment | DevX |
| Partners' assessment | CTCS, EA\*, TRIP\*\* |
| Model enablement | DevX |
| Communication | DevX |

\*Enterprise Architecture team  
\*\*Technology Roadmap and Investment Planning team

---

### 3. GitHub larger runners

| Responsibility | Owner |
| --- | --- |
| Provisioning and configuration | DevX |
| Cost management | DevX |
| Infrastructure security posture | DevX + SecOps |
| Workflow usage and workloads | Repo Owner |
| Secure execution practices | Repo Owner / User |

---

### 4. Security monitoring (e.g., Defender for GitHub)

| Responsibility | Repo Owner / User | SecOps |
| --- | --- | --- |
| Notifications | Receive and act on alerts | Maintain enterprise notification process |
| Monitor security alerts | Primary | Oversight |
| Assess severity and remediation priority | Primary | Advisory |
| Remediation | Primary | Consulted |
| Enterprise security monitoring, correlation, and escalation | Informed | Primary |
| Escalation of critical risks | Support | Primary |

---

### 5. GitHub.io publishing

| Responsibility | Owner |
| --- | --- |
| Website content management | Repo Owner |
| Content review and compliance | Repo Owner |
| Site monitoring | Repo Owner |
| Platform governance and support | DevX |
| Infrastructure operation | GitHub |
| Issue remediation | Repo Owner (content), DevX / GitHub (platform) |
