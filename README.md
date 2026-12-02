<div align="center">

![Awesome AI Fraud Detection & Prevention](assets/banner.svg)

# 🛡️ Awesome AI Fraud Detection & Prevention

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://awesome.re/badge.svg" alt="Awesome"/></a> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**Top AI Fraud Detection & Prevention Tools (Open-Source & SaaS)** 🌟 *Star this repo if you find it useful!* 🌟

</div>

A comprehensive, curated list of the best **open-source AI fraud detection & prevention software**, **real-time risk scoring & business rules engines**, **device fingerprinting & bot mitigation libraries**, **anomaly detection & graph-based fraud ring analytics**, **IP/email/phone OSINT & identity verification tools**, and **commercial SaaS fraud prevention platforms**. Designed for fintech engineers, data scientists, trust & safety teams, and cybersecurity architects building anti-fraud, AML, and account takeover (ATO) defense systems.

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [⚡ Real-Time Risk Scoring, Decision & Rules Engines](#-real-time-risk-scoring-decision--rules-engines)
  - [🕵️ Device Fingerprinting, Bot Detection & Account Takeover (ATO) Prevention](#️-device-fingerprinting-bot-detection--account-takeover-ato-prevention)
  - [🧠 Anomaly Detection, Tabular ML & Deep Learning Fraud Frameworks](#-anomaly-detection-tabular-ml--deep-learning-fraud-frameworks)
  - [🕸️ Graph Analytics & Fraud Ring Detection Engines](#️-graph-analytics--fraud-ring-detection-engines)
  - [🔍 IP, Email, Phone & Identity Verification / OSINT Utilities](#-ip-email-phone--identity-verification--osint-utilities)
  - [🌊 Stream Processing & Real-Time Feature Stores for Fraud](#-stream-processing--real-time-feature-stores-for-fraud)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)



---



## 🛠️ Open-Source Software

### ⚡ Real-Time Risk Scoring, Decision & Rules Engines

* [Unleash](https://github.com/Unleash/unleash) [![GitHub_Stars](https://img.shields.io/github/stars/Unleash/unleash?style=social&color=white)](https://github.com/Unleash/unleash/stargazers) - Open-source feature management platform used by risk teams for progressive rollouts, kill-switches, and shadow-scoring new fraud models.
* [Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa) [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) - General-purpose policy engine for enforcing real-time authorization, transaction limits, and compliance guardrails across microservices.
* [Flagsmith](https://github.com/Flagsmith/flagsmith) [![GitHub_Stars](https://img.shields.io/github/stars/Flagsmith/flagsmith?style=social&color=white)](https://github.com/Flagsmith/flagsmith/stargazers) - Open-source feature flagging and remote config service for safely deploying and A/B testing fraud rules in production.
* [Drools](https://github.com/apache/incubator-kie-drools) [![GitHub_Stars](https://img.shields.io/github/stars/apache/incubator-kie-drools?style=social&color=white)](https://github.com/apache/incubator-kie-drools/stargazers) - Mature open-source business rules management system (BRMS) widely used by banks and fintechs for complex fraud rule evaluation and CEP.
* [Easy Rules](https://github.com/j-easy/easy-rules) [![GitHub_Stars](https://img.shields.io/github/stars/j-easy/easy-rules?style=social&color=white)](https://github.com/j-easy/easy-rules/stargazers) - Lightweight Java rules engine for defining and executing simple business and anti-fraud rules.
* [Grule Rule Engine](https://github.com/hyperjumptech/grule-rule-engine) [![GitHub_Stars](https://img.shields.io/github/stars/hyperjumptech/grule-rule-engine?style=social&color=white)](https://github.com/hyperjumptech/grule-rule-engine/stargazers) - High-performance Rete-based rule engine written in Go for real-time transaction and risk evaluation.
* [GoRules (ZEN Engine)](https://github.com/gorules/zen) [![GitHub_Stars](https://img.shields.io/github/stars/gorules/zen?style=social&color=white)](https://github.com/gorules/zen/stargazers) - High-performance open-source Business Rules Engine (BRE) written in Rust with decision tables and visual graphs for instant transaction risk scoring.

### 🕵️ Device Fingerprinting, Bot Detection & Account Takeover (ATO) Prevention

* [Keycloak](https://github.com/keycloak/keycloak) [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers) - Open-source identity and access management platform offering brute-force detection, adaptive MFA, and suspicious login alerts.
* [FingerprintJS](https://github.com/fingerprintjs/fingerprintjs) [![GitHub_Stars](https://img.shields.io/github/stars/fingerprintjs/fingerprintjs?style=social&color=white)](https://github.com/fingerprintjs/fingerprintjs/stargazers) - Popular browser fingerprinting library that queries browser attributes to compute a visitor identifier for detecting multi-accounting and ATO.
* [Anubis](https://github.com/TecharoHQ/anubis) [![GitHub_Stars](https://img.shields.io/github/stars/TecharoHQ/anubis?style=social&color=white)](https://github.com/TecharoHQ/anubis/stargazers) - Open-source proof-of-work web AI/scraper firewall protecting login and checkout endpoints from automated bot floods.
* [CrowdSec](https://github.com/crowdsecurity/crowdsec) [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers) - Collaborative, open-source behavioral threat detection and IPS engine that blocks credential stuffing, brute-force attacks, and malicious bots.
* [SuperTokens](https://github.com/supertokens/supertokens-core) [![GitHub_Stars](https://img.shields.io/github/stars/supertokens/supertokens-core?style=social&color=white)](https://github.com/supertokens/supertokens-core/stargazers) - Open-source authentication platform with session anomaly controls, token theft detection, and MFA.
* [Coraza WAF](https://github.com/corazawaf/coraza) [![GitHub_Stars](https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white)](https://github.com/corazawaf/coraza/stargazers) - Enterprise-grade open-source Web Application Firewall (WAF) in Go for blocking automated API abuse and credential stuffing.
* [ALTCHA](https://github.com/altcha-org/altcha) [![GitHub_Stars](https://img.shields.io/github/stars/altcha-org/altcha?style=social&color=white)](https://github.com/altcha-org/altcha/stargazers) - Self-hosted, GDPR-compliant, open-source proof-of-work CAPTCHA alternative for blocking automated account creation and card-testing bots.
* [ClientJS](https://github.com/jackspirou/clientjs) [![GitHub_Stars](https://img.shields.io/github/stars/jackspirou/clientjs?style=social&color=white)](https://github.com/jackspirou/clientjs/stargazers) - Open-source JavaScript library for collecting device, browser, screen, and OS metadata to generate digital device fingerprints.

### 🧠 Anomaly Detection, Tabular ML & Deep Learning Fraud Frameworks

* [XGBoost](https://github.com/dmlc/xgboost) [![GitHub_Stars](https://img.shields.io/github/stars/dmlc/xgboost?style=social&color=white)](https://github.com/dmlc/xgboost/stargazers) - Scalable distributed gradient boosting library heavily used in production payment fraud and chargeback prediction pipelines.
* [PyTorch Geometric (PyG)](https://github.com/pyg-team/pytorch_geometric) [![GitHub_Stars](https://img.shields.io/github/stars/pyg-team/pytorch_geometric?style=social&color=white)](https://github.com/pyg-team/pytorch_geometric/stargazers) - Leading graph neural network (GNN) library for building deep learning models that detect complex transaction fraud rings.
* [LightGBM](https://github.com/microsoft/LightGBM) [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/LightGBM?style=social&color=white)](https://github.com/microsoft/LightGBM/stargazers) - High-speed gradient boosting framework by Microsoft serving as the industry workhorse for low-latency tabular credit card and payment fraud scoring.
* [PyOD (Python Outlier Detection)](https://github.com/yzhao062/pyod) [![GitHub_Stars](https://img.shields.io/github/stars/yzhao062/pyod?style=social&color=white)](https://github.com/yzhao062/pyod/stargazers) - Comprehensive open-source Python toolkit featuring 45+ algorithms (Isolation Forest, Autoencoders, ECOD, COPOD) for detecting fraudulent outliers.
* [CatBoost](https://github.com/catboost/catboost) [![GitHub_Stars](https://img.shields.io/github/stars/catboost/catboost?style=social&color=white)](https://github.com/catboost/catboost/stargazers) - Open-source gradient boosting library excelling on high-cardinality categorical fraud features (MCC codes, BINs, device models, IP ASNs).
* [River](https://github.com/online-ml/river) [![GitHub_Stars](https://img.shields.io/github/stars/online-ml/river?style=social&color=white)](https://github.com/online-ml/river/stargazers) - Open-source Python library for online/streaming machine learning, ideal for training fraud models that adapt continuously to concept drift in real time.
* [Alibi Detect](https://github.com/SeldonIO/alibi-detect) [![GitHub_Stars](https://img.shields.io/github/stars/SeldonIO/alibi-detect?style=social&color=white)](https://github.com/SeldonIO/alibi-detect/stargazers) - Open-source Python library focused on outlier, adversarial, and drift detection for tabular, time-series, and text data.
* [PyGOD (Graph Outlier Detection)](https://github.com/pygod-team/pygod) [![GitHub_Stars](https://img.shields.io/github/stars/pygod-team/pygod?style=social&color=white)](https://github.com/pygod-team/pygod/stargazers) - Open-source Python library dedicated to detecting structural and contextual anomalies (fraud rings, money laundering) in graphs.

### 🕸️ Graph Analytics & Fraud Ring Detection Engines

* [Neo4j Community Edition](https://github.com/neo4j/neo4j) [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers) - Leading open-source graph database used to uncover synthetic identity rings, shared device/IP clusters, and circular money laundering paths.
* [NetworkX](https://github.com/networkx/networkx) [![GitHub_Stars](https://img.shields.io/github/stars/networkx/networkx?style=social&color=white)](https://github.com/networkx/networkx/stargazers) - Python package for creating, analyzing, and visualizing complex entity-relationship graphs and connected fraud components.
* [Deep Graph Library (DGL)](https://github.com/dmlc/dgl) [![GitHub_Stars](https://img.shields.io/github/stars/dmlc/dgl?style=social&color=white)](https://github.com/dmlc/dgl/stargazers) - High-performance framework for graph neural networks widely used in large-scale financial fraud and AML detection.
* [Apache TinkerPop / JanusGraph](https://github.com/JanusGraph/janusgraph) [![GitHub_Stars](https://img.shields.io/github/stars/JanusGraph/janusgraph?style=social&color=white)](https://github.com/JanusGraph/janusgraph/stargazers) - Scalable, distributed open-source graph database optimized for analyzing massive multi-billion-edge transaction networks.
* [Memgraph](https://github.com/memgraph/memgraph) [![GitHub_Stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers) - High-performance, in-memory open-source graph database built for real-time streaming fraud detection and sub-millisecond Cypher queries.

### 🔍 IP, Email, Phone & Identity Verification / OSINT Utilities

* [Sherlock](https://github.com/sherlock-project/sherlock) [![GitHub_Stars](https://img.shields.io/github/stars/sherlock-project/sherlock?style=social&color=white)](https://github.com/sherlock-project/sherlock/stargazers) - Open-source digital footprint investigation tool for verifying username presence across social networks.
* [libphonenumber (Google)](https://github.com/google/libphonenumber) [![GitHub_Stars](https://img.shields.io/github/stars/google/libphonenumber?style=social&color=white)](https://github.com/google/libphonenumber/stargazers) - Google's open-source library for parsing, formatting, and validating international phone numbers and carrier types.
* [Holehe](https://github.com/megadose/holehe) [![GitHub_Stars](https://img.shields.io/github/stars/megadose/holehe?style=social&color=white)](https://github.com/megadose/holehe/stargazers) - Open-source OSINT tool that checks whether an email address is registered across 120+ platforms to evaluate digital footprint age and synthetic identity risk.
* [disposable-email-domains](https://github.com/disposable-email-domains/disposable-email-domains) [![GitHub_Stars](https://img.shields.io/github/stars/disposable-email-domains/disposable-email-domains?style=social&color=white)](https://github.com/disposable-email-domains/disposable-email-domains/stargazers) - Community-maintained open-source blocklist of temporary and burner email providers used to prevent promo abuse and fake signups.
* [AfterShip Email Verifier](https://github.com/AfterShip/email-verifier) [![GitHub_Stars](https://img.shields.io/github/stars/AfterShip/email-verifier?style=social&color=white)](https://github.com/AfterShip/email-verifier/stargazers) - Go library for email verification (syntax, MX records, disposable checks, SMTP) without sending emails.
* [MaxMind GeoIP2 Readers](https://github.com/maxmind/GeoIP2-python) [![GitHub_Stars](https://img.shields.io/github/stars/maxmind/GeoIP2-python?style=social&color=white)](https://github.com/maxmind/GeoIP2-python/stargazers) - Open-source libraries for resolving IP geolocation, ASN, and proxy/VPN indicators during transaction screening.

### 🌊 Stream Processing & Real-Time Feature Stores for Fraud

* [Apache Kafka](https://github.com/apache/kafka) [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers) - Distributed event streaming platform backbone for ingesting high-throughput payment and login events in real time.
* [Apache Flink](https://github.com/apache/flink) [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers) - Stateful distributed stream processing engine for computing real-time sliding-window velocity features (e.g., transactions per card in 5 minutes).
* [RisingWave](https://github.com/risingwavelabs/risingwave) [![GitHub_Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers) - Postgres-compatible distributed SQL streaming database for real-time fraud feature computation and materialized views.
* [Feast](https://github.com/feast-dev/feast) [![GitHub_Stars](https://img.shields.io/github/stars/feast-dev/feast?style=social&color=white)](https://github.com/feast-dev/feast/stargazers) - Open-source operational feature store for serving low-latency historical and real-time fraud features to ML models in production.
* [Bytewax](https://github.com/bytewax/bytewax) [![GitHub_Stars](https://img.shields.io/github/stars/bytewax/bytewax?style=social&color=white)](https://github.com/bytewax/bytewax/stargazers) - Open-source Python stream processing framework built on Timely Dataflow for real-time anomaly detection and fraud feature pipelines.



---



## ☁️ SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The dedicated AI in fraud management and detection market is valued at roughly **$14.7B–$17.5B (2025–2026)** within a broader Fraud Detection & Prevention sector of **$40B–$70B**, growing at an ~18%–19.6% CAGR. The sector is **moderately fragmented**: while major payment networks and legacy risk heavyweights hold strong enterprise share, rapid shifts toward agentic AI traffic, deepfakes, and specialized vertical needs continuously sustain a diverse ecosystem of agile, specialized SaaS platforms.

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Stripe Radar](https://stripe.com) | Machine-learning fraud prevention suite built directly into Stripe, trained on billions of global transactions to block card testing and chargebacks. | **Radar Standard:** $0.05/screened tx (or $10/mo); **Plus:** $0.07/tx ($14/mo); **Pro:** $0.09/tx ($20/mo) | **Free forever (Radar Lite):** AI card-payment & card-testing protection only (no custom rules, lists, or non-card methods) | ~$159B valuation (Feb 2026); ~$6.8B est. 2025 revenue |
| [Forter](https://forter.com) | Real-time e-commerce fraud prevention platform providing instant approve/decline decisions, chargeback protection, and abuse prevention across the buyer journey. | Custom enterprise contracts priced by GMV & transaction volume (no public list price) | No free plan or self-serve trial; sales-led product demo & custom ROI analysis only | $3B valuation; ~$110M–$200M est. revenue |
| [Riskified](https://riskified.com) | AI-driven e-commerce fraud and risk intelligence platform offering guaranteed chargeback protection, account security, and policy abuse prevention. | Commission-based: ~0.7%–5% per approved/guaranteed order (free app install on Shopify/Shift4Shop) | No free plan or traditional free trial; free to install on Shopify/Shift4Shop, sales-led demo/evaluation | ~$1.40B market cap (NYSE: RSKD); ~$340M–$401M TTM revenue |
| [Signifyd](https://signifyd.com) | Commerce protection platform combining machine learning, big data, and financial guarantees to automate order approval and prevent friendly fraud. | Starts at ~$1,500/mo per storefront + ~0.8% of protected GMV (~$1,000/yr basic directory entry) | **14-day to 30-day free trial** (via Shopify/BigCommerce) to test integration & dashboard | $1.34B valuation; ~$100M–$290M+ est. revenue |
| [Sift](https://sift.com) | AI-powered Digital Trust & Safety platform protecting businesses against payment fraud, account takeover (ATO), content abuse, and promo abuse. | Starts around ~$500/mo (~$0.06/API call; median enterprise contract ~$150,000/yr) | No free plan or self-serve trial; sales-led product demo & customized sandbox evaluation only | $1B+ valuation; ~$100M–$150M+ est. revenue |
| [Sardine](https://sardine.ai) | AI risk platform unifying device intelligence, behavioral biometrics, KYC/AML compliance, and real-time payment fraud prevention for fintechs. | Starts around ~$15,000/yr minimum commitment (median enterprise ~$93,000–$95,000/yr) | No free plan or self-serve trial; sales-led demo & scoped sandbox evaluation only | $660M valuation (Feb 2025 Series C) |
| [SEON](https://seon.io) | Fraud prevention and AML compliance platform leveraging real-time digital footprint analysis (email, phone, IP), device fingerprinting, and white-box ML. | **Starter Plan:** $699/mo (includes 2,500 fraud checks/mo, up to 10 users, 50 custom rules) | No permanent free plan; **30-day free trial** via Shopify or upon sales request | $500M valuation (Series B); ~$89.8M est. revenue |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Fraud-Detection-Prevention&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Fraud-Detection-Prevention&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome AI Fraud Detection & Prevention**! 🙏

If this curated list helped you discover useful tools or research, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new open-source fraud detection tools
- 📢 **Sharing** it with your engineering, data science, and trust & safety teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!
