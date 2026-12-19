# 👋 Hi, I'm William Grullon

**Senior Software Engineer** | Miami, FL
*Solutions Architecture, Data & AI for Government & Regulated Industries*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-william--grullon-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/william-grullon)
[![Website](https://img.shields.io/badge/Website-williamgrullon.com-2D5BE3?style=flat&logo=googlechrome&logoColor=white)](https://www.williamgrullon.com)

---

## 🚀 About Me

I build software for places where things can't break.

For **15+ years** I've worked in technology, the last decade building secure, scalable systems for government agencies and regulated industries: the Florida Department of Transportation, and before that, nuclear energy and utilities (Entergy, Exelon, Constellation). Now I apply that same rigor to AI systems and automation: LLM agents, MCP architectures, and intelligent workflow tools that hold up in high-compliance environments.

Currently contracted through **GFT to support FDOT District 6's Program Management Unit**, where I lead architecture and technical direction for internal tools and own the district's Power BI practice: workspaces, data governance, and reporting standards.

**Languages:** English · Spanish · Portuguese

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| **Frontend** | React, Angular, Next.js, TypeScript, JavaScript, HTML, CSS |
| **Backend** | C#, .NET, Node.js, Java, Python |
| **Databases** | SQL Server, PostgreSQL, MySQL, Oracle, NoSQL |
| **Cloud & DevOps** | Azure, AWS, Docker, GitHub Actions, Linux |
| **Reporting** | Power BI, SSRS, DAX, Azure SQL |
| **AI & Automation** | OpenAI API, LangChain, MCP Server Architecture, gRPC, WebSocket |
| **Other** | GIS/Roadway Data Integration, PeopleSoft, Agile, Scrum, Kanban |

---

## 💼 Experience

### GFT | Senior Software Engineer *(Mar 2024 to Present)*
*Contracted to FDOT District 6, Program Management Unit · Miami, FL*

Lead architecture and technical direction for internal government tools, from web applications to automated reporting pipelines, and own the district's Power BI governance: workspace structure, dataset standards, and best practices. Partner with stakeholders across technical, operational, and leadership levels to define requirements, deliver solutions, and train end users.

---

### Oriens LLC | Founder & Principal Consultant *(Dec 2023 to Present)*
*Remote / Miami, FL*

My consulting practice for AI systems and automation, bringing regulated-industry rigor to intelligent tools for businesses and public-sector teams. Selected projects:

- **Meeting Automation Platform:** AI-driven note-taking, voice-to-text, smart task extraction, and LLM-based summaries for government project managers. Next.js, PostgreSQL, OpenAI.
- **AI WhatsApp Agent:** Intelligent customer assistant handling contextual replies, task routing, and fallback logic. OpenAI, Baileys, gRPC, WebSocket.
- **Fleet Management Platform:** Inventory, customer history, and financials for an auto sales and rental business. React, Node.js, MySQL.
- **Automation Microservices:** Event-driven inter-agent communication and workflow orchestration. MCP servers, WebHooks, Docker.
- **Home Lab Infrastructure:** Self-hosted environment running autonomous agent systems, reverse proxies, and VPN-connected services.

---

### Endevor | Software Developer *(Oct 2016 to Dec 2023 · 7 years)*
*Wilmington, DE*

Delivered enterprise software for high-regulation industries, nuclear energy and utilities, supporting Entergy, Exelon, and Constellation. Core developer on the **Illuminate SaaS platform**, growing from feature work into technical leadership: mentored junior developers, executed database migrations with minimal downtime, and implemented scalable APIs including PeopleSoft integrations.

---

### G3hd Media | Technology & Business Consultant *(Mar 2011 to Oct 2016)*
*Wilmington, DE*

Strategic technology advisor to small businesses and startups, owning the client relationship end to end. Led website development, CRM integrations, cloud migrations, SEO/SEM campaigns, and workflow automation initiatives.

---

## 🔖 Notable Projects

### 📊 FDOT District 6: 5-Year Program Management Report
*GFT / FDOT District 6 · 2026*

Designed and delivered the authoritative 5-year work program funding report for District 6 program managers and leadership, eliminating manual data compilation from disparate systems.

- Built a multi-stage SQL Server pipeline consolidating funded project data across all active work program items and phases for a 7-year fiscal window (2026 to 2032)
- Implemented three-tier version precedence (Tentative, then Adopted, then Candidate) and deferred-row exclusion logic to ensure only the most current, authoritative data reaches decision-makers
- Delivered three reporting surfaces: **Excel workbook** for offline planning, **SSRS Paginated Report** on Power BI Government cloud (filterable by program manager), and a **Power BI Interactive Dashboard** for trend analysis and QA validation
- Integrated work program and project management data sources with cross-database joins and indexed output tables optimized for manager, project, and phase filtering

**Stack:** SQL Server · T-SQL · Power BI · SSRS · DAX · Power BI Government Cloud

---

### 🔒 [sqlserver-readonly-mcp](https://github.com/william-grullon/sqlserver-readonly-mcp)
*Open-source reference build · 2026*

A read-only Model Context Protocol (MCP) server in C# / .NET 8 that lets Claude query a SQL Server database through an approved reporting view layer only. Built on synthetic ERP data to show how an AI agent can answer business questions without write access or reach into sensitive columns.

- Two security layers: SQL Server permissions are the real control, and a T-SQL AST query guard in the server is defense in depth
- Allowlisted views, row cap, query timeout, and a JSONL audit log of every query
- 120 automated tests in CI, including permission denials and cell-for-cell reconciliation of Claude's answers against reference reports
- Includes a comparison build on Microsoft Data API Builder, with the trade-offs written up

**Stack:** C# · .NET 8 · SQL Server · T-SQL · Docker · GitHub Actions · MCP

---

### ☢️ Nuclear Unescorted Access Systems

Developed secure access control applications for critical nuclear infrastructure, ensuring compliance with stringent industry security protocols at Entergy, Exelon, and Constellation facilities.

---

## 🎓 Education & Certifications

- **Engineer's Degree, Computer Science**, University of Delaware
- **A.S., Computer Information Sciences**, Delaware Technical and Community College
- 🏅 Microsoft Certified: Power Platform Developer Associate
- 🏅 Diploma in Digital Marketing
- 📋 PMP (Project Management Professional), in progress

---

## 🌱 Currently Exploring

- Agentic AI systems and multi-agent architectures using LLMs and MCP servers
- SaaS tools and automation bots for government and enterprise workflows
- Mentoring and knowledge-sharing with the developer community