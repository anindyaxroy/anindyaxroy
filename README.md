<h1 align="center">Anindya Roy</h1>
 
<p align="center">
  <em>AI Architect · Intelligent Automation · Agentic Systems</em><br>
  Amsterdam, Netherlands
</p>
 
<p align="center">
  <a href="https://www.linkedin.com/in/anindya-roy-02969244">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:anindya.x.roy@outlook.com">Email</a>
</p>
 
---
 
I design and deliver enterprise automation and AI systems, with 15+ years across enterprise architecture, RPA, intelligent process automation and, more recently, generative and agentic AI. I'm a Principal Consultant at Infosys, where I co-chair an Intelligent Process Automation Centre of Excellence Team, and I completed an Executive MBA in AI & Analytics at the University of Amsterdam.
 
My current focus is a simple question: **can an AI system be trusted with a business decision?** My answer so far is yes, if every output is computed from real data, traceable to evidence, and checked by code or approved by a human before anyone relies on it.
 
## Featured projects
 
### [Camunda 8 Databricks connector](https://github.com/anindyaxroy/camunda-databricks-connector)
 
Lets a BPMN process call Databricks model serving, SQL, jobs, vector search and pipeline updates.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/anindyaxroy/camunda-databricks-connector/main/examples/credit-scoring.png" alt="Credit scoring process calling Databricks from Camunda" width="720">
</p>
 
- Retried jobs do not start a second Databricks run
- Credentials are only sent to Databricks domains, or hosts the operator allows
- Tested against a mock Databricks on a local Camunda; not yet run against a live workspace
 
### [deal-copilot](https://github.com/anindyaxroy/deal-copilot)
 
Turns customer discovery notes into an evidence-checked MEDDPICC scorecard, and turns a company name into a sourced research brief. Runs on Claude by default, with Mistral as a selectable alternative.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/anindyaxroy/deal-copilot/main/docs/screenshot-research.png" alt="deal-copilot research brief with trace and grade" width="720">
</p>
 
- The model extracts, code decides: scores, risk bands, stage gates and ROI maths are plain Python
- A "confirmed" element needs a verbatim quote from the notes, otherwise it drops to "partial"
- Research briefs cite every claim to a numbered source. Unknown source ids are removed and unsourced claims are labelled hypotheses
- Each brief shows how it was made, step by step, and grades itself with seven fixed checks
- Five-stage deal process whose gates read the scorecard, plus a value case with conservative, base and upside scenarios
- 40 offline tests, FastAPI web app, command line, demo mode that needs no API key
 
[Quick start](https://github.com/anindyaxroy/deal-copilot#quick-start) &nbsp;·&nbsp; [How the research brief is made](https://github.com/anindyaxroy/deal-copilot#how-the-research-brief-is-made) &nbsp;·&nbsp; [Known limits](https://github.com/anindyaxroy/deal-copilot#testing-and-known-limits)
 
### [BPMN Agentic Orchestration Validation Platform](https://github.com/anindyaxroy/AgenticOrchestrationValidationPlatform)
 
A reinforcement-learning agent that learns from process-mining findings on real BPMN event logs and produces process-optimisation recommendations under human-in-the-loop oversight.
 
- Six-stage disclosed pipeline from event log to recommendation
- Every number is computed from the uploaded file, nothing is hardcoded
- Reasoning is grounded in retrievable evidence rather than free-form LLM output
- Runs locally or as a full Docker stack
 
[Read the architecture](https://github.com/anindyaxroy/AgenticOrchestrationValidationPlatform/blob/main/ARCHITECTURE.md) &nbsp;·&nbsp; [Quick start](https://github.com/anindyaxroy/AgenticOrchestrationValidationPlatform#quick-start--docker-full-stack)
 
## Other work
 
| Project | What it does |
| --- | --- |
| [CVE Severity Prediction](https://github.com/anindyaxroy/CVE_Severity_Prediction_Classification) | Predicts the severity of a CVE at the moment of disclosure |
| [Invoice Exception Agent](https://github.com/anindyaxroy/invoice-exception-agent) | Invoices that fail three-way match pile up in an exception queue, and someone has to decide whether to pay, park or bounce each one. Includes a Camunda 8 BPMN and DMN design prototype |
 
## What I work with
 
**Process and automation:** BPMN, DMN, Camunda 8, process mining, RPA, intelligent process automation
**AI:** LLM agents (Claude and Mistral APIs), tool use and web search, retrieval-grounded reasoning, reinforcement learning, human-in-the-loop design
**Deal and value work:** MEDDPICC qualification, ROI and value cases, proof-of-value design
**Engineering:** Python, Java, Databricks APIs, FastAPI, pydantic, pytest, Jupyter, Docker, GitHub Actions
**Architecture:** enterprise and solution architecture, delivery leadership
 
## Let's talk
 
I'm interested in conversations about agentic AI in regulated environments, process mining, and what it takes to move agent prototypes into production. If you try [deal-copilot](https://github.com/anindyaxroy/deal-copilot/issues) or the [orchestration platform](https://github.com/anindyaxroy/AgenticOrchestrationValidationPlatform/issues) and something breaks, please open an issue. It helps more than a star.
 
