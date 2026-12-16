# Awesome-Prebuilt-Enterprise-Analytics

## Top Prebuilt Enterprise Analytics Ecosystem


**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Packaged Analytics Applications, Embedded BI & Self-Hosted Alternatives*  

**Last updated: December 2026**

---

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics?style=for-the-badge&logo=github&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics?style=for-the-badge&logo=github&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics?style=for-the-badge&color=green" alt="License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics?style=for-the-badge&color=red" alt="Issues" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=for-the-badge" /></a>
</p>

---

![Awesome Prebuilt Enterprise Analytics Banner](assets/banner.svg)

---

## 📊 Sector Overview & Market Dynamics

The **Enterprise Analytics & BI market** is estimated at **$30–35 billion USD (2024)**, projected to reach **$55–65 billion by 2029** (CAGR ~12–14%). The sector is **moderately concentrated**—the top 5 vendors (Microsoft, Salesforce/Tableau, Oracle, SAP, Qlik) control ~55–60% of revenue, but a long tail of specialized embedded BI and modern cloud-native players (ThoughtSpot, Sigma, Incorta, GoodData) keeps competition vibrant. No single "winner-take-all" dynamic exists; enterprises typically adopt **multi-vendor strategies** (e.g., Power BI for internal reporting + Sisense/GoodData for customer-facing embedding).

---

## 🏢 SaaS/Hosted Platforms

*Sorted by company valuation/revenue (descending)*

| Product | Company Valuation / Revenue (2024) | Starting Price (Specific Tier) | Free Tier / Trial Limits | Best For |
|---------|-----------------------------------|--------------------------------|--------------------------|----------|
| **[Microsoft Power BI](https://powerbi.microsoft.com/)** | **$2.8T market cap (Microsoft)** • $67B+ Intelligent Cloud revenue | **Pro: $10/user/mo** • Premium Per User: $20/user/mo • Premium Capacity: $4,995/mo (P1 SKU) | **Free Desktop** (local authoring only) • **60-day Pro trial** (full sharing/publishing) • Fabric Free: 1 GB capacity, no sharing | Microsoft 365/Fabric ecosystem customers wanting integrated analytics with enterprise capacity options |
| **[Salesforce Tableau](https://www.tableau.com/)** | **$250B+ market cap (Salesforce)** • ~$4.5B Tableau revenue | **Creator: $75/user/mo** (Tableau Cloud) • **Explorer: $42/user/mo** • **Viewer: $15/user/mo** • Server: $35/user/mo (Creator) | **14-day Tableau Cloud trial** (full Creator features) • **Tableau Public** (free, public data only, 10 GB storage) • No perpetual free tier for private use | Organizations needing visual exploration with flexible deployment (cloud, on-prem, or embedded) |
| **[Oracle Fusion Analytics](https://www.oracle.com/analytics/fusion-analytics/)** | **$380B+ market cap (Oracle)** • ~$53B total revenue | **Oracle Analytics Cloud: $2,000/OCPU/mo** (Enterprise Edition, unlimited users) • Standard: $1,000/OCPU/mo | **30-day Oracle Cloud Free Trial** ($300 credit, up to 8 OCPU hours) • **Always Free Tier**: 2 Autonomous DBs (20 GB each), 4 OCPU Arm compute — *Analytics not included in Always Free* | Oracle Cloud Applications customers (ERP, HCM, SCM, CX) wanting packaged analytics without building a warehouse |
| **[Qlik Cloud Analytics](https://www.qlik.com/)** | **$1.2B revenue (2023)** • Private (Thoma Bravo) | **Starter: $2,700/mo** (50 GB data, 5 users) • **Standard: $5,400/mo** (150 GB, 15 users) • **Premium: $10,800/mo** (500 GB, 50 users + Qlik Predict ML) • Enterprise: Custom | **30-day free trial** (full Standard tier features) • No perpetual free tier | Organizations wanting associative analytics with tiered capacity scaling |
| **[ThoughtSpot](https://www.thoughtspot.com/)** | **$4.2B valuation (2021 Series E)** • ~$150M+ ARR | **Pro: $50/user/mo** (billed annually, min 20 users = $12,000/yr) • **Enterprise: Custom** (multi-tenant, SSO, advanced admin) | **14-day free trial** (full Pro features, 25 Spotter AI queries/user/mo included) • **No free tier** — trial only | Teams wanting search-first, AI-driven analytics with predictable per-user pricing and unlimited LLM tokens |
| **[Domo](https://www.domo.com/)** | **$600M+ valuation** • ~$300M ARR (public: DOMO) | **Standard: Custom** (starts ~$1,000/mo for 10 users) • **Enterprise: Custom** • **Domo AI Pro**: Token-based consumption ($0.05/credit) | **30-day free trial** (full platform) • **Free Developer Sandbox** (1 user, 100 MB data, no embedding) | Teams wanting AI-assisted analytics with transparent consumption pricing |
| **[Sisense](https://www.sisense.com/)** | **$1.1B valuation (2021)** • ~$150M ARR | **Launch: $399/mo** (20 GB, 2 designers, view-only embedding) • **Grow: $1,299/mo** (80 GB, 5 designers, 100 viewers, white-label, BYO LLM) • **Scale: Custom** (multi-tenant, HIPAA, 99.99% SLA) | **14-day free trial** (full Grow features) • **Free Developer Edition** (local only, 1 designer, no embedding, no white-label) | Product teams embedding analytics into customer-facing applications |
| **[Incorta](https://www.incorta.com/)** | **$1.2B valuation (2022 Series E)** • ~$100M ARR | **Pay-as-you-go** (metered per GB processed + compute hours) • **Incorta Cloud**: ~$2,500/mo starting (dedicated) • **Incorta Applications**: Included with platform license | **30-day free trial** (full cloud features) • **Free Community Edition** (on-prem, 5 GB data, 3 users, no Apps/Builder Agent) | Teams wanting to build operational apps (forms, workflows, approvals) on analytics data |
| **[GoodData](https://www.gooddata.com/)** | **$200M+ valuation** • ~$40M ARR | **Growth: $1,500/ws/mo** (1 workspace, 100 viewers, white-label) • **Enterprise: Custom** (multi-workspace hierarchy, parent-child sharing) | **30-day free trial** (full Enterprise features) • **GoodData.CN Community** (free, self-hosted, 5 workspaces, 20 viewers, no white-label) | SaaS companies needing embedded analytics with strict multi-tenant isolation |
| **[Sigma Computing](https://www.sigmacomputing.com/)** | **$1.5B valuation (2023 Series D)** • ~$80M ARR | **Custom** (starts ~$2,000/mo for 10 creators + viewers) • Per-creator + per-viewer model | **14-day free trial** (full features) • **No free tier** | Business users wanting spreadsheet-like exploration on live warehouse data |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending) — badges link to stargazers page*

| Project | ⭐ GitHub_Stars | Description | License | Best For |
|---------|---------|-------------|---------|----------|
| **[Apache Superset](https://github.com/apache/superset)** [![Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers) | **75,921** | Most feature-complete open-source BI platform. 40+ viz types, semantic layer, embedded SDK with guest-token auth & per-dashboard RLS, 40+ DB connectors via SQLAlchemy. Admin/Alpha/Gamma/Public roles, LDAP/OIDC/SAML. Docker Compose & Helm for HA. | Apache 2.0 | Teams wanting the deepest open-source BI feature set with embedded analytics and enterprise auth |
| **[Metabase](https://github.com/metabase/metabase)** [![Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers) | **50,938** | Friendliest open-source BI with AI on all plans (Ask Metabot, MCP server, drilldowns). 100,000+ companies. Open-source: signed URL embedding. White-label & per-viewer in paid Pro/Enterprise. Multi-tenant data segregation, SSO (SAML, LDAP, JWT, Google). | AGPL 3.0 | Teams prioritizing ease-of-use for non-technical users with simple embedding needs |
| **[Redash](https://github.com/getredash/redash)** [![Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers) | **28,926** | SQL-first query & visualization tool. 35+ data source connectors, scheduled refreshes. Limited embedding & RLS vs Superset. | BSD-2-Clause | SQL-fluent teams wanting fast query sharing without drag-and-drop complexity |
| **[Lightdash](https://github.com/lightdash/lightdash)** [![Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers) | **6,289** | dbt-native BI — your dbt models are the semantic layer. CLI with Git-based workflow (`preview`, `validate`, `deploy`). Agentic BI with MCP server (90% agent code approved, 85% data requests answered in 24 hrs). | MIT | dbt-centric teams wanting code-first, version-controlled analytics |

### 🛠 Additional Strong Open-Source Options

| Project | ⭐ GitHub_Stars | Description | License | Best For |
|---------|---------|-------------|---------|----------|
| **[Apache ECharts](https://github.com/apache/echarts)** [![Stars](https://img.shields.io/github/stars/apache/echarts?style=social&color=white)](https://github.com/apache/echarts/stargazers) | **58,000+** | Powerful charting & visualization library (not a full BI platform). 20+ chart types, WebGL/Canvas rendering, rich interactions. Embed in custom apps. | Apache 2.0 | Developers building custom analytics dashboards needing advanced visualizations |
| **[Grafana](https://github.com/grafana/grafana)** [![Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) | **60,000+** | Observability & analytics platform. Dashboarding, alerting, 100+ data sources (Prometheus, Loki, SQL, CloudWatch). Strong for time-series & infrastructure metrics. | AGPL 3.0 | Teams needing unified observability + business metrics dashboards |
| **[Evidence](https://github.com/evidence-dev/evidence)** [![Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers) | **6,500+** | Code-based BI: write markdown + SQL to build reports. Version-controlled, Git-based deployment. No drag-and-drop. | MIT | Analytics engineers wanting code-first, reproducible reporting |
| **[Cube](https://github.com/cube-js/cube)** [![Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers) | **16,000+** | Headless BI / semantic layer. Define metrics once, query via REST/GraphQL/SQL API. Pre-aggregations, caching, multi-tenancy. Embed in any frontend. | Apache 2.0 | Teams needing a headless semantic layer for embedded analytics |
| **[Preset](https://preset.io/)** [![Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers) | *(Managed Superset)* | Managed Superset offering with white-label embedding, viewer licensing, RLS, SOC 2 / HIPAA-eligible deployments. Not open source itself, built on Superset. | Proprietary | Teams wanting Superset without operational overhead |

> **Frameworks for building custom systems**: For **customer-facing embedded analytics with white-labeling**, **Apache Superset** is the most complete open-source answer—deepest ecosystem (40+ databases, 40+ charts, embedded SDK, RLS). For **non-technical business users**, **Metabase** offers the easiest onboarding, accepting that white-label embedding is paid. For **dbt-centric teams**, **Lightdash** inherits dbt models as the semantic layer with Git-based deployment. For **SQL-first ad-hoc analysis**, **Redash** provides 35+ connectors with minimal overhead. For **headless semantic layer**, **Cube** is the leading choice. **None of these ship prebuilt KPIs for ERP, HCM, or supply chain**—that packaged business content is what Oracle Fusion Analytics, Incorta Applications, and Sisense provide.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing/free tier details, company size, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Prebuilt analytics vs. general-purpose BI**: Oracle Fusion Analytics, Incorta Applications, and Sisense ship **packaged business content**—pre-built KPIs, data models, and dashboards for specific functions. Open-source tools (Superset, Metabase, Lightdash) provide **general-purpose BI platforms**; you build the business content yourself.
- **Embedding and white-labeling are often tier-gated**: Metabase's white-label and per-viewer features require **Pro/Enterprise**. Sisense's white-label embedding starts at **Grow ($1,299/mo)**. Superset's embedded SDK and RLS are **open source**.
- **Pricing models vary significantly**: ThoughtSpot includes **unlimited LLM tokens** at $50/user/mo. Power BI Pro is $10/user/mo with Premium capacity from $4,995/mo. Oracle Analytics Cloud is $2,000/OCPU/mo with unlimited users. Qlik uses capacity-based pricing. Domo AI Pro uses **token-based credit consumption**. Model total cost against your user count and data volume.
- **AI features have usage limits**: GoodData enforces a **Fair Usage Policy of 30 AI queries/day/user by default**. ThoughtSpot's Spotter includes **25 queries/month per user on Pro**. Verify AI limits before committing.

---

## 💖 Support

Thank you for checking out **Awesome-Prebuilt-Enterprise-Analytics**! If this list helps you evaluate analytics platforms, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new entries
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list curated and up to date!

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Prebuilt-Enterprise-Analytics&type=date&legend=top-left)

---

**Made for analytics leaders, BI developers, and platform teams evaluating prebuilt analytics and self-hosted BI infrastructure.**

Let's be honest about the gap between packaged enterprise analytics and open-source BI platforms.
