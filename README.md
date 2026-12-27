# Awesome-Global-Operations-Command-Center

## Top Global Operations Command Center Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Situational Awareness, Incident Coordination & Self-Hosted Command Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Operations Command Centers**. These tools give operators a unified operational picture—combining live location data, alerts, incident workflows, and communication channels—so teams can detect disruptions, coordinate response across distributed teams, and maintain a record for after-action review.

**Examples** include Palantir Gotham, ServiceNow, Datadog, PagerDuty, Everbridge, OnSolve, BlackBerry AtHoc, Esri ArcGIS, Hexagon, Samsara, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but fragmented open-source presence**, concentrated in **incident response tooling and geospatial COP platforms** rather than full enterprise command suites. **COMPACT** is the most complete open-source artifact surfaced—a browser-based, API-driven research platform for constructing and analyzing Common Operational Pictures with GIS layers, terrain analysis, and multi-domain object modeling. **Versus Incident** provides multi-channel incident alerting with on-call integrations. The gap versus SaaS is **managed enterprise scale and AI-driven risk intelligence**—Everbridge 360 AI evaluates risk events against people, assets, and locations, while Palantir Gotham integrates all-domain sensor data with AI-generated courses of action.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Gotham](https://www.palantir.com/platforms/gotham/)**  
  **Decision-making platform for AI-enabled operations**—integrates massive-scale data and deploys AI to warfighters, with a **live Common Operating Picture** combining all-domain historical data and streaming sensor views . **Mission planning**: AI-enabled structured workflows assemble and disseminate operational plans in doctrinal templates; AI surfaces dependencies and options based on live data . **Simulation**: evaluates courses of action—how long to move units, best extraction route given terrain, time to refuel and deploy air cover . **Continuous learning**: captures every decision and outcome, enabling after-action review and strategic effects analysis across operations . **Open and interoperable**: open APIs, open data formats, deployable cloud or on-premises . **Best for**: defense, intelligence, and national security organizations needing AI-enabled multi-domain operations planning.

- **[ServiceNow Service Operations Workspace](https://www.servicenow.com/)**  
  **Single pane of glass for on-call scheduling and major incident management**—eliminates disparate tools and spreadsheets, replacing third-party tools like PagerDuty for on-call and mobile/SMS escalations . **On-call scheduling**: intuitive UX to create, edit, manage schedules, members, notifications, conflicts, escalation triggers, and policies; notification preferences per schedule (weekend vs. weekday) with configurable attempts across email, voice, SMS, or Microsoft Teams . **Major Incident Management**: structured response processes powered by Playbooks, E2E visibility across impact and teams, conference calls or chat for mobilizing responders, and **automatic generation of post-incident reports** . **Now Assist**: generative AI for alert summarization, root cause analysis, self-healing recommendations, and post-incident summarization . **Best for**: IT and service operations teams already on ServiceNow wanting on-call and major incident management integrated into their platform—eliminating third-party tool costs.

- **[Datadog Incident Response](https://www.datadoghq.com/)**  
  **FedRAMP High-certified incident response**—the **only incident response platform with FedRAMP High certification** at time of publication . **Paging**: Datadog On-Call supports layered schedules, escalation policies, overrides, and individual quiet hours; responders choose push, SMS, or voice and can acknowledge, escalate, or declare from phone . **Coordination**: declaring an incident opens the channel, pages responders, and starts the bridge in one step; assign roles, record severity, post updates from workspace or Slack/Teams . **Timeline**: records status changes, chat activity, bridge transcripts, and signals from connected systems for post-incident reviews and audits . **Automation**: Workflow Automation gathers context, runs approved remediation, creates tickets, notifies stakeholders . **Best for**: government agencies and enterprises needing incident response within a FedRAMP High-certified environment—keeping sensitive operational data inside the certified boundary.

- **[PagerDuty Operations Cloud](https://www.pagerduty.com/)**  
  **AI-powered platform orchestrating the entire incident lifecycle**—named a **Leader and Outperformer in the 2026 GigaOm Radar for IT Incident Response Platforms** for the fourth consecutive year, with the highest average score across key feature evaluations . **Incident lifecycle orchestration**: unifies detection, mobilization, response execution, and post-incident learning in a continuous workflow . **Collaborative response**: synchronizes communications across Slack and Teams with a unified incident timeline; **Scribe Agent** uses generative AI to transcribe incident calls and generate timelines in real time . **Mobile incident operations**: responders mobilize teams, execute playbooks, collaborate, and approve actions from mobile devices . **AI agents**: SRE, Scribe, Insights, and Shift agents automate coordination, reduce manual effort, and accelerate response . **Integrations**: 700+ integrations ingesting signals to orchestrate response across people, machines, and software . **Best for**: enterprises needing a centralized system of action for time-critical operational work—trusted by nearly half of the Fortune 500.

- **[Everbridge 360 AI](https://www.everbridge.com/)**  
  **High Velocity Critical Event Management (CEM) platform**—unifies communications, real-time risk intelligence, and incident management with purpose-built AI . **360 AI Advisor**: natural language chat interface surfacing risks and impacts, explaining why each matters, and taking action on your behalf . **Risk Stream**: continuously identifies emerging threats worldwide, evaluates events against your people, assets, and locations, and transforms volumes of information into prioritized intelligence . **Protective Intelligence**: machine learning assesses severity across 45+ digital sources . **Prepare**: business continuity and IT disaster recovery planning with impact assessments, workflows, templates, and exercise management . **Bridge**: connects plans, impact assessments, dependency data, and resilience insights with intelligence, communications, and incident response . **Scale**: 7,300+ customers worldwide; instant multi-channel notifications . **Best for**: organizations needing end-to-end physical and digital critical event management with AI-driven risk intelligence.

- **[OnSolve One Call Now](https://www.onsolve.com/)**  
  **Critical event management with AI-powered risk intelligence and mass communication**—sends billions of alerts each year for businesses, SMBs, and government . **Communication channels**: email, SMS, and voice calls for large-scale notifications; effective during outages and crises . **Strengths**: easy-to-use voice interface on mobile, reliable real-time notification execution, multiple user access, broad communication channel availability, security and tracking for compliance and audits . **Limitations**: text/character limits require splitting messages; mobile app dashboard can look clunky; minor delays with thousands of simultaneous users; limited message customization . **Best for**: organizations needing reliable mass notification across multiple channels during emergencies—accepting some UI and customization limitations.

- **[BlackBerry AtHoc Command Center](https://www.blackberry.com/us/en/products/athoc)**  
  **Live coordination and after-action review in one workspace**—combines Dashboard, User Location Intelligence, and Geofence with live search and filtering . **Live User Layer**: displays personnel alongside alerts, events, and geofences; search/filter by distribution list or organization; user cards show location, recency, and contact methods; distinguishes live from last-known position . **Location History**: separate module for retrospective review—search by geofence, distribution list, and date range; displays dwelling records, entry/exit times, and time-based location trails; missing data remains visible as gaps, never inferred . **Security**: role-based permissions for live and historical views; activity logged for auditing; operates within **FedRAMP Class D (High) Certification**—the only CEM platform certified at this level . **Best for**: government agencies and enterprises needing live personnel tracking with auditable after-action review—accepting cloud-only availability for Command Center.

- **[Esri ArcGIS](https://www.esri.com/)**  
  **Geospatial platform for real-time situational awareness**—**ArcGIS Dashboards** and **Web AppBuilder** provide common operational pictures; **ArcGIS Workforce** enables field deployment and two-way communication . **Real-world result**: San Antonio's NCAA Final Four security used ArcGIS Workforce for field deployment and Dashboards for operations centers—tracking officer locations via GPS, reporting incidents with photos, and monitoring calls for service . **Common operational picture**: officers on foot had detailed maps of venues and schedules; operations centers tracked all personnel and incidents in real time; dashboards provided tactical views of people, services, assets, and events . **Best for**: public safety, event security, and emergency management organizations needing geospatial situational awareness—accepting Esri's commercial licensing.

- **[Hexagon](https://www.hexagon.com/)**  
  **Real-time remote monitoring with Control Room**—centralized control system monitoring harvesting and transportation operations in the field . **Capabilities**: automated workflows and optimized haulage to reduce emissions and climate risk; synchronized transport and cutting operations; information management for machines and fleets; command centers receiving real-time operational information . **Best for**: large-scale agriculture and field operations needing centralized real-time monitoring and logistics optimization.

- **[Samsara](https://www.samsara.com/)**  
  **Connected Operations Cloud for fleet and industrial operations**—**Fuel Command Center** consolidates fuel spend into one dashboard with opportunities ranked by dollars at stake; analyzes idling, out-of-network fueling, and potential fraud; enables one-click actions like in-cab idling alerts . **Fuel is up to 40% of fleet operational budget**—Samsara estimates $2B+ wasted in six months among US customers . **Truck Navigation**: plans cheapest fuel stop on route before truck leaves depot . **Best for**: fleet and logistics operators wanting to convert telemetry insights into immediate cost-saving actions.

## Open-Source GitHub Projects

- **[COMPACT](https://github.com/)**  
  **Open-source, browser-based, API-driven research platform for Common Operational Picture (COP) analysis**—supports kinetic and nonkinetic military operations, crisis management, CBRN, and geospatial decision support . **Unified scenario object model**: represents military, CBRN, SAR, crisis-management, POI, and GIS objects in a common structure . **Programmatic access**: REST API for automated creation, update, retrieval, and deletion of scenarios and objects . **GIS layer integration**: raster and vector layers, WMS-compliant services, KML, GeoJSON, TopoJSON, MVT . **Terrain-based analysis**: line-of-sight, flood-zone delimitation, terrain-profile, distance, and area tools . **Embeddable views**: scenario-specific COP views can be embedded into external dashboards . **Deployment**: cloud or local disconnected environments . **Best for**: researchers, military trainers, and crisis-management teams needing a configurable, open COP platform for multi-domain situational awareness—accepting research-software maturity rather than enterprise polish.

- **[Versus Incident](https://github.com/VersusControl/versus-incident)**  
  **Open-source incident management tool with multi-channel alerting**—supports Slack, Microsoft Teams, Telegram, Email, and Lark; compatible with any tool supporting webhook alerts . **Custom templates**: define alert messages using Go templates . **On-call integrations**: AWS Incident Manager and PagerDuty . **Configuration**: YAML-based with environment variables; Docker deployment in 60 seconds . **On-call wait minutes**: set minutes to wait for acknowledgment before triggering on-call—0 triggers immediately . **Best for**: DevOps teams wanting a self-hosted incident alerting tool with multi-channel notifications and on-call escalation—accepting that it is alerting-focused, not a full command center platform.

### Additional Strong Open-Source Options

- **Fleet Management System (Python)** — Comprehensive fleet management platform with real-time telematics via OBD-II, CAN bus, and GPS—600+ DTC codes, driver behavior detection, fuel analytics, predictive maintenance, geofence monitoring . **Best for**: fleet operators wanting an open-source telematics platform—accepting Python/FastAPI stack and automotive protocol integration.
- **Versus Incident (Go module)** — The Go package form of Versus Incident—importable into custom incident management applications . **Best for**: Go developers wanting to embed incident alerting into their own tooling.

**Frameworks for building custom systems**: For **geospatial COP construction and analysis**, **COMPACT** provides a browser-based platform with REST API, GIS layers, and terrain tools—accepting research-software maturity . For **incident alerting with multi-channel notifications**, **Versus Incident** provides Slack/Teams/Telegram/Email/Lark alerts with AWS Incident Manager and PagerDuty on-call integration . For **fleet telematics**, the **Fleet Management System** provides OBD-II/CAN bus/GPS collection with DTC analysis and geofence alerts . **No open-source project matches Palantir Gotham's AI-enabled multi-domain mission planning**, **Everbridge 360 AI's risk intelligence evaluation against people/assets/locations**, or **BlackBerry AtHoc's FedRAMP High-certified live personnel tracking with auditable location history** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Command center scope varies dramatically**: Palantir Gotham is a **defense/intelligence operations platform** for multi-domain mission planning . Everbridge and OnSolve are **critical event management** platforms for physical threats and mass notification . ServiceNow, Datadog, and PagerDuty are **IT incident response** platforms . Esri ArcGIS is a **geospatial situational awareness** platform . Hexagon and Samsara are **field/fleet operations** platforms . These solve different problems and are not interchangeable.
- **Open-source coverage is fragmented**: **COMPACT** is a **research software platform** for COP analysis—not an enterprise command center with managed SLAs or certified compliance . **Versus Incident** is **alerting-focused**—not a full incident lifecycle platform with on-call scheduling, escalation policies, or postmortem workflows. **No open-source project matches Everbridge's 360 AI risk intelligence** or **BlackBerry AtHoc's FedRAMP High certification** .
- **FedRAMP High certification is rare**: Datadog Incident Response is the **only incident response platform with FedRAMP High certification** at time of publication . BlackBerry AtHoc is the **only CEM platform certified at FedRAMP Class D (High)** . Government agencies needing certified incident response should verify current certification status before committing.
- **OnSolve One Call Now has documented limitations**: Text/character limits require message splitting; mobile dashboard can look clunky; minor delays with thousands of simultaneous users; limited message customization . Evaluate against your mass notification requirements.
- **Samsara's fuel waste estimate is vendor-published**: "$2B+ wasted in six months among US customers" is Samsara's own estimate—evaluate against your fleet's actual fuel spend and idling patterns .

---

**Made for operations leaders, incident commanders, and platform engineers evaluating command center and situational awareness infrastructure.**  
Let's be honest about the gap between fragmented open-source tooling and enterprise command center platforms.
