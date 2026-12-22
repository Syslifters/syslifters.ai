---
url: https://docs.syslifters.ai/getting-started/safety-controls.md
description: Approval levels, approvals, throttling, Pause and Stop hunting.
---

# Safety controls

The [scope](/legal/scope) is the hard boundary: agents can never reach an out-of-scope host. Within the scope, these controls decide how much the agents may do without asking you, and how you stop them.

## Approval levels

Every project has an **approval level** (the **Permission mode** field in the create form). A safety classifier scores every command, file change and request an agent wants to make against the target as harmless, low, medium, high or critical risk. The approval level decides from which risk on the action waits for your decision.

| Level | The agent asks you | Use it when |
| --- | --- | --- |
| **Ask for everything** | For every action. | You want to review each step yourself. Expect a very large number of approval requests. |
| **Ask unless harmless** | For every action that is not harmless. | Very sensitive targets. |
| **Ask on medium and high risk** (default) | For medium, high and critical risk. | The usual choice: routine testing runs on its own, risky actions wait for you. |
| **Ask on high risk only** | For high and critical risk. | Staging systems where ordinary testing is fine. |
| **Ask on critical risk only** | For critical risk only, such as irreversible actions or actions the project's rules forbid. | Staging systems that can be reset. |
| **Never ask** | Never. | You trust the scope and want an uninterrupted run, typically on a staging system that can be reset. |

At every level, including **Never ask**, a request to a host outside the scope is never sent silently; it becomes an approval request. If the classifier cannot score an action (for example because it is unreachable), the action waits for you as well.

The **Safety classifier** card on the **Overview** tab shows the rules the classifier uses. Add rules for your project at the end, for example a host on which only logging in is allowed, and try them out with **Test**.

::: warning Never ask is your decision
With **Never ask**, nobody reviews the agents' actions before they run. Every in-scope action is executed, including actions that change or delete data, lock accounts or put load on the system. Choosing this level means you accept the impact of all those actions on the target, just as if you had approved each one yourself. The same applies, for the actions they let through, to **Ask on high risk only** and **Ask on critical risk only**.

Only choose it if the system owner has agreed to this kind of testing and the target can tolerate it, typically a staging system that can be reset. The scope boundary still applies: out-of-scope hosts remain unreachable.
:::

### Changing the level during a run

You can change the level at any time on the **Overview** tab (**Apply level**). The new level applies within seconds, also to agents that are already running.

Each agent can also get its own level: open the agent's settings on the **Agents** tab and choose an **Approval** level. Agents without their own level use the project's level.

## Approvals

When an agent needs your decision, the workspace shows an approval request with the agent, the full action, its risk and the reason.

* **Allow once** lets this single action run.
* **Allow & add host** (for a host that is out of scope) lets the action run and adds the host to the project's scope permanently. Only use it if your [authorization](/legal/authorization) covers that host.
* **Allow as allowed target** (for a host that is out of scope) makes the host reachable as a helper host, for example a login provider or CDN, without making it a target. See [Allowed targets](/legal/scope#allowed-targets).
* **Deny** blocks the action. The agent continues with something else. Under **Feedback to agent on deny** you can tell the agent why, or what to do instead.

### Unanswered requests

An agent waits for your answer for a few minutes (5 by default). After that it is **parked**: it stops and frees its slot for other agents, and the request stays open. When you answer, the agent resumes with your decision. A request that is still unanswered after several hours (6 by default) counts as denied; only that single action is denied, and the run continues. Both times can be changed on the **Safety classifier** card.

::: warning You are responsible for what you allow
An approval is a decision you make on behalf of the test. When you allow an action, you take responsibility for its effect on the target, including data changes, locked accounts, triggered emails and load. When you add a host, you confirm that your [authorization](/legal/authorization) covers it.

Read the action and its reason before you decide. If you cannot judge the impact, choose **Deny**: the agent continues with other tests, and you lose at most that single action.
:::

The **Approvals** button in the workspace header shows all past decisions, including who decided and when. Its **Safety log** tab lists every action the classifier scored, also those that ran without asking.

## Throttling

**Throttling** on the **Overview** tab limits how hard all agents of the project together may hit the target. The limit is enforced by the platform, not left to the agents.

| Level | HTTP requests per minute | New connections per second, per host |
| --- | --- | --- |
| **Unthrottled** | unlimited | 2000 |
| **Throttled** (default) | 360 | 500 |
| **Lightly throttled** | 180 | 240 |
| **Heavily throttled** | 120 | 120 |

**Advanced** lets you set your own values. **Max concurrent agents** limits how many agents of the project run at the same time. Changes apply at once, also to running agents.

## Stopping a single agent

On the **Agents** tab, **Hold** stops one agent and keeps its work. Its open approval requests are denied. It only continues when you click **Resume agent**.

## Pause and Resume

**Pause** stops all agents of the project. **Resume** continues the run where it stopped; agents pick up their work where they left off. Use Pause whenever you need the agents to stop for a while, for example when the system owner reports a problem.

## Stop hunting

**Stop hunting** ends the testing for good. Use it when the [time box](/getting-started/pentest-not-a-scan) is over.

* Hunting agents that are running or waiting are aborted.
* Every test that has not run yet is marked as skipped.
* Findings that already exist are still verified, reported and illustrated.
* The project then finishes as **completed with gaps**.

::: warning Stop hunting cannot be undone
Hunting cannot be resumed after Stop hunting. If you only want to stop for now and continue later, use **Pause** instead.
:::

## If something goes wrong on the target

If the target shows problems during a run (errors, high load, unexpected data changes):

1. Press **Pause**. All agents stop.
2. Check the **Agents** tab to see which agents were running and what they did.
3. Clarify the problem with the system owner. If needed, narrow the scope with **Edit scope**, choose a stricter throttling level or a stricter approval level.
4. Press **Resume** to continue, or **Stop hunting** to end the test with the findings found so far.

## Checklist

* \[ ] I chose an approval level and a throttling level that fit the target (staging or production).
* \[ ] If I use **Never ask**, I accept the impact of every in-scope action the agents take.
* \[ ] I only allow actions whose impact I can judge and accept.
* \[ ] I will be available to answer approval requests during the run, or I chose **Never ask**.
* \[ ] I know the difference between **Pause** (resumable) and **Stop hunting** (final).
