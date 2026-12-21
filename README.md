![Awesome Master Data Management (MDM) Banner](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗂️ Awesome-Master-Data-Management-MDM

## 🏆 Top Master Data Management (MDM) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Golden Records, Entity Resolution & Self-Hosted MDM Platforms*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Master Data Management (MDM)**. These tools create a single, trusted "golden record" for shared business entities—customers, products, suppliers, locations—by matching, merging, and governing data from multiple source systems so every team works from the same version of the truth.



**Examples** include SAP Master Data Governance, Informatica MDM, Stibo Systems, Reltio, Semarchy xDM, Profisee, Ataccama ONE, TIBCO EBX, Tamr, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence**, though the landscape is more fragmented than other data categories. **Pimcore** is the most established open-core platform—combining MDM, PIM, DAM, and CMS in one PHP/Symfony stack with a free Community Edition . **UnoPim Master Data Management** is the standout dedicated open-source MDM package—configurable entity types, golden record lifecycle, match inbox, survivorship rules, hierarchies, and REST API with OAuth2 . **miniMDM** offers a minimal, MIT-licensed MDM application with lifecycle states, duplicate detection, and inbound webhooks . **AtroCore** provides an enterprise-ready Business Application Platform with ready-made MDM/PIM/DAM solutions . The gap versus SaaS is **enterprise-scale matching, stewardship workflows, and compliance certifications**—Ataccama ONE and Semarchy provide SOC 2/ISO 27001, pre-built matching rules, and data quality suites that open-source projects approximate but do not fully replicate .



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Master Data Management (MDM) market is estimated at **$18B–$29B in 2025** and projected to reach **$21.6B–$32B in 2026** (growing at ~11–18% CAGR). Rather than being a winner-take-all market, the sector is **moderately fragmented**, with competition spread across large enterprise suites (SAP, Informatica, TIBCO) and specialized cloud-native or AI-driven vendors (Reltio, Semarchy, Profisee, Tamr).

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[SAP Master Data Governance (MDG)](https://www.sap.com/)** | Enterprise MDM integrated with SAP ERP and S/4HANA—centralized governance for customer, supplier, material, and finance data. Best for SAP-centric organizations. | ~$87/month (~$1,116/year) on SAP BTP Cloud Edition (up to 5,000 governed objects/month); S/4HANA on-prem is quote-based | SAP BTP Free Tier (free forever within BTP free tier volume limits; S/4HANA guided trial missions available) | ~€36.8B (~$40B) annual revenue (SAP SE) |
| **[Informatica MDM](https://www.informatica.com/)** | Enterprise MDM platform with matching, merging, and governance—multi-domain support for customer, product, supplier, and reference data. Best for large enterprises needing broad integration. | ~$200,000/year (enterprise-tier, scales to $2M+/year by domains, records, and IPUs) | No free trial for MDM (30-day trial / Free Data Loader available for adjacent IDMC Cloud Data Integration tools) | ~$1.68B annual revenue |
| **[TIBCO EBX](https://www.tibco.com/)** | Multi-domain MDM platform with data modeling, workflow, and governance. Best for enterprises needing a flexible, model-driven MDM platform. | ~$400–$500/month est. baseline (actual enterprise contracts typically $180,000–$850,000/year) | No self-service free trial (guided PoC / test drive available via sales) | ~$750M–$1B+ est. annual revenue (TIBCO / Cloud Software Group) |
| **[Reltio](https://www.reltio.com/)** | Cloud-native MDM with entity resolution, relationship graph, and real-time data delivery. Best for organizations wanting cloud-native MDM with graph-based relationships. | ~$200,000/year (record-volume based, scales to $2M+/year) | No self-service free trial (custom live demos available upon request) | ~$185M est. ARR ($1.7B Series E valuation; acquired by SAP in March 2026) |
| **[Stibo Systems](https://www.stibosystems.com/)** | Multi-domain MDM (STEP)—product, customer, supplier, location, and reference data governance. Best for organizations needing multi-domain MDM with strong data stewardship. | Enterprise quote-based (Azure Marketplace / direct; varies by domains, records, and environments) | No self-service free trial (time-limited guided PoC/evaluation for qualified enterprises) | ~$190M+ annual revenue (DKK 1.311B) |
| **[Ataccama ONE](https://www.ataccama.com/)** | Enterprise platform combining data quality, MDM, data catalog, and governance with stewardship workflows and SOC 2/ISO 27001. Best for enterprises wanting one unified DQ + MDM + governance platform. | ~$90,000–$110,000/year (median ~$133,000/year) | No self-service free trial (custom demos and guided PoC evaluations upon request) | ~$550M post-money valuation |
| **[Tamr](https://www.tamr.com/)** | AI-powered MDM—machine learning-driven entity resolution and data mastering for large, messy datasets. Best for organizations with complex, high-volume data needing ML-assisted matching. | ~$100/month est. directory baseline (enterprise output-based pricing per curated Tamr ID / golden record) | No self-service free trial (Guided PoC on a subset of customer data available) | ~$25M–$50M+ est. annual revenue ($90M+ VC raised) |
| **[Semarchy xDM](https://www.semarchy.com/)** | Intelligent Data Platform for MDM with SaaS (99.9% SLA, SOC 2/ISO 27001), Snowflake Native App, self-hosted cloud, and on-prem options. Best for organizations wanting deployment flexibility. | ~$9,900/year (Azure Marketplace entry tier, capped at ~50,000 golden records) | 30-day full-featured free trial (via Semarchy website, AWS, or Azure Marketplace) | ~$20M–$50M est. annual revenue |
| **[Profisee](https://www.profisee.com/)** | Fast, affordable Microsoft-centric MDM platform with Excel-based stewardship and integration with Dynamics 365, Power BI, and Azure. Best for Microsoft-centric organizations. | Mid-market volume-based pricing (positioned below $200k/year enterprise tools, based on record volume) | No self-service free trial (guided demos and PoCs available via sales) | ~$19M est. annual revenue |



## 🛠️ Open-Source GitHub Projects



- **[Pimcore](https://github.com/pimcore/pimcore)** [![GitHub_Stars](https://img.shields.io/github/stars/pimcore/pimcore?style=social&color=white)](https://github.com/pimcore/pimcore/stargazers)  

  **Open-core Data & Experience Management Platform**—combines **MDM, PIM, DAM, and CMS** in one PHP/Symfony stack . **Deployment**: self-hosted, any cloud, PaaS, Docker, Kubernetes—full control over infrastructure . **Openness**: open APIs (REST, GraphQL), open standards, **freely available Community Edition**; Professional, Enterprise, and PaaS editions are commercial . **Extensibility**: PHP/Symfony codebase enables unlimited customization . **Risk**: low vendor lock-in—open standards, standard database, portable data, no proprietary runtime dependencies . **Critical caveat**: **no SOC 2 or ISO 27001 certification**—self-hosted ensures data sovereignty, but compliance certification is your responsibility . **Time-to-market**: framework approach offers maximum flexibility but requires more initial development than turnkey SaaS . **Best for**: organizations wanting MDM, PIM, and DAM on one open-core platform with full hosting control and low lock-in.



- **[Splink](https://github.com/moj-analytical-services/splink)** [![GitHub_Stars](https://img.shields.io/github/stars/moj-analytical-services/splink?style=social&color=white)](https://github.com/moj-analytical-services/splink/stargazers)  

  **Probabilistic record linkage and entity resolution library** (Python, MIT)—built for deduplicating and linking millions of records at scale across DuckDB, Spark, Athena, and SQLite. **Best for**: data engineering teams building custom entity-resolution pipelines as the matching engine of a modern MDM stack.



- **[Zingg](https://github.com/zinggAI/zingg)** [![GitHub_Stars](https://img.shields.io/github/stars/zinggAI/zingg?style=social&color=white)](https://github.com/zinggAI/zingg/stargazers)  

  **AI-powered entity resolution and identity resolution engine** (Java/Python/Spark)—uses machine learning to match, deduplicate, and build golden records across large datasets with minimal manual rule writing. **Best for**: teams wanting scalable ML-driven entity resolution without enterprise SaaS lock-in.



- **[AtroCore](https://github.com/atrocore/atrocore)** [![GitHub_Stars](https://img.shields.io/github/stars/atrocore/atrocore?style=social&color=white)](https://github.com/atrocore/atrocore/stargazers)  

  **Enterprise-ready, highly configurable Business Application Platform** (PHP)—ready-made solutions for **MDM, PIM, DAM**, and more . **Best for**: organizations wanting a configurable platform for complex data management, system integration, and custom business applications.



- **[miniMDM](https://github.com/planemarlin/minimdm)** [![GitHub_Stars](https://img.shields.io/github/stars/planemarlin/minimdm?style=social&color=white)](https://github.com/planemarlin/minimdm/stargazers)  

  **Minimal, lightweight open-source MDM application** (MIT)—web interface, REST API, PostgreSQL backend . **Features**: define data objects in YAML/JSON config; CRUD through web UI or API; **lifecycle states** (draft → active → retired) with editing active records creating draft copies; **lifecycle policy flags** (`requires_draft`, `allow_retire`, `allow_direct_active_import`); **config-based validation rules** (`min`/`max`, `char_class`, `required_if`, `forbidden_if_absent`, cross-field `compare`) that **flag** rather than block saves; **duplicate detection** (same email/phone/name+country, case/spacing/punctuation ignored)—records flagged, never blocked or merged, reviewed on Duplicates page; **full record versioning** with revert; **complete audit log**; **data ownership & stewardship** fields; **inbound webhook receiver** (`POST /api/inbound/{schema}/{object}`) with YAML field mapping and draft lifecycle; **JWT authentication** with four roles (Viewer, Editor, Publisher, Admin); **schema-based access control**; **bulk import/export** (CSV/TSV/JSON, upsert by key); **full-text search**; **cross-object references and parent-child hierarchies** . **Requirements**: Python 3.11+, PostgreSQL 15+, or Docker . **Best for**: teams wanting a minimal, config-driven MDM application with governance flags and duplicate detection—without a full platform commitment.



- **[PieMDM](https://github.com/pieteams/piemdm)** [![GitHub_Stars](https://img.shields.io/github/stars/pieteams/piemdm?style=social&color=white)](https://github.com/pieteams/piemdm/stargazers)  

  **Open-source enterprise MDM system** (Go/Vue)—provides master data modeling, role-based access control, workflow approvals, and API-driven integration. **Best for**: teams looking for a lightweight Go/Vue-based MDM hub with built-in approval workflows.



- **[UnoPim Master Data Management](https://github.com/unopim/master-data-management)** [![GitHub_Stars](https://img.shields.io/github/stars/unopim/master-data-management?style=social&color=white)](https://github.com/unopim/master-data-management/stargazers)  

  **Open-source MDM package that turns UnoPim into a hub for governed master data**—sites, suppliers, customers, equipment, locations, or any business entity you model . **Core capabilities**: **configurable entity types** (fields, label, icon, menu position, record code strategy) with immutable schema versions; **golden records with lifecycle** (draft → active → retired → merged → erased) with optimistic locking and full history; **hierarchies and relations** (materialized paths for fast subtree reads, relation types with cardinality); **matching and match inbox** (score candidates with exact/fuzzy/token/phonetic/numeric/date comparators, stewards accept/create/reject, no double decisions); **merge, unmerge, and survivorship** (source priority, most recent, most complete, keep target, or manual choice); **code lists** (versioned, translatable, with aliases); **approvals** (maker-checker); **data access grants** (scoped by role/user/subtree); **import/export** (CSV/XLSX, JSONL/CSV to Laravel filesystem disks); **REST API** (`/api/v1/rest/masterdata` with OAuth2, API ACL, cursor pagination, ETags, Idempotency-Key, upsert by source system ID) . **Database**: MySQL 8.0.32+, MariaDB 10.11/11.8 LTS, or PostgreSQL 16 . **Best for**: organizations wanting a dedicated open-source MDM package with golden records, stewardship, matching, and survivorship—running alongside PIM or standalone.



- **[Yugandhar Open MDM Hub](https://github.com/yugandhar-mdm/yugandhar-open-mdm-hub)** [![GitHub_Stars](https://img.shields.io/github/stars/yugandhar-mdm/yugandhar-open-mdm-hub?style=social&color=white)](https://github.com/yugandhar-mdm/yugandhar-open-mdm-hub/stargazers)  

  **Open-source, self-hosted customer master data hub** (Apache 2.0)—**450+ documented services** (50+ composites, 400+ base-table services) . **Capabilities**: extensible customer model (people, organizations, accounts, addresses, phones, identifiers, groups, vehicles, preferences, properties, relationships); embedded validations, business rules, and **match-and-merge framework**; multilingual reference data; event management; paginated retrieval and search; **row-level audit history**; role-based authorization; JSR 107-compliant Ehcache caching . **Stack**: REST, ActiveMQ messaging, Spring Boot, Hibernate, JBoss, Maven, JTA transaction management . **Deployment**: Linux (CentOS, Ubuntu tested); MariaDB or Oracle preconfigured; Spring Boot embedded (Tomcat) or JEE container (JBoss EAP 7.1+) . **Critical caveats**: **no published GitHub releases**—review documentation and contact process before rollout; **no stated security certification**; requires Java JDK 1.8, MariaDB 10.3+/Oracle, Tomcat+ActiveMQ or JBoss-based setup . **Best for**: Linux teams wanting an open codebase for customer master data with validation, matching, and audit features already outlined.



### Additional Strong Open-Source Options



- **AURUM** — Vendor-agnostic MDM reference implementation (CC BY-NC-SA 4.0, v0.2.1)—five stages (ASSAY, UNEARTH, REFINE, UNFURL, MARK) across 7 domains; working profilers for customer/product/vendor/asset/location/employee/counterparty; RapidFuzz+Jaro-Winkler matcher; survivorship engine; LLM rule generator with human review . **Status**: active reference build—some components working, some scaffolded, some planned . **Best for**: teams studying MDM lifecycle architecture or building a custom implementation; not production-ready.

- **CluedIn** — Open-source MDM platform (PowerShell/Python SDKs)—starting point to get up and running with the CluedIn platform . **Best for**: teams wanting an open-source MDM platform with SDK support.



**Frameworks for building custom systems**: For **dedicated open-source MDM with golden records and stewardship**, **UnoPim Master Data Management** provides configurable entity types, match inbox, survivorship rules, and REST API—running alongside PIM or standalone . For **MDM combined with PIM, DAM, and CMS on one open-core platform**, **Pimcore** offers full hosting control and low lock-in—accepting no SOC 2/ISO 27001 certification . For **minimal, config-driven MDM with governance flags**, **miniMDM** provides lifecycle states, duplicate detection, and inbound webhooks in a lightweight package . For **customer master data with validation and matching**, **Yugandhar Open MDM Hub** offers 450+ services and an extensible model—accepting no published releases and manual infrastructure planning . **No open-source project matches Ataccama ONE's integrated DQ + MDM + catalog + governance suite** or **Semarchy xDM's multi-deployment flexibility with SOC 2/ISO 27001 on SaaS** .



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Open-source MDM is fragmented, not one platform**: UnoPim MDM, Pimcore, miniMDM, and Yugandhar each address different scopes—UnoPim for dedicated MDM with PIM, Pimcore for MDM+PIM+DAM+CMS, miniMDM for minimal config-driven MDM, Yugandhar for customer master data. None provides the integrated DQ+MDM+catalog+governance suite that Ataccama ONE offers .

- **Pimcore has no SOC 2 or ISO 27001 certification**: Self-hosted ensures data sovereignty, but **compliance certification is your responsibility**—Ataccama ONE and Semarchy xDM SaaS provide SOC 2/ISO 27001 . If your organization requires certified vendors, factor this into selection.

- **Yugandhar has no published GitHub releases**: Deployment teams should **review project documentation and contact process** before planning a rollout—there is no packaged release history and no stated security certification . Infrastructure requirements (Java 8, MariaDB/Oracle, Tomcat+ActiveMQ or JBoss) make planning essential .

- **AURUM is a reference implementation, not production-ready**: v0.2.1 has working profilers, matcher, and survivorship engine—but some components are scaffolded or planned . Use it to study MDM lifecycle architecture, not as a turnkey platform.

- **Ataccama ONE is proprietary with no open-source edition**: Pricing is quote-only—no free plan or open-source edition exists . It is also sold through AWS Marketplace . Semarchy xDM offers a **30-day full-featured free trial** and multiple deployment models from SaaS to on-premise .



---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Master-Data-Management-MDM&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Master-Data-Management-MDM&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Master-Data-Management-MDM&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Master-Data-Management-MDM&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated Master Data Management (MDM) resource! 🙏 If you found it helpful, please consider **starring ⭐, forking 🍴, and sharing** this repository with your network.

☕ **Buy me a coffee:** [Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

**Made for data governance leaders, MDM architects, and developers evaluating master data management and entity resolution infrastructure.**  

Let's make MDM choices more open, scope-aware, and honestly scoped.
