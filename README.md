# Awesome-Master-Data-Management-MDM

# Top Master Data Management (MDM) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Golden Records, Entity Resolution & Self-Hosted MDM Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Master Data Management (MDM)**. These tools create a single, trusted "golden record" for shared business entities—customers, products, suppliers, locations—by matching, merging, and governing data from multiple source systems so every team works from the same version of the truth.

**Examples** include SAP Master Data Governance, Informatica MDM, Stibo Systems, Reltio, Semarchy xDM, Profisee, Ataccama ONE, TIBCO EBX, Tamr, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, though the landscape is more fragmented than other data categories. **Pimcore** is the most established open-core platform—combining MDM, PIM, DAM, and CMS in one PHP/Symfony stack with a free Community Edition . **UnoPim Master Data Management** is the standout dedicated open-source MDM package—configurable entity types, golden record lifecycle, match inbox, survivorship rules, hierarchies, and REST API with OAuth2 . **miniMDM** offers a minimal, MIT-licensed MDM application with lifecycle states, duplicate detection, and inbound webhooks . **AtroCore** provides an enterprise-ready Business Application Platform with ready-made MDM/PIM/DAM solutions . The gap versus SaaS is **enterprise-scale matching, stewardship workflows, and compliance certifications**—Ataccama ONE and Semarchy provide SOC 2/ISO 27001, pre-built matching rules, and data quality suites that open-source projects approximate but do not fully replicate .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Ataccama ONE](https://www.ataccama.com/)**  
  **Enterprise platform combining data quality, MDM, data catalog, and governance**—matches and merges records into golden records with steward approval . **MDM capabilities**: stewardship workflows in the MDM web app, reference data management with effective dates/hierarchies/publishing/validation rules, hierarchy management, and data syndication via event handlers/publishers/export . **Deployment**: SaaS and managed deployment options; Linux, Windows, macOS, and web . **Critical caveat**: **proprietary software with no open-source edition**—pricing is quote-only . **Best for**: enterprises wanting one platform for MDM, DQ, catalog, and governance—accepting proprietary licensing and quote-based pricing .

- **[Semarchy xDM](https://www.semarchy.com/)**  
  **Intelligent Data Platform for MDM**—multiple deployment options to match control requirements . **Deployment models**: **SaaS** (fully managed, 99.9% SLA, SOC 2/ISO 27001, automatic updates), **Snowflake Native App** (runs natively in your Snowflake environment, no data movement), **Self-Hosted Cloud** (AWS/Azure, containerized, you control updates), and **Self-Hosted On-Premise** (full control for regulated industries) . **Free trial**: 30-day full-featured trial available from Semarchy website or Azure/AWS marketplaces . **Best for**: organizations wanting deployment flexibility from fully managed SaaS to on-premise—with SOC 2/ISO 27001 on the SaaS tier .

- **[SAP Master Data Governance (MDG)](https://www.sap.com/)**  
  **Enterprise MDM integrated with SAP ERP and S/4HANA**—centralized governance for master data domains including customer, supplier, material, and finance. **Best for**: SAP-centric organizations wanting MDM within the SAP ecosystem.

- **[Informatica MDM](https://www.informatica.com/)**  
  **Enterprise MDM platform** with matching, merging, and governance—multi-domain support for customer, product, supplier, and reference data. **Best for**: enterprises needing a proven, broad MDM platform with extensive integration.

- **[Stibo Systems](https://www.stibosystems.com/)**  
  **Multi-domain MDM**—product, customer, supplier, location, and reference data governance. **Best for**: organizations needing multi-domain MDM with strong data stewardship.

- **[Reltio](https://www.reltio.com/)**  
  **Cloud-native MDM**—modern data management platform with entity resolution, relationship graph, and real-time data delivery. **Best for**: organizations wanting cloud-native MDM with graph-based relationships.

- **[Profisee](https://www.profisee.com/)**  
  **Fast, affordable MDM**—Microsoft-centric platform with Excel-based stewardship and integration with Dynamics 365, Power BI, and Azure. **Best for**: Microsoft-centric organizations wanting MDM with familiar Excel workflows.

- **[TIBCO EBX](https://www.tibco.com/)**  
  **Master data management platform**—multi-domain MDM with data modeling, workflow, and governance. **Best for**: enterprises needing a flexible, model-driven MDM platform.

- **[Tamr](https://www.tamr.com/)**  
  **AI-powered MDM**—machine learning-driven entity resolution and data mastering for large, messy datasets. **Best for**: organizations with complex, high-volume data needing ML-assisted matching.

## Open-Source GitHub Projects

- **[UnoPim Master Data Management](https://github.com/unopim/master-data-management)**  
  **Open-source MDM package that turns UnoPim into a hub for governed master data**—sites, suppliers, customers, equipment, locations, or any business entity you model . **Core capabilities**: **configurable entity types** (fields, label, icon, menu position, record code strategy) with immutable schema versions; **golden records with lifecycle** (draft → active → retired → merged → erased) with optimistic locking and full history; **hierarchies and relations** (materialized paths for fast subtree reads, relation types with cardinality); **matching and match inbox** (score candidates with exact/fuzzy/token/phonetic/numeric/date comparators, stewards accept/create/reject, no double decisions); **merge, unmerge, and survivorship** (source priority, most recent, most complete, keep target, or manual choice); **code lists** (versioned, translatable, with aliases); **approvals** (maker-checker); **data access grants** (scoped by role/user/subtree); **import/export** (CSV/XLSX, JSONL/CSV to Laravel filesystem disks); **REST API** (`/api/v1/rest/masterdata` with OAuth2, API ACL, cursor pagination, ETags, Idempotency-Key, upsert by source system ID) . **Database**: MySQL 8.0.32+, MariaDB 10.11/11.8 LTS, or PostgreSQL 16 . **Best for**: organizations wanting a dedicated open-source MDM package with golden records, stewardship, matching, and survivorship—running alongside PIM or standalone.

- **[Pimcore](https://github.com/pimcore/pimcore)**  
  **Open-core Data & Experience Management Platform**—combines **MDM, PIM, DAM, and CMS** in one PHP/Symfony stack . **Deployment**: self-hosted, any cloud, PaaS, Docker, Kubernetes—full control over infrastructure . **Openness**: open APIs (REST, GraphQL), open standards, **freely available Community Edition**; Professional, Enterprise, and PaaS editions are commercial . **Extensibility**: PHP/Symfony codebase enables unlimited customization . **Risk**: low vendor lock-in—open standards, standard database, portable data, no proprietary runtime dependencies . **Critical caveat**: **no SOC 2 or ISO 27001 certification**—self-hosted ensures data sovereignty, but compliance certification is your responsibility . **Time-to-market**: framework approach offers maximum flexibility but requires more initial development than turnkey SaaS . **Best for**: organizations wanting MDM, PIM, and DAM on one open-core platform with full hosting control and low lock-in.

- **[miniMDM](https://github.com/planemarlin/minimdm)**  
  **Minimal, lightweight open-source MDM application** (MIT)—web interface, REST API, PostgreSQL backend . **Features**: define data objects in YAML/JSON config; CRUD through web UI or API; **lifecycle states** (draft → active → retired) with editing active records creating draft copies; **lifecycle policy flags** (`requires_draft`, `allow_retire`, `allow_direct_active_import`); **config-based validation rules** (`min`/`max`, `char_class`, `required_if`, `forbidden_if_absent`, cross-field `compare`) that **flag** rather than block saves; **duplicate detection** (same email/phone/name+country, case/spacing/punctuation ignored)—records flagged, never blocked or merged, reviewed on Duplicates page; **full record versioning** with revert; **complete audit log**; **data ownership & stewardship** fields; **inbound webhook receiver** (`POST /api/inbound/{schema}/{object}`) with YAML field mapping and draft lifecycle; **JWT authentication** with four roles (Viewer, Editor, Publisher, Admin); **schema-based access control**; **bulk import/export** (CSV/TSV/JSON, upsert by key); **full-text search**; **cross-object references and parent-child hierarchies** . **Requirements**: Python 3.11+, PostgreSQL 15+, or Docker . **Best for**: teams wanting a minimal, config-driven MDM application with governance flags and duplicate detection—without a full platform commitment.

- **[AtroCore](https://github.com/atrocore/atrocore)**  
  **Enterprise-ready, highly configurable Business Application Platform** (PHP, 245 stars)—ready-made solutions for **MDM, PIM, DAM**, and more . **Best for**: organizations wanting a configurable platform for complex data management, system integration, and custom business applications.

- **[Yugandhar Open MDM Hub](https://github.com/yugandhar-mdm/yugandhar-open-mdm-hub)**  
  **Open-source, self-hosted customer master data hub** (Apache 2.0)—**450+ documented services** (50+ composites, 400+ base-table services) . **Capabilities**: extensible customer model (people, organizations, accounts, addresses, phones, identifiers, groups, vehicles, preferences, properties, relationships); embedded validations, business rules, and **match-and-merge framework**; multilingual reference data; event management; paginated retrieval and search; **row-level audit history**; role-based authorization; JSR 107-compliant Ehcache caching . **Stack**: REST, ActiveMQ messaging, Spring Boot, Hibernate, JBoss, Maven, JTA transaction management . **Deployment**: Linux (CentOS, Ubuntu tested); MariaDB or Oracle preconfigured; Spring Boot embedded (Tomcat) or JEE container (JBoss EAP 7.1+) . **Critical caveats**: **no published GitHub releases**—review documentation and contact process before rollout; **no stated security certification**; requires Java JDK 1.8, MariaDB 10.3+/Oracle, Tomcat+ActiveMQ or JBoss-based setup . **Best for**: Linux teams wanting an open codebase for customer master data with validation, matching, and audit features already outlined.

### Additional Strong Open-Source Options

- **AURUM** — Vendor-agnostic MDM reference implementation (CC BY-NC-SA 4.0, v0.2.1)—five stages (ASSAY, UNEARTH, REFINE, UNFURL, MARK) across 7 domains; working profilers for customer/product/vendor/asset/location/employee/counterparty; RapidFuzz+Jaro-Winkler matcher; survivorship engine; LLM rule generator with human review . **Status**: active reference build—some components working, some scaffolded, some planned . **Best for**: teams studying MDM lifecycle architecture or building a custom implementation; not production-ready.
- **CluedIn** — Open-source MDM platform (PowerShell/Python SDKs)—starting point to get up and running with the CluedIn platform . **Best for**: teams wanting an open-source MDM platform with SDK support.

**Frameworks for building custom systems**: For **dedicated open-source MDM with golden records and stewardship**, **UnoPim Master Data Management** provides configurable entity types, match inbox, survivorship rules, and REST API—running alongside PIM or standalone . For **MDM combined with PIM, DAM, and CMS on one open-core platform**, **Pimcore** offers full hosting control and low lock-in—accepting no SOC 2/ISO 27001 certification . For **minimal, config-driven MDM with governance flags**, **miniMDM** provides lifecycle states, duplicate detection, and inbound webhooks in a lightweight package . For **customer master data with validation and matching**, **Yugandhar Open MDM Hub** offers 450+ services and an extensible model—accepting no published releases and manual infrastructure planning . **No open-source project matches Ataccama ONE's integrated DQ + MDM + catalog + governance suite** or **Semarchy xDM's multi-deployment flexibility with SOC 2/ISO 27001 on SaaS** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source MDM is fragmented, not one platform**: UnoPim MDM, Pimcore, miniMDM, and Yugandhar each address different scopes—UnoPim for dedicated MDM with PIM, Pimcore for MDM+PIM+DAM+CMS, miniMDM for minimal config-driven MDM, Yugandhar for customer master data. None provides the integrated DQ+MDM+catalog+governance suite that Ataccama ONE offers .
- **Pimcore has no SOC 2 or ISO 27001 certification**: Self-hosted ensures data sovereignty, but **compliance certification is your responsibility**—Ataccama ONE and Semarchy xDM SaaS provide SOC 2/ISO 27001 . If your organization requires certified vendors, factor this into selection.
- **Yugandhar has no published GitHub releases**: Deployment teams should **review project documentation and contact process** before planning a rollout—there is no packaged release history and no stated security certification . Infrastructure requirements (Java 8, MariaDB/Oracle, Tomcat+ActiveMQ or JBoss) make planning essential .
- **AURUM is a reference implementation, not production-ready**: v0.2.1 has working profilers, matcher, and survivorship engine—but some components are scaffolded or planned . Use it to study MDM lifecycle architecture, not as a turnkey platform.
- **Ataccama ONE is proprietary with no open-source edition**: Pricing is quote-only—no free plan or open-source edition exists . It is also sold through AWS Marketplace . Semarchy xDM offers a **30-day full-featured free trial** and multiple deployment models from SaaS to on-premise .

---

**Made for data governance leaders, MDM architects, and developers evaluating master data management and entity resolution infrastructure.**  
Let's make MDM choices more open, scope-aware, and honestly scoped.
