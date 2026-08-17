# 🏢 GRC Engine Documentation Portal

Welcome to the central intelligence hub for **GRC Engine**. 

Unlike the project README, which provides a high-level overview, this Wiki serves as the definitive reference for system architecture, compliance mapping, and engineering standards.

> [!TIP]
> **New to GRC Engine?** Start with our [Getting Started Guide](Getting-Started) or read about our [Core Architecture Philosophy](Architecture-Philosophy).

---

## 🧭 Navigation Portals

Select a portal below based on your role and objectives:

### 👩‍💻 For Engineering & Product
*   **[Development Environment Setup](Environment-Setup)** - Local config, Docker, and troubleshooting.
*   **[Component Design System](Design-System)** - The "Atelier" aesthetic guidelines, UI tokens, and Storybook usage.
*   **[State & Data Flow](State-Management)** - Zustand architecture, API mocking, and data ingestion patterns.
*   **[Code Quality & Review Standards](Code-Quality)** - Our strict 40-line rule, SRP guidelines, and PR templates.

### 🛡️ For Security & Auditors
*   **[Compliance Frameworks](Compliance-Frameworks)** - Detailed breakdown of how we map AWS/GCP resources to SOC2, ISO27001, and HIPAA.
*   **[Evidence Collection Strategy](Evidence-Collection)** - Cryptographic signing procedures for configuration logs.
*   **[Threat Model & Security Policies](Security-Policies)** - Attack surface analysis and vulnerability reporting.

### ⚙️ For DevOps & SRE
*   **[Deployment Topologies](Deployment)** - Guidelines for self-hosting vs. cloud-managed deployments.
*   **[CI/CD Pipelines](CI-CD)** - GitHub Actions workflows for automated testing and release management.
*   **[Monitoring & Telemetry](Telemetry)** - Integrating Datadog, Prometheus, and Grafana.

---

## 📊 System Status & Support

| Environment | Status | SLA | Contact |
| :--- | :--- | :--- | :--- |
| **Production** | 🟢 Operational (v3.0.4) | 99.99% | `#eng-alerts` |
| **Staging** | 🟡 Testing Phase | N/A | `#eng-qa` |
| **Development** | 🟢 Stable (`main` branch) | N/A | [GitHub Issues](https://github.com/kab5DeR4/grc-engine/issues) |

---

## 📢 Latest Announcements
*   **August 2026:** Complete refactoring of `Landing.jsx` and `DashboardIntegrations.jsx` to enforce strict SRP and component isolation.
*   **July 2026:** Initial release of the automated SOC2 mapping engine.

*To contribute to this Wiki, please review our [Wiki Contribution Guidelines](Wiki-Contribution).*
