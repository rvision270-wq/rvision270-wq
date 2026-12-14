<p align="center">
  <img src="./banner.svg" width="100%" alt="Sujeet Tomar - Dynamics 365 Business Central Technical Lead" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sujeet-tomar-51011821b"><img src="https://img.shields.io/badge/LinkedIn-Sujeet%20Tomar-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:sujeettomar270@gmail.com"><img src="https://img.shields.io/badge/Email-sujeettomar270%40gmail.com-0f5e63?style=for-the-badge" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Based%20in-Bengaluru%2C%20India-0b1f3a?style=for-the-badge" alt="Bengaluru, India" />
</p>

## About me

I'm a **Dynamics 365 Business Central Technical Lead** with 4+ years in ERP and 3+ years of hands-on AL development.

Today I own Business Central end to end for India and US operations at a health-tech company. My work runs from requirements and solution design through the AL build, integrations, CI/CD, UAT and go-live, and I coordinate with external ERP partners.

- **15+ production AL extensions** shipped: tables, pages, reports, codeunits and API pages
- **Two-way integrations** between Business Central and CRM, hospital and device platforms
- **C/AL → AL migration** with upgrade-safe, event-driven design
- **Azure DevOps CI/CD**, Docker BC environments and telemetry-led debugging

> 🔒 **About the code.** The code I write for employers and clients is their property, so those repositories stay private. This profile shows *how I design and deliver*: generic reference architectures, with no proprietary code, data or configuration.

---

## 🏗️ Reference architecture: integrating Business Central

A reference pattern for connecting Business Central with the systems around it: external platforms talk to an integration layer, and only clean API calls reach the ERP.

```mermaid
flowchart LR
    subgraph EXT["External platforms"]
        CRM["CRM"]
        HMS["Hospital management system"]
        DEV["Device / monitoring platform"]
    end

    subgraph MID["Integration layer · Azure"]
        AF["Azure Functions"]
        LA["Logic Apps"]
        SB[("Service Bus")]
    end

    subgraph BC["Dynamics 365 Business Central"]
        API["API pages · OData v4 · REST"]
        AL["AL extensions<br/>events · codeunits"]
        DATA[("Sales · inventory · finance")]
    end

    CRM <--> AF
    HMS <--> LA
    DEV --> SB --> AF
    AF <--> API
    LA <--> API
    API --> AL --> DATA
```

**Design rules I follow**

| Rule | Why it matters |
|---|---|
| Extend, never modify the base app | Upgrades stay safe and Microsoft updates don't break custom logic |
| Event publishers and subscribers over hard-coded changes | Custom logic stays loosely coupled and easy to switch off |
| API pages and OData v4 as the only door into BC | One governed entry point for every external system |
| Sandbox → UAT → production | Nothing reaches live data without testing and business sign-off |
| Root cause before workaround | Fixes hold, and the same incident doesn't return next month |

---

## 🚀 Delivery pipeline

```mermaid
flowchart LR
    A["Requirements &<br/>solution design"] --> B["AL development<br/>Docker BC sandbox"]
    B --> C["Git · Azure DevOps<br/>CI/CD build"]
    C --> D["Deploy to<br/>BC sandbox"]
    D --> E["UAT with<br/>business users"]
    E --> F["Production<br/>go-live"]
    F --> G["Telemetry &<br/>support"]
    G -. "feedback" .-> A
```

---

## 📂 Selected work

Employer names, data and code are left out on purpose. Details are available on request, within confidentiality limits.

| Area | What I built | Outcome |
|---|---|---|
| **Manufacturing: custom Rework module** | Rework orders, material consumption posting, status tracking and reporting | Designed and delivered from requirements to go-live |
| **Hospital ↔ ERP integration** | Two-way REST/OData integration between a hospital management system and BC, with automated ETL pipelines | Manual billing and revenue data entry replaced by an automated flow |
| **CRM ↔ ERP integration recovery** | Root-cause analysis of a broken CRM-to-BC integration, then a fix | CRM-to-ERP data flow stabilised |
| **US sales setup** | Tax areas, customer-creation framework, proforma invoicing, automated tax-rate calculation, inventory-to-fixed-asset automation | US sales process live in Business Central |
| **Legacy modernisation** | C/AL → AL migration across modules | Legacy customisations upgrade-compatible again |
| **Reliability** | Telemetry-driven root-cause analysis, SQL/AL tuning on high-volume pages | System downtime reduced by 60% |
| **Reporting** | RDLC financial reports, report extensions and Power BI dashboards | Manual month-end reporting replaced |

### Example flow: custom Rework module

```mermaid
flowchart LR
    R["Rework order<br/>created"] --> M["Materials consumed<br/>and posted"]
    M --> S["Status tracked<br/>through the process"]
    S --> REP["Rework reports<br/>for operations"]
```

---

## 🧰 Tech stack

**ERP**

![Business Central](https://img.shields.io/badge/Dynamics%20365-Business%20Central-0b1f3a?style=flat-square)
![Dynamics NAV](https://img.shields.io/badge/Dynamics-NAV%20%28C%2FAL%29-0b1f3a?style=flat-square)
![JD Edwards](https://img.shields.io/badge/JD%20Edwards-CNC-0b1f3a?style=flat-square)

**Languages**

![AL](https://img.shields.io/badge/AL-0f5e63?style=flat-square)
![C/AL](https://img.shields.io/badge/C%2FAL-0f5e63?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-0f5e63?style=flat-square)
![C#](https://img.shields.io/badge/C%23-0f5e63?style=flat-square)
![Python](https://img.shields.io/badge/Python-0f5e63?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0f5e63?style=flat-square&logo=javascript&logoColor=white)

**Integration and cloud**

![API pages](https://img.shields.io/badge/API%20pages%20%C2%B7%20OData%20v4-1f6feb?style=flat-square)
![REST](https://img.shields.io/badge/REST%20%C2%B7%20HttpClient%20%C2%B7%20JSON-1f6feb?style=flat-square)
![Azure Functions](https://img.shields.io/badge/Azure-Functions-1f6feb?style=flat-square)
![Logic Apps](https://img.shields.io/badge/Azure-Logic%20Apps-1f6feb?style=flat-square)
![Service Bus](https://img.shields.io/badge/Azure-Service%20Bus-1f6feb?style=flat-square)

**DevOps, data and reporting**

![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-CI%2FCD-334155?style=flat-square)
![Git](https://img.shields.io/badge/Git-334155?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-BC%20containers-334155?style=flat-square&logo=docker&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-334155?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-334155?style=flat-square&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-334155?style=flat-square)
![RDLC](https://img.shields.io/badge/RDLC-Reports-334155?style=flat-square)

---

## 🔭 Currently working on

- Quality-control and banking features in Business Central
- Connecting Business Central with device and monitoring platforms

## 🤝 Let's talk

Always happy to talk about Business Central architecture, integrations and AL.

📫 [LinkedIn](https://www.linkedin.com/in/sujeet-tomar-51011821b) · [sujeettomar270@gmail.com](mailto:sujeettomar270@gmail.com)
