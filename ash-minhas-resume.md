# Ash Minhas

**Senior engineering leadership · AI strategy · Cloud and mobile architecture**

New York City Metropolitan Area · [ashminhas@gmail.com](mailto:ashminhas@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ashminhas/)

I’ve spent 20 years building engineering teams, shaping technology strategy and delivering enterprise software. At Lloyds, I led delivery across a 49-person mobile banking programme. At IBM, I built international teams and advised banks on AI investments. I’ve staffed and led multimillion-dollar engagements while staying hands-on with cloud architecture and applied AI. I’m a co-inventor on two US patents.

[Portfolio](https://www.ashminhas.com/) · [Two-page PDF](https://www.ashminhas.com/ash-minhas-resume.pdf)

## Experience

### IBM

_Oct 2017 – present · New York, NY_

#### Practice Manager, Technical Content · IBM Creative

**Technical leadership, applied AI and engineering practices**

_Oct 2024 – present_

I manage a team of seven and set engineering standards for our public code and demos. I work with IBM Research and watsonx product teams to test models before launch. I build prototypes, review architecture and approve code changes. I’m responsible for hiring, performance reviews, salary recommendations and promotions.

- I wrote reusable code to quantize pre-release Granite models and taught my team how to run them on laptops.
- I tested Llama 4 on watsonx.ai before launch and developed prompts to identify exercise equipment in photos for a personal trainer demo.
- I built a Python prototype using DeepSeek-R1 and retrieval-augmented generation (RAG) to draft responses to enterprise requests for proposals.
- I promoted two team members and coached two others who moved into developer advocacy and technical education.

##### Preparing Granite for local inference

I coordinated access to pre-release model checkpoints with IBM Research and alerted my team as new builds became available. I converted checkpoints to GGUF, quantized them and ran them on my laptop using llama.cpp and Ollama. I also tested Granite 3 and 3.1 on watsonx.ai and reported compatibility issues directly to researchers through launch day.

I walked my team through my quantization code. They used it to develop a tutorial comparing quantization levels. Over successive releases, several team members learned to prepare and run models independently. I continued to guide use case selection and troubleshoot problems with them.

[AI model launches](https://www.ashminhas.com/work/ibm-ai/)

##### Designing multimodal applications with Granite Vision and Llama 4

My team and I developed the concept for an AI stylist. I proposed using Granite Vision 3.2 to identify clothing and a separate Granite reasoning model to assemble outfits. I showed my team how to package the demo in Streamlit.

I adapted that pattern for a personal trainer using Llama 4 Scout. I worked with the watsonx product and engineering teams to test the pre-release inference endpoint and refine the image recognition prompts. My team turned the working prototype into a tutorial that used the same model to recommend workouts based on the available equipment.

##### Drafting enterprise proposals with DeepSeek-R1

My experience writing proposals at IBM Consulting inspired this prototype. Early responses were generic, so I combined a public New York State RFP with two IBM Cloud articles to give the model context about the buyer’s requirements and IBM’s capabilities.

I converted the RFP to Markdown with Docling and used LangChain to split the sources into 500-character chunks with a 50-character overlap. I generated embeddings locally with Ollama and indexed them in FAISS. The application retrieved ten passages per query for DeepSeek-R1 Distill Llama 70B on watsonx.ai.

In my judgment, the result was a useful starting point that still needed substantial review. I walked my team through the implementation. They refined the example and wrote the tutorial we published together.

[DeepSeek-R1 proposal prototype](https://www.ashminhas.com/work/deepseek-rfp/)

##### Teaching engineering practices through code review

Several team members were new to version control and containerization. I taught those fundamentals, then asked my team to set up our public GitHub repository and decide how contributions should work.

They wrote the coding standards and contribution guidelines and implemented automated checks. I review proposed changes, challenge design choices and give final approval before code goes public.

[IBM Labs developer tutorials on GitHub](https://github.com/IBM-Labs/developer-tutorials)

##### Preparing developer demos for IBM Bob

Early access to IBM Bob gave me time to explore the product with its developers. I led my team in selecting software engineering tasks that would demonstrate its capabilities at launch. I reviewed the code and demos before publication.

#### Engagement Leader · IBM Innovation Studio

_Jul 2022 – Oct 2024_

In New York, I led 51 executive engagements for client delegations from 11 countries. These engagements influenced $405M in IBM’s sales pipeline. My work ranged from studio tours and executive briefings to workshops on IBM Z mainframes, storage, enterprise technology and consulting services.

- I worked with account teams to understand each client’s priorities, then set the agenda and brought in the right IBM specialists.
- I tailored each workshop to the decision at hand. I used IBM Design Thinking and Gamestorming techniques to help executive vice presidents, business unit leaders and heads of engineering and architecture compare options.
- I helped startups explore partnerships with IBM and worked with business partners to identify services they could offer clients using IBM technology.

##### Evaluating data and AI opportunities in commercial banking

I adapted the Market Opportunity Navigator into reusable exercises for financial services clients evaluating AI investments. At a large US bank, I facilitated a session for about 25 people exploring how transaction data could help commercial clients.

We considered cash flow forecasts, industry benchmarking, lending opportunities, a chatbot and services the bank could develop jointly with clients. I guided participants as they weighed potential value against implementation effort, data availability and regulatory constraints.

Participants left with a visual opportunity matrix and their own assessment of which ideas were feasible and worth pursuing. The IBM account team took the work forward.

[Read the AI strategy case study](https://www.ashminhas.com/work/ai-strategy/)

#### Technology Lead · IBM Consulting · IBM iX

_Oct 2017 – Jul 2022_

I led delivery through managers who ran our offshore teams day to day. On engagements typically worth $1M–$10M, I set the architecture, staffed the work within budget and was accountable to the client for delivery.

- I wrote proposals, statements of work and RFP responses, estimated engineering effort and advised executives on vendors and build-versus-buy decisions.
- At BP, I recruited six developers for a new nine-person team in Chicago. We launched pre-ordering in two markets within six months of starting recruitment.
- For New York City, I led the move to Azure and wrote integration services for a production platform that connected multiple agencies.

##### BPme · A new team and two markets in six months

The London and Romania teams had no capacity to add pre-ordering. After reviewing the architecture with the UK team, I proposed a way for Chicago to build and release the feature independently.

I recruited six developers and worked with a project manager and a business analyst. We embedded an Azure-backed React application in BPme and used feature flags to control rollout by market. I trained BP’s contractors as they joined. Working with BP and its retail integration partners, we launched in two markets within six months of starting recruitment.

[Read the BP case study](https://www.ashminhas.com/work/bpme/)

##### New York City · Secure data sharing across agencies

The city had chosen Azure to replace a legacy on-premises system. I defined the target architecture and migration approach and led the team building the infrastructure for secure data exchange between agencies.

I built microservices on Azure App Service to close gaps in the existing integrations. We provisioned infrastructure with Terraform through Azure DevOps pipelines and managed changes in Azure DevOps. The platform went into production supporting several city applications, including e-arraignment.

[Read the Azure case study](https://www.ashminhas.com/work/nyc-data/)

##### NYC schools · Provisioning 300,000 iPads in four weeks

When schools closed during COVID-19, we had four weeks to provision 300,000 iPads. I worked with Apple on a repeatable configuration package, agreed device settings with the Department of Education and coordinated activation with carriers and staging vendors.

I designed reporting that traced each iPad to its software, technician and workbench. I used the live data to forecast completion and identify bottlenecks. Working with staging teams and technology partners, we tested changes to hardware and provisioning steps and finished in four weeks.

[Read the NYC schools case study](https://www.ashminhas.com/work/nyc-schools/)

##### NYC Social Services · Shared engineering standards

Teams at the Department of Homeless Services used different approaches to design and development. I defined shared standards and worked with designers and engineers to build reusable Angular components. We developed training and taught roughly 70–80 staff how to use the approach.

### Lloyds Banking Group

_Jan – Aug 2017 · London, UK_

#### Mobile Platform Engineering Lead (contract)

I led delivery across a 49-person programme to rebuild mobile banking for Lloyds Bank, Halifax and Bank of Scotland. I helped define the technical strategy for Mobile 3.0. We launched iOS and Android apps using a shared codebase and delivery pipelines.

- I hired engineers and helped organize feature teams and engineering guilds. The teams included 14 iOS developers, 14 Android developers, 12 testers, five business analysts and four UX designers.
- I introduced cloud testing with Perfecto. We automated over 80% of test cases and shortened regression testing across the three brands.
- I helped build the DevOps team and connected Jira and engineering tools to live dashboards so feature teams could track delivery across the programme.

##### Replacing manual device testing across three brands

Testers had to find a physical phone, connect it to a computer and install a build before running a test. Every new feature added to the regression workload across brands and operating systems.

I introduced Perfecto, and the team moved regression tests to cloud-hosted devices. Automated tests could then run without anyone setting up each phone. The guilds gave engineers a way to share practices across feature teams as we rebuilt the platform.

[Read the Lloyds case study](https://www.ashminhas.com/work/lloyds/)

##### Proving Mac security controls before procurement

Developers had to leave their MacBooks in the office because the bank couldn’t enforce the same controls it used on Windows. I negotiated access to a Jamf environment before procurement, configured the policies and demonstrated remote management on working Macs. IT security approved off-site use of the managed devices.

### IBM Consulting

_Oct 2014 – Dec 2016 · London, UK_

#### Mobile Architect · Apple and IBM partnership

I joined the Apple and IBM partnership early to help enterprise clients identify where mobile technology could improve day-to-day work. I worked with local Apple teams to bring clients to design workshops in Cupertino and turn the findings into business cases, architectures and delivery plans.

- To test our assumptions, I spent my first few days on the BSH project shadowing a field service engineer on washing machine repair calls across London. Those visits helped us decide what the iPad app needed to do and which skills to look for as we built the team.
- I designed the architecture for Citi Mobile Lite and co-led the team that built it in 120 days. It was the first banking app for Apple Watch.

##### BSH Hausgeräte · What we learned on repair calls

I watched the engineer wait for a laptop to start up just to update a single field. During one repair, a neighbor came over to ask about supplies. That told us how much customers trusted the engineer’s advice. We saw two ways the iPad could help. It could speed up routine updates and, through bInforming, help engineers recommend parts, accessories and replacement appliances.

I worked with BSH and Apple to define the apps’ requirements. We based the business case on time saved in the field and projected a five-year payback. When BSH chose closer integration with SAP, I outlined the trade-offs and rearchitected the solution to work with SAP Mobile Platform. I interviewed engineers in Romania and worked with the client-facing team in Munich.

[Apple’s BSH Hausgeräte case study](https://www.apple.com/business/enterprise/success-stories/manufacturing/bsh/)

##### Citi · The first banking app for Apple Watch

Citi wanted to be first to market. We had limited access to Apple Watch hardware and no confirmed launch date. I proposed a separate app with a focused set of features so we could ship independently of Citi’s main banking app.

I coordinated security and integration decisions with Citi and IBM leadership and co-led developers, testers and business analysts across New York and California. We kept a tested build ready to release each week.

We built Citi Mobile Lite in 120 days. The team handled post-launch hypercare and ongoing support. I worked with Citi from October 2014 to May 2015 and also contributed to a full rewrite of Citi’s banking app, which the team later shipped.

[Read the Citi case study](https://www.ashminhas.com/work/citibank/)

### Transport for London

_2013 – 2014 · London, UK_

#### Digital Architect (contract)

I led the integration of Congestion Charge services into TfL’s rebuilt website. I defined interfaces with the new outsourcing provider, worked with designers on the driver experience and coordinated business requirements across both teams.

- I contributed to wider architecture discussions about hosting the web applications on AWS and supporting continuous integration and delivery.

### IBM Global Business Services & IBM Interactive

_2011 – 2013 · UK_

#### Architect

I designed security improvements for O2’s PCI DSS 2.0 assessment, then moved into digital experience architecture. I worked on proposals for websites and content management systems, then led the architecture for adapting Jaguar Land Rover’s virtual showroom to dealerships across multiple markets.

##### Jaguar Land Rover · From prototype to dealership

The motor show prototype supported one car and a handful of options. I worked with Eutechnyx to define how its Unity engine would render any configuration a dealer could order in their market.

I flew between the UK and Lithuania to keep Jaguar Land Rover, IBM and the engineers building the server and iPad app in sync. We worked through the dealership requirements together so the team could check what they were building against what customers could actually order.

Each vehicle model occupied several gigabytes. I designed unattended distribution, software updates and central health monitoring so dealerships could add models without a technician on site.

[Read the Jaguar Land Rover case study](https://www.ashminhas.com/work/jaguar-land-rover/)

### Computer Sciences Corporation

_2006 – 2011 · UK_

#### Storage Engineer to Solution Architect & Staff Manager

I joined CSC as a graduate storage engineer and progressed into solution architecture and people management. I managed six architects and grew a global community of more than 2,000 architects who shared designs and engineering practices.

- I managed storage networks and backups for NHS systems in CSC data centers.
- At BAE Systems I worked directly with clients to translate requirements into conceptual, logical and physical designs for data center moves, Exchange upgrades and application changes.

## Skills

**Leadership** — Engineering management · Technical presales · Hiring and coaching · AI strategy · Executive advisory

**Applied AI** — Generative AI · Model quantization · watsonx.ai · LangChain · RAG · MCP · Claude API

**Architecture** — Solution architecture · Cloud computing · Azure · Microservices · Azure DevOps · Terraform · CI/CD

**Development** — Python · TypeScript · Node.js · React · SwiftUI · Supabase

## Patents

- [US 11,856,478 B2](https://patents.google.com/patent/US11856478B2/en) — Double-sided two-way ranging protocol based on composite, ultrasonic tones. Co-inventor, 2023. Worked with IBM Research during the COVID-19 response to define the distance thresholds and protocols used to estimate separation between people.
- [US 12,537,909 B2](https://patents.google.com/patent/US12537909B2/en) — Virtual field of view adjustment in live volumetric video. Co-inventor, 2026. Contributed ideas for how to position advertising in volumetric sports broadcasts as viewers change their viewing angle.

## Education and credentials

- University of Manchester — BSc (Hons), Computation, 2006
- Stanford University and DeepLearning.AI — Machine Learning Specialization, 2023
- DeepLearning.AI — Generative AI with Large Language Models, 2023

### Applied AI coursework

[Generative AI for Software Development Professional Certificate](https://www.deeplearning.ai/certificates/c671dff3-b370-4010-9793-db7ccb3ac50e) — DeepLearning.AI, 2026

Selected coursework on [DeepLearning.AI](https://www.deeplearning.ai/u/01JBSVN4CGVY9G3MSYR1Y5ARD2?usp=sharing)

- **LLM architecture and optimization** — Transformer architecture, inference with vLLM and model quantization
- **Agentic AI** — LangGraph, multi-agent systems with crewAI and voice agents
- **AI application development** — MCP, LangChain and retrieval-augmented generation with LlamaIndex
- **AI-assisted engineering** — Using Claude Code as an agentic coding assistant

### AI and engineering

- [Trustworthy AI and AI Ethics](https://www.credly.com/badges/7f4849c6-ea0e-482b-ba0c-9e2d7a21dd39) — IBM, 2023
- [Enterprise Design Thinking – Team Essentials for AI](https://www.credly.com/badges/b52b76a6-10f0-4098-8353-2534e726a652) — IBM, 2023

### Leadership and business strategy

- [License to Lead – First-Line Manager](https://www.credly.com/badges/a039496e-a2b1-4c0d-9a5b-982261a36b59) — IBM, 2026
- [Product Leadership](https://www.credly.com/badges/b2200711-b98d-4c95-94e6-2531455a13f8) — Section AI, 2022
- [Management Accelerator, Asian Leadership Academy](https://www.credly.com/badges/c7bbb98b-5566-4ec7-9c15-ef68e14de41a) — McKinsey & Company, 2024
- [Business Strategy](https://www.credly.com/badges/ed41dc84-e018-40b3-ad86-281348ba2e5e) — McKinsey & Company, 2024

### Mentoring and professional development

- [IBM Mentor – Architect](https://www.credly.com/badges/25c771ae-b10f-4baa-8015-88dd90d8a9f3) — IBM, 2020
- [IBM Mentor – Developer](https://www.credly.com/badges/b9596be3-ba87-408a-8e74-f6f40d578790) — IBM, 2020

[View all credentials on Credly](https://www.credly.com/users/ash-minhas)

## Writing and speaking

[What is a harvest now, decrypt later (HNDL) attack?](https://www.ibm.com/think/topics/harvest-now-decrypt-later) — IBM Think · 10 December 2026

[IBM Think author](https://www.ibm.com/think/author/ash-minhas) and recurring guest on IBM’s [Mixture of Experts](https://www.ibm.com/think/podcasts/mixture-of-experts). [Thinkscientist](https://www.thinkscientist.com/) · [YouTube](https://www.youtube.com/@thinkscientist)
