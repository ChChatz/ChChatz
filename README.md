<h1><img src="assets/header.svg" width="100%" alt="Christos Chatziioannou"></h1>

I build software that replaces manual finance and operations work, specifically internal web apps, ERP automations, and AI workflows that a person can check before anything counts.

Most of the processes I automate relied on knowledge that one person carried and no document contained. Therefore, a significant part of my work is getting that knowledge out of someone's head and turning it into something that can be tested.

I am a senior at Bentley University studying Information Technology in Accounting (May 2027), originally from Thessaloniki, Greece, and currently based in Boston.

<a href="https://www.linkedin.com/in/christoschatziioannou/"><img alt="LinkedIn profile" src="https://img.shields.io/badge/LinkedIn-Connect-0171BD?style=for-the-badge&labelColor=24292F"></a>
<a href="https://aisel.aisnet.org/ecis2026/bus_analytics/bus_analytics/9/"><img alt="ECIS 2026 paper" src="https://img.shields.io/badge/ECIS_2026-Read_the_paper-C8102E?style=for-the-badge&labelColor=24292F"></a>

## Featured project: [Personal ERP](https://github.com/ChChatz/personal-erp)

[![Personal ERP dashboard, showing demo data](https://raw.githubusercontent.com/ChChatz/personal-erp/main/docs/images/dashboard.png)](https://github.com/ChChatz/personal-erp)

[![CI status](https://github.com/ChChatz/personal-erp/actions/workflows/ci.yml/badge.svg)](https://github.com/ChChatz/personal-erp/actions/workflows/ci.yml)
[![GitHub stars](https://img.shields.io/github/stars/ChChatz/personal-erp?style=flat-square&label=Stars)](https://github.com/ChChatz/personal-erp/stargazers)

Personal ERP is a self-hosted personal finance tracker that runs entirely on your own machine, with one `docker compose up`.

- Imports bank statements from CSV files, PDFs through OCR, or the SimpleFIN API, and classifies the transactions with a local LLM.
- Rejects any statement whose balances do not reconcile.
- Counts nothing toward a balance or a budget until you approve it.

<img alt="Python" src="https://img.shields.io/badge/Python-24292F?style=flat-square&logo=python&logoColor=white"> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-24292F?style=flat-square&logo=fastapi&logoColor=white"> <img alt="React" src="https://img.shields.io/badge/React-24292F?style=flat-square&logo=react&logoColor=white"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-24292F?style=flat-square&logo=typescript&logoColor=white"> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-24292F?style=flat-square&logo=postgresql&logoColor=white"> <img alt="Docker" src="https://img.shields.io/badge/Docker-24292F?style=flat-square&logo=docker&logoColor=white"> <img alt="Ollama" src="https://img.shields.io/badge/Ollama-24292F?style=flat-square&logo=ollama&logoColor=white">

## Professional work

The code for these projects belongs to the companies, which is why the repositories are private.

<h3><img src="assets/force-factor.svg" width="100%" alt="Force Factor, AI Automation Developer"></h3>

*Supply Chain Intern from May to August 2026, part-time developer since*

I gather requirements from the people who will use each tool, design the system, and build it with AI-assisted development. The engineering team then reviews the hosted apps before they go live.

**Deployed**

- **Weekly cash forecast:** a 52-week, SKU-level view of supplier payments that replaced a manual Excel process. It now runs unattended in a container, so someone only has to save one workbook and the finished forecast is filed back automatically.<br><img alt="Python" src="https://img.shields.io/badge/Python-C8102E?style=flat-square&logo=python&logoColor=white"> <img alt="NetSuite" src="https://img.shields.io/badge/NetSuite-C8102E?style=flat-square"> <img alt="AWS S3" src="https://img.shields.io/badge/AWS%20S3-C8102E?style=flat-square"> <img alt="Docker" src="https://img.shields.io/badge/Docker-C8102E?style=flat-square&logo=docker&logoColor=white">
- **Retail order form:** a shared web app where the supply chain and sales teams enter, track, and correct orders, and then export them in a format that is ready for NetSuite.<br><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-C8102E?style=flat-square&logo=fastapi&logoColor=white"> <img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-C8102E?style=flat-square&logo=sqlalchemy&logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-C8102E?style=flat-square&logo=mysql&logoColor=white"> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-C8102E?style=flat-square&logo=javascript&logoColor=white"> <img alt="Docker" src="https://img.shields.io/badge/Docker-C8102E?style=flat-square&logo=docker&logoColor=white">
- **Chargeback dashboard:** sorts retailer penalties into disputable, not disputable, or needs checking, across four retail accounts. Each retailer has its own profile of rules, which means that a new one can be added without changing the tested engine.<br><img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-C8102E?style=flat-square&logo=javascript&logoColor=white"> <img alt="PHP" src="https://img.shields.io/badge/PHP-C8102E?style=flat-square&logo=php&logoColor=white"> <img alt="CodeIgniter" src="https://img.shields.io/badge/CodeIgniter-C8102E?style=flat-square&logo=codeigniter&logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-C8102E?style=flat-square&logo=mysql&logoColor=white"> <img alt="AWS S3" src="https://img.shields.io/badge/AWS%20S3-C8102E?style=flat-square">
- **Purchase order tools:** print, name, and file each batch of purchase orders from NetSuite, and then draft the email to the right manufacturer, saving an estimated 1 to 2 hours a week.<br><img alt="SuiteScript" src="https://img.shields.io/badge/SuiteScript-C8102E?style=flat-square"> <img alt="Google Apps Script" src="https://img.shields.io/badge/Google%20Apps%20Script-C8102E?style=flat-square&logo=googleappsscript&logoColor=white">
- **NetSuite line removal:** cleared 426 stranded order lines in 10 minutes, compared to an estimated 3.5 hours by hand.<br><img alt="SuiteScript" src="https://img.shields.io/badge/SuiteScript-C8102E?style=flat-square">

**Built, not yet in live use**

- **Inventory reconciliation app:** rebuilds the month-end comparison between NetSuite and the warehouse. When tested against a past close, it reproduced the results with zero differences across 877 item rows and 1,478 lot rows.<br><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-C8102E?style=flat-square&logo=fastapi&logoColor=white"> <img alt="pandas" src="https://img.shields.io/badge/pandas-C8102E?style=flat-square&logo=pandas&logoColor=white"> <img alt="SuiteQL" src="https://img.shields.io/badge/SuiteQL-C8102E?style=flat-square"> <img alt="Docker" src="https://img.shields.io/badge/Docker-C8102E?style=flat-square&logo=docker&logoColor=white">
- **NetSuite line closing:** reads the warehouse's cancellation reports and closes the matching order lines. So far, it has completed a test run that does not change any records.<br><img alt="Google Apps Script" src="https://img.shields.io/badge/Google%20Apps%20Script-C8102E?style=flat-square&logo=googleappsscript&logoColor=white"> <img alt="SuiteScript" src="https://img.shields.io/badge/SuiteScript-C8102E?style=flat-square">

<h3><img src="assets/hippokratis.svg" width="100%" alt="Hippokratis SA, internal tools"></h3>

*Started in 2024 and ongoing*

- **Python tools (2024):** three applications for procurement analysis and quote generation, integrated with the ERP, which reduced labor hours by 50%.
- **Internal app platform (in rollout):** a self-hosted home for the company's web tools, with single sign-on, per-user access, and containerized deployment.<br><img alt="Python" src="https://img.shields.io/badge/Python-0171BD?style=flat-square&logo=python&logoColor=white"> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0171BD?style=flat-square&logo=fastapi&logoColor=white"> <img alt="React" src="https://img.shields.io/badge/React-0171BD?style=flat-square&logo=react&logoColor=white"> <img alt="Docker" src="https://img.shields.io/badge/Docker-0171BD?style=flat-square&logo=docker&logoColor=white">
- **Apps for the platform:** a generator that turns an ERP export into a complete tender package, and a search tool that covers Greek public procurement data.<br><img alt="Python" src="https://img.shields.io/badge/Python-0171BD?style=flat-square&logo=python&logoColor=white"> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0171BD?style=flat-square&logo=fastapi&logoColor=white"> <img alt="React" src="https://img.shields.io/badge/React-0171BD?style=flat-square&logo=react&logoColor=white">

<details>
<summary><b>Earlier internships</b> (PwC Greece, Solv, Veltin)</summary>

- **PwC Greece (2025):** analyzed workflows for a public sector digital transformation project, and identified automation opportunities that led to an RPA solution in Power Automate.
- **Solv SA (2025):** mapped business processes and implemented Power Automate workflows integrated with the ERP.
- **Veltin SA (2023):** led the creation of company websites that met government accessibility criteria and secured a 50% matching grant.

</details>

<img src="assets/divider.svg" width="100%" alt="">

## Research

Chatziioannou, C., & Ogunseye, S. (2026). *Designing an AI-augmented decision support system for RFQ pricing in SMEs: An action design research study.* Proceedings of the European Conference on Information Systems (ECIS 2026), Milan, Italy. Published and presented at the conference. [Read it on AISeL](https://aisel.aisnet.org/ecis2026/bus_analytics/bus_analytics/9/)

This paper examines how a small company can adopt AI pricing recommendations responsibly, while keeping people in control of the decision. Specifically, it proposes **graduated autonomy**, a framework in which the level of human oversight can be raised or lowered as the system earns trust.

## Tools I work with

| Area | Tools |
| --- | --- |
| Languages | <img alt="Python" src="https://img.shields.io/badge/Python-24292F?style=flat-square&logo=python&logoColor=white"> <img alt="SQL" src="https://img.shields.io/badge/SQL-24292F?style=flat-square"> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-24292F?style=flat-square&logo=javascript&logoColor=white"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-24292F?style=flat-square&logo=typescript&logoColor=white"> <img alt="PHP" src="https://img.shields.io/badge/PHP-24292F?style=flat-square&logo=php&logoColor=white"> <img alt="Java" src="https://img.shields.io/badge/Java-24292F?style=flat-square&logo=openjdk&logoColor=white"> |
| Web and data | <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-24292F?style=flat-square&logo=fastapi&logoColor=white"> <img alt="React" src="https://img.shields.io/badge/React-24292F?style=flat-square&logo=react&logoColor=white"> <img alt="Node.js" src="https://img.shields.io/badge/Node.js-24292F?style=flat-square&logo=nodedotjs&logoColor=white"> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-24292F?style=flat-square&logo=postgresql&logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-24292F?style=flat-square&logo=mysql&logoColor=white"> <img alt="pandas" src="https://img.shields.io/badge/pandas-24292F?style=flat-square&logo=pandas&logoColor=white"> |
| ERP and automation | <img alt="NetSuite" src="https://img.shields.io/badge/NetSuite-24292F?style=flat-square"> <img alt="SuiteScript" src="https://img.shields.io/badge/SuiteScript-24292F?style=flat-square"> <img alt="SuiteQL" src="https://img.shields.io/badge/SuiteQL-24292F?style=flat-square"> <img alt="Google Apps Script" src="https://img.shields.io/badge/Google%20Apps%20Script-24292F?style=flat-square&logo=googleappsscript&logoColor=white"> <img alt="Power Automate" src="https://img.shields.io/badge/Power%20Automate-24292F?style=flat-square"> |
| AI | <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-24292F?style=flat-square&logo=claude&logoColor=white"> <img alt="MCP servers" src="https://img.shields.io/badge/MCP%20servers-24292F?style=flat-square"> <img alt="Ollama" src="https://img.shields.io/badge/Ollama-24292F?style=flat-square&logo=ollama&logoColor=white"> |
| Infrastructure | <img alt="Docker" src="https://img.shields.io/badge/Docker-24292F?style=flat-square&logo=docker&logoColor=white"> <img alt="Git" src="https://img.shields.io/badge/Git-24292F?style=flat-square&logo=git&logoColor=white"> <img alt="AWS S3" src="https://img.shields.io/badge/AWS%20S3-24292F?style=flat-square"> |

## Certifications

- Microsoft Office Specialist: Excel Expert (2026)
- Bloomberg Market Concepts (2025)

## At Bentley

- Honors Program, President's Scholarship and President's List
- President of the Student Government Association and of Bentley HELLAS
- Senior Advisor to the ISACA student group and the Eastern European Student Association
- Tutor at the CIS Sandbox, helping students with computer science coursework
- Resident Assistant for a community of 45 first-year students

I speak Greek, English, and some German.
