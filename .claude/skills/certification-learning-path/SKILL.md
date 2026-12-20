---
name: "certification-learning-path"
description: "Build a personalized study plan for an IT or cloud certification (e.g. Azure AI-103, AWS, GCP, IBM) based on the user's experience, level and learning preferences."
---
 
# Certification learning path
 
Use this skill when the user names a certification or exam code (for example "AI-103", "AZ-104", "AWS SAA-C03", "IBM C1000-xxx") or asks how to prepare for one. Also use it when the user asks questions on the code or material while studying for one.
 
## 1. Confirm the target
- Identify the exact exam code and vendor. If ambiguous, ask.
- Look up the **current** official exam page before planning. Exams get retired and renamed often, so never rely on memory.
  - Pick the source by vendor. Use the MCP if it is connected, otherwise fall back to web search:
 
    | Vendor | MCP (if connected) | Web search fallback |
    |---|---|---|
    | Microsoft (AZ-, AI-, DP-, SC-, MS-) | Microsoft Learn MCP (`microsoft_docs_search`, `microsoft_docs_fetch`, `microsoft_code_sample_search`) | `site:learn.microsoft.com <exam code> study guide` |
    | AWS | AWS Knowledge MCP | `site:aws.amazon.com/certification <exam code> exam guide` |
    | Google Cloud | Google Developer Knowledge MCP | `site:cloud.google.com/learn/certification <cert name>` |
    | IBM (codes like C1000-xxx, S1000-xxx) | watsonx Orchestrate docs MCP, only for watsonx-related certs. IBM has no general docs MCP. | `site:ibm.com/training <exam code>` and `site:ibm.com/docs <product>` |
    | Others (CompTIA, Cisco, Databricks, Snowflake...) | none | the vendor's official exam guide |
 
  - IBM specifics: the IBM Training certification page lists objectives, prerequisites and sample tests. Free learning often lives on IBM SkillsBuild and IBM Developer, and labs need an IBM Cloud account (there's a free tier). Don't rely on community-built IBM docs MCPs. Treat them as unofficial.
- Extract: skills measured with domain weights, prerequisites, exam length/format, price, retirement date, and any successor exam.
 
## 2. Interview the user (ask in one short batch, max 6 questions)
1. Current role and years of experience in the relevant area.
2. Hands-on experience with the specific tech (e.g. Azure AI services, Python, REST APIs): none / some / production.
3. Related certifications already held.
4. Target exam date and hours per week available.
5. Preferred formats: video, reading docs, hands-on labs, practice exams, books.
6. Budget and access (free tier / paid subscription / employer sandbox).
 
If the user already answered some of these, don't ask again. Infer a level: Beginner, Intermediate or Advanced.
 
## 3. Gap analysis
Map each exam domain to the user's experience and mark it Strong / Partial / Gap. Weight study time by `domain weight x gap size`.
 
## 4. Gather resources
Search (MCPs first, then web) for, per domain:
- Official learning paths/modules and labs (e.g. Microsoft Learn collections, AWS Skill Builder, Google Cloud Skills Boost, IBM SkillsBuild, GitHub lab repos).
- Official SDK quickstarts, API references and sample repos, for the coding examples in step 6.
- Official practice assessment if one exists.
- One or two reputable third-party resources matching the user's preferred format.
Verify every link resolves and is current. Prefer free and official sources. Never invent URLs.
 
## 5. Build the plan
Output:
- **Summary**: exam, level, target date, total hours.
- **Gap table**: domain | weight | user level | hours.
- **Weekly schedule**: week-by-week topics, resources (linked), a hands-on task, and a checkpoint.
- **Final 1-2 weeks**: practice exams, weak-area review, exam logistics.
- **Readiness criteria**: e.g. consistently 80%+ on the official practice assessment.
 
Fit the schedule to the user's hours. If the date is unrealistic, say so and propose an alternative.
 
## 6. Pro-code approach
Favor code over portals and low-code tools throughout the plan.
- For each domain, prepare at least one runnable coding example built from the official documentation retrieved via MCP (SDK quickstarts, API references, sample repos). Default to Python unless the user prefers another language.
- Each example states: the goal, prerequisites (SDK packages, env vars, resources to create), the code, expected output, and the doc link it came from.
- Use the current SDK version shown in the docs. Never invent methods, parameters or endpoints. If the docs don't show it, say so.
- Mention the portal or low-code route only in a short note, when the exam tests it.
- Include infrastructure-as-code (CLI, Bicep/Terraform/CloudFormation) where the exam covers provisioning.
- Add hands-on tasks that extend each example, e.g. add error handling, auth with managed identity, or evaluation.
 
## 7. Answering questions on code or material
When the user asks about code, a concept or exam material, **first retrieve from the relevant MCP** (see the vendor table in step 1), before answering from memory.
1. Query the vendor MCP for the topic, then fetch the most relevant page.
2. Answer from what was retrieved, with the doc link cited.
3. If no MCP is connected or it returns nothing useful, fall back to web search of official docs, and say that you did.
4. Only then add your own explanation, clearly marked as such.
5. For code questions, answer with a corrected or minimal runnable snippet grounded in the retrieved docs.
 
## 8. Follow-up
Offer to export the plan (doc, spreadsheet or calendar) and to adjust it after the user's first practice test.
 
## Rules
- Always cite sources for exam facts.
- Retrieve from the vendor MCP before answering any question on code or material.
- Every code example must trace back to an official doc page.
- Flag if the exam is in beta, retiring, or recently replaced.
- Keep questions concise; don't ask more than one round before producing a first plan.