# Awesome-AI-Fraud-Detection-Prevention

# Awesome AI Fraud Detection & Prevention [![Awesome](https://awesome.re)](https://awesome.re)



Top AI Fraud Detection Prevention (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AI fraud detection & prevention software, real-time risk scoring & rules engines, device fingerprinting & bot mitigation libraries, anomaly detection & graph-based fraud ring analytics, identity/email/IP threat intelligence tools, and commercial SaaS fraud prevention platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Real-Time Risk Scoring, Decision & Rules Engines](#real-time-risk-scoring-decision--rules-engines)

  - [Device Fingerprinting, Bot Detection & Account Takeover (ATO) Prevention](#device-fingerprinting-bot-detection--account-takeover-ato-prevention)

  - [Anomaly Detection, Tabular ML & Deep Learning Fraud Frameworks](#anomaly-detection-tabular-ml--deep-learning-fraud-frameworks)

  - [Graph Analytics & Fraud Ring Detection Engines](#graph-analytics--fraud-ring-detection-engines)

  - [IP, Email, Phone & Identity Verification / OSINT Utilities](#ip-email-phone--identity-verification--osint-utilities)

  - [Stream Processing & Real-Time Feature Stores for Fraud](#stream-processing--real-time-feature-stores-for-fraud)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Real-Time Risk Scoring, Decision & Rules Engines



* [Radar (Open-Source Risk Engine)](https://github.com) - Open-source real-time risk control and anti-fraud decision engine supporting rule sets, velocity checks, and risk scoring models.

* [GoRules (ZEN Engine)](https://gorules.io) - High-performance open-source Business Rules Engine (BRE) written in Rust with decision tables and visual graphs for instant transaction risk scoring. ([Source Code](https://github.com))

* [Drools](https://drools.org) - Mature open-source business rules management system (BRMS) widely used by banks and fintechs for complex fraud rule evaluation and CEP. ([Source Code](https://github.com))

* [Open Policy Agent (OPA)](https://openpolicyagent.org) - General-purpose policy engine for enforcing real-time authorization, transaction limits, and compliance guardrails across microservices. ([Source Code](https://github.com))

* [Flagsmith / Unleash](https://getunleash.io) - Open-source feature management platforms used by risk teams for progressive rollouts, kill-switches, and shadow-scoring new fraud models. ([Source Code](https://github.com))



### Device Fingerprinting, Bot Detection & Account Takeover (ATO) Prevention



* [FingerprintJS (Open Source)](https://github.com) - Popular browser fingerprinting library that queries browser attributes to compute a visitor identifier for detecting multi-accounting and ATO.

* [ClientJS](https://github.com) - Open-source JavaScript library for collecting device, browser, screen, and OS metadata to generate digital device fingerprints.

* [CrowdSec](https://crowdsec.net) - Collaborative, open-source behavioral threat detection and IPS engine that blocks credential stuffing, brute-force attacks, and malicious bots. ([Source Code](https://github.com))

* [Anubis](https://github.com) - Open-source proof-of-work web AI/scraper firewall protecting login and checkout endpoints from automated bot floods.

* [ALTCHA](https://altcha.org) - Self-hosted, GDPR-compliant, open-source proof-of-work CAPTCHA alternative for blocking automated account creation and card-testing bots. ([Source Code](https://github.com))

* [SuperTokens / Keycloak](https://keycloak.org) - Open-source authentication platforms offering brute-force detection, adaptive MFA, session anomaly controls, and suspicious login alerts. ([Source Code](https://github.com))



### Anomaly Detection, Tabular ML & Deep Learning Fraud Frameworks



* [PyOD (Python Outlier Detection)](https://readthedocs.io) - Comprehensive open-source Python toolkit featuring 45+ algorithms (Isolation Forest, Autoencoders, ECOD, COPOD) for detecting fraudulent outliers. ([Source Code](https://github.com))

* [DeepGOD / PyGOD (Graph Outlier Detection)](https://pygod.org) - Open-source Python library dedicated to detecting structural and contextual anomalies (fraud rings, money laundering) in graphs. ([Source Code](https://github.com))

* [River](https://riverml.xyz) - Open-source Python library for online/streaming machine learning, ideal for training fraud models that adapt continuously to concept drift in real time. ([Source Code](https://github.com))

* [LightGBM](https://readthedocs.io) - High-speed gradient boosting framework by Microsoft serving as the industry workhorse for low-latency tabular credit card and payment fraud scoring. ([Source Code](https://github.com))

* [XGBoost](https://readthedocs.io) - Scalable distributed gradient boosting library heavily used in production payment fraud and chargeback prediction pipelines. ([Source Code](https://github.com))

* [CatBoost](https://catboost.ai) - Open-source gradient boosting library excelling on high-cardinality categorical fraud features (MCC codes, BINs, device models, IP ASNs). ([Source Code](https://github.com))

* [Alibi Detect](https://github.com) - Open-source Python library focused on outlier, adversarial, and drift detection for tabular, time-series, and text data.



### Graph Analytics & Fraud Ring Detection Engines



* [Neo4j Community Edition](https://neo4j.com) - Leading open-source graph database used to uncover synthetic identity rings, shared device/IP clusters, and circular money laundering paths. ([Source Code](https://github.com))

* [Memgraph](https://memgraph.com) - High-performance, in-memory open-source graph database built for real-time streaming fraud detection and sub-millisecond Cypher queries. ([Source Code](https://github.com))

* [Apache TinkerPop / JanusGraph](https://janusgraph.org) - Scalable, distributed open-source graph database optimized for analyzing massive multi-billion-edge transaction networks. ([Source Code](https://github.com))

* [NetworkX](https://networkx.org) - Python package for creating, analyzing, and visualizing complex entity-relationship graphs and connected fraud components. ([Source Code](https://github.com))



### IP, Email, Phone & Identity Verification / OSINT Utilities



* [Holehe](https://github.com) - Open-source OSINT tool that checks whether an email address is registered across 120+ platforms to evaluate digital footprint age and synthetic identity risk.

* [Sherlock](https://github.com) - Open-source digital footprint investigation tool for verifying username presence across social networks.

* [libphonenumber (Google)](https://github.com) - Google's open-source library for parsing, formatting, and validating international phone numbers and carrier types.

* [MaxMind GeoIP2 / GeoLite2 Readers](https://github.com) - Open-source libraries for resolving IP geolocation, ASN, and proxy/VPN indicators during transaction screening.

* [disposable-email-domains](https://github.com) - Community-maintained open-source blocklist of temporary and burner email providers used to prevent promo abuse and fake signups.



### Stream Processing & Real-Time Feature Stores for Fraud



* [Apache Flink](https://apache.org) - Stateful distributed stream processing engine for computing real-time sliding-window velocity features (e.g., transactions per card in 5 minutes). ([Source Code](https://github.com))

* [Feast](https://feast.dev) - Open-source operational feature store for serving low-latency historical and real-time fraud features to ML models in production. ([Source Code](https://github.com))

* [Bytewax](https://bytewax.io) - Open-source Python stream processing framework built on Timely Dataflow for real-time anomaly detection and fraud feature pipelines. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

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
