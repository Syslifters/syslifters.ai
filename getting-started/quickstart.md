---
url: https://docs.syslifters.ai/getting-started/quickstart.md
description: Create and run your first syslifters.ai project.
---

# Quickstart

This guide takes you from an empty project list to a report. Before you start, read the pages under [Before you start](/#before-you-start); they cover your responsibilities and how to avoid unwanted impact on the target.

## 1. Sign in

Open syslifters.ai in your browser and sign in with your company account. You land on the **Projects** list.

## 2. Create a project

Click **New project** and fill in the form.

### Basics

| Field | What to enter |
| --- | --- |
| **Project name** | A name you recognise, for example "Customer portal staging". |
| **Data residency** | Which models may process the project's data. See [Data residency](/legal/data-handling#data-residency). |
| **Permission mode** | From which risk on the agents ask you before they act. **Ask on medium and high risk** is a good default. See [Approval levels](/getting-started/safety-controls#approval-levels). |
| **Priority** | How urgently the project's agents are scheduled when many projects run at once. Leave the default if unsure. |
| **Model** | The AI model the agents use. Models that your data residency setting does not allow are greyed out. |
| **Reasoning effort** | Higher is more thorough, but slower and more expensive. Leave the default if unsure. |
| **Target types** | **Web app**, **API**, **Mobile (Android)** and/or **Network (IP ranges)**. Choose **Network** for an [external perimeter pentest](/getting-started/perimeter-pentests). |

### Scope and entry points

| Field | What to enter |
| --- | --- |
| **In-scope hosts / URLs / IP ranges** | Every host, IP address or IP range the agents may test, one per line. |
| **Out-of-scope hosts / URLs** | Exceptions the agents can never reach: a whole host, one port or one path. Click **Add exclusion** for each. |
| **Allowed targets** | Optional. Helper hosts the application needs but that must not be tested, such as a login provider or a CDN. |
| **Agent egress** | **Proxy only** (recommended) records every request as evidence and enforces path exclusions. **Allow raw TCP** is for tools such as port scanners. |
| **Seed URLs** | The entry points where recon starts: login page, application, API base URL. |
| **Throttling** | How hard the agents may hit the target together. See [Throttling](/getting-started/safety-controls#throttling). |

If a login provider is out of scope, login requests to it never succeed and the agents cannot log in. Put it under **Allowed targets** instead, so agents can log in through it without testing it. Out-of-scope payment providers work the same way.

See [Scope](/legal/scope) for the exact syntax and how wildcards, ports and paths behave.

### Accounts and context

| Field | What to enter |
| --- | --- |
| **Test accounts** | Click **Add account** and fill in **Username**, **Password** (or API token) and optionally **Role** and **Comment**. `Role` is any label you choose (for example `user` or `admin`), not a fixed keyword. Accounts for every role, including administrators, and at least two per role. See [Test accounts](/getting-started/test-accounts#test-accounts). |
| **Single-session accounts** | Turn it on if the application allows only one session per account. See [Single-session accounts](/getting-started/test-accounts#single-session-accounts). |
| **Notes to agents** | Anything the agents should know: constraints, special flows, known quirks. Keep it short; every agent reads it. You can change it later on the **Overview** tab. |
| **Source ZIP / mobile app** | Optional. A ZIP of the application's source code helps the agents find vulnerabilities faster. For mobile projects, upload the `.apk`. |
| **Reference docs** | Optional. API specifications (for example OpenAPI files), user manuals or other documents. Agents can read them but never change them. |
| **Create a SysReptor project automatically** | Turn it on to have the report project created for you. Recommended. |

Remember that uploaded source code and documents are processed by the selected model. See [Data handling](/legal/data-handling).

Click **Create project**. The project opens in its workspace.

## 3. Start the run

Check the **Overview** tab: scope, seed URLs and accounts should be what you expect. Then click **Start run**.

The run goes through recon, hunting, verification and reporting. You can follow it in the workspace:

* **Overview**: the current phase and the project's settings.
* **Knowledge**: the documentation of the application the agents build during recon.
* **Coverage**: which test categories have been run.
* **Findings**: suspected and confirmed vulnerabilities.
* **Operator**: a chat with an assistant that knows the project. Ask it about findings, or ask it to look into something.
* **Agents**: every agent, its status and what it is doing.
* **Cost**: the model cost of the run.

## 4. Answer approval requests

Depending on the approval level, agents ask for your approval before risky actions or before touching a host that is not in scope. Answer with **Allow once**, **Allow & add host**, **Allow as allowed target** or **Deny**. An agent whose request stays unanswered for a few minutes is parked until you answer; after several hours the request counts as denied. See [Approvals](/getting-started/safety-controls#approvals).

## 5. Review findings

Suspected vulnerabilities appear in the **Findings** tab as soon as an agent reports them. Each one is then reproduced by an independent agent from a clean session. Only reproduced vulnerabilities become confirmed findings, with the evidence (requests, responses, screenshots) attached.

## 6. End the run

The run either finishes on its own or you end it when your time box is over:

* **Pause** stops all agents; **Resume** continues later.
* **Stop hunting** ends testing for good. Existing findings are still verified and reported. See [Stop hunting](/getting-started/safety-controls#stop-hunting).

## 7. Report

If the project has a SysReptor project, confirmed findings are written into it automatically, including screenshots. If you linked SysReptor after findings were already confirmed, use **Report to SysReptor** in the **Findings** tab to push them. Review and finalise the report in SysReptor.

::: tip Sample report
See what a finished report looks like: the [syslifters.ai pentest report of SysReptor](https://docs.sysreptor.com/insights/security-assessments) (PDF, 310 pages).
:::
