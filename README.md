# Awesome-Prebuilt-Enterprise-Analytics

# Top Prebuilt Enterprise Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Packaged Analytics Applications, Embedded BI & Self-Hosted Alternatives*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Prebuilt Enterprise Analytics**. These tools deliver packaged analytics experiences—pre-built dashboards, KPIs, and data models tailored to specific business functions (ERP, HCM, supply chain, finance)—rather than requiring every organization to build analytics from scratch.

**Examples** include Oracle Fusion Analytics, ThoughtSpot, Tableau, Power BI, Qlik, Domo, Sisense, Sigma Computing, GoodData, Incorta, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation for general-purpose BI**, but **no direct open-source equivalent to prebuilt enterprise analytics applications** like Oracle Fusion Analytics or Incorta Applications. **Apache Superset** is the most feature-complete open-source BI platform with 40+ visualization types, a semantic layer, embedded SDK, and native row-level security . **Metabase** offers the friendliest no-code experience with AI on all plans and 100,000+ companies using it . **Lightdash** is dbt-native, making your dbt models the semantic layer . The gap is packaged business content—pre-built KPIs for ERP/HCM/supply chain—which open-source projects do not ship.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Fusion Analytics](https://www.oracle.com/)**  
  Prebuilt analytics for Oracle Cloud Applications (ERP, HCM, SCM, CX) with pre-configured data models, KPIs, and dashboards. Oracle Analytics Cloud Enterprise Edition is **$2,000 per OCPU per month** with unlimited users . Includes augmented analytics (auto-profiling, join recommendations, "Explain" for key influencers), NL query via BI Ask in 28 languages, and no-code ML model development . **Best for**: Oracle Cloud Applications customers wanting packaged analytics without building a warehouse.

- **[ThoughtSpot](https://www.thoughtspot.com/)**  
  Agentic analytics platform with **Spotter AI Agents** (25 queries/month per user on Pro), search-driven insights, and automated change analysis . **Pro from $50/user/month** (billed annually), Enterprise for multi-tenant scale. **Unlimited LLM tokens included**—ThoughtSpot does not meter or charge for LLM usage . **Best for**: teams wanting search-first, AI-driven analytics with predictable per-user pricing.

- **[Tableau](https://www.tableau.com/)**  
  Visual analytics benchmark with **Tableau Cloud** (fully managed), **Tableau Server** (self-hosted for data residency/compliance), and **Tableau Next** (agentic layer on Agentforce 360) . **Standard from $15**, **Enterprise from $40** . Three license types: Creator, Explorer, Viewer. **Best for**: organizations needing visual exploration with flexible deployment (cloud, on-prem, or embedded).

- **[Power BI](https://powerbi.microsoft.com/)**  
  Microsoft's BI platform with **Pro at $10/user/month**, **Premium per user at $20/user/month**, and **Premium per capacity from $4,995/month** (or Fabric SKUs from **$262.80/month**) . Free account includes report creation; publishing/sharing requires Pro. **Best for**: Microsoft 365/Fabric ecosystem customers wanting integrated analytics with enterprise capacity options.

- **[Qlik Cloud Analytics](https://www.qlik.com/)**  
  Four tiers—**Starter, Standard, Premium, Enterprise**—with capacity-based pricing using **Data for Analysis** as the primary meter . Starter includes full analytics, Insight Advisor, Alerting, and 40+ data sources. Premium adds **Qlik Predict** (ML) and SAP/mainframe data movement. **Best for**: organizations wanting associative analytics with tiered capacity scaling.

- **[Domo](https://www.domo.com/)**  
  AI-powered BI platform with **Domo AI** features free (Beast Mode Assistant, SQL Assistant, Magic ETL Formula Assistant) and **Domo AI Pro** consumption-priced via token-based credit rate card . **Best for**: teams wanting AI-assisted analytics with transparent consumption pricing.

- **[Sisense](https://www.sisense.com/)**  
  Embedded analytics platform with **Launch at $399/month** (20GB storage, 2 designer seats, view-only embedding), **Grow at $1,299/month** (80GB, 5 designers, 100 viewers, white-label embedding, BYO LLM), and **Scale (custom)** with multi-tenant support, HIPAA readiness, and 99.99% SLA . **Best for**: product teams embedding analytics into customer-facing applications.

- **[Sigma Computing](https://www.sigmacomputing.com/)**  
  Spreadsheet-style interface over cloud data warehouses; users explore data with familiar formulas without advanced technical skills . **Best for**: business users wanting spreadsheet-like exploration on live warehouse data.

- **[GoodData](https://www.gooddata.com/)**  
  Embedded analytics with **workspace-based multi-tenancy**—each workspace has its own data, users, metrics, and dashboards, with parent-child hierarchy for sharing . AI queries subject to **Fair Usage Policy (30 queries/day/user by default)** . **Best for**: SaaS companies needing embedded analytics with strict multi-tenant isolation.

- **[Incorta](https://www.incorta.com/)**  
  Direct data mapping platform with **Incorta Applications** (GA v8.2)—build web apps on top of Incorta data using Builder Agent (natural-language) or AppKit CLI . Applications have **own database**, read Incorta data only (no write-back), and run under signed-in user permissions . Metered pay-as-you-go. **Best for**: teams wanting to build operational apps (forms, workflows, approvals) on analytics data.

## Open-Source GitHub Projects

- **[Apache Superset](https://github.com/apache/superset)**  
  The most feature-complete open-source BI platform (Apache 2.0) . **40+ visualization types** (time-series, geospatial, Sankey, pivot tables), semantic layer (datasets + metrics), **embedded SDK with guest-token auth and per-dashboard RLS**, native connectors for every major warehouse plus **40+ databases** via SQLAlchemy . **Access control**: Admin/Alpha/Gamma/Public roles with granular permissions; LDAP, OIDC, OAuth, SAML, database auth . Docker Compose for pilots, Kubernetes (Helm) for HA; caching + Celery/Redis for async queries . **Best for**: teams wanting the deepest open-source BI feature set with embedded analytics and enterprise auth.

- **[Metabase](https://github.com/metabase/metabase)**  
  The friendliest open-source BI tool with **AI on all plans** (Ask Metabot, MCP server, drilldowns, visual query builder) . **Trusted by 100,000+ companies**; open-source edition supports signed URL embedding, while **white-labeling and per-viewer features are in paid Pro/Enterprise tiers** . **Multi-tenant data segregation** with granular permissions; SSO via SAML, LDAP, JWT, Google . **Best for**: teams prioritizing ease-of-use for non-technical users with simple embedding needs.

- **[Lightdash](https://github.com/lightdash/lightdash)**  
  **dbt-native BI**—your dbt models are the semantic layer, inheriting existing work directly . **CLI with Git-based workflow**: `lightdash preview`, `lightdash validate`, `lightdash deploy` . Agentic BI with **MCP server**; fal reported **90% of agent-generated code approved** and **85% of data requests answered within 24 hours** . **Best for**: dbt-centric teams wanting code-first, version-controlled analytics.

- **[Redash](https://github.com/getredash/redash)**  
  SQL-first query and visualization tool (BSD-2-Clause) with **35+ data source connectors** and scheduled refreshes . **Limited embedding and RLS** compared to Superset . **Best for**: SQL-fluent teams wanting fast query sharing without drag-and-drop complexity.

### Additional Strong Open-Source Options

- **Preset** — Managed Superset offering with white-label embedding, viewer licensing, RLS, and **SOC 2 / HIPAA-eligible deployments** . Not open source itself, but built on Superset.
- **Redash** — Listed above; SQL-first alternative with 35+ connectors .

**Frameworks for building custom systems**: For **customer-facing embedded analytics with white-labeling**, **Apache Superset** is the most complete open-source answer—deepest ecosystem (40+ databases, 40+ charts, embedded SDK, RLS) . For **non-technical business users**, **Metabase** offers the easiest onboarding, accepting that white-label embedding is paid . For **dbt-centric teams**, **Lightdash** inherits dbt models as the semantic layer with Git-based deployment . For **SQL-first ad-hoc analysis**, **Redash** provides 35+ connectors with minimal overhead . **None of these ship prebuilt KPIs for ERP, HCM, or supply chain**—that packaged business content is what Oracle Fusion Analytics, Incorta Applications, and Sisense provide.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Prebuilt analytics vs. general-purpose BI**: Oracle Fusion Analytics, Incorta Applications, and Sisense ship **packaged business content**—pre-built KPIs, data models, and dashboards for specific functions. Open-source tools (Superset, Metabase, Lightdash) provide **general-purpose BI platforms**; you build the business content yourself.
- **Embedding and white-labeling are often tier-gated**: Metabase's white-label and per-viewer features require **Pro/Enterprise** . Sisense's white-label embedding starts at **Grow ($1,299/month)** . Superset's embedded SDK and RLS are **open source** .
- **Pricing models vary significantly**: ThoughtSpot includes **unlimited LLM tokens** at $50/user/month . Power BI Pro is $10/user/month with Premium capacity from $4,995/month . Oracle Analytics Cloud is $2,000/OCPU/month with unlimited users . Qlik uses capacity-based pricing . Domo AI Pro uses **token-based credit consumption** . Model total cost against your user count and data volume.
- **AI features have usage limits**: GoodData enforces a **Fair Usage Policy of 30 AI queries/day/user by default** . ThoughtSpot's Spotter includes **25 queries/month per user on Pro** . Verify AI limits before committing.

---

**Made for analytics leaders, BI developers, and platform teams evaluating prebuilt analytics and self-hosted BI infrastructure.**  
Let's be honest about the gap between packaged enterprise analytics and open-source BI platforms.
