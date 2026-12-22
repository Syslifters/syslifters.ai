---
url: https://docs.syslifters.ai/legal/scope.md
description: >-
  How in-scope hosts, out-of-scope hosts, allowed targets and seed URLs define
  what syslifters.ai agents may touch.
---

# Scope

The scope defines which systems the agents are allowed to send traffic to. It is enforced technically: every request from an agent passes through a proxy and a firewall that only let in-scope traffic through. An agent cannot reach an out-of-scope host, even if it tries.

You set the scope in these fields when you create a project:

| Field | Purpose |
| --- | --- |
| **In-scope hosts / URLs / IP ranges** | Everything the agents are allowed to test. One entry per line. |
| **Out-of-scope hosts / URLs** | Exceptions. They always win over in-scope entries. One entry per row; click **Add exclusion** for another. |
| **Allowed targets** | Helper hosts the application needs, which the agents may reach but never test. One entry per line. |
| **Seed URLs** | Entry points where recon starts. They are in scope automatically. One entry per line. |

## In-scope entries

| You write | What is in scope |
| --- | --- |
| `app.example.com` | The whole host, on every port. |
| `app.example.com:8443` | Only that one service: the host on port 8443. |
| `https://app.example.com` | The host on port 443 (the default port of the scheme). |
| `http://app.example.com:8080/` | The host on port 8080. |
| `*.example.com` | Every subdomain of `example.com`, on every port. It does **not** include `example.com` itself; add that as a separate line. |
| `203.0.113.10` | That IP address, on every port. |
| `203.0.113.0/24` | Every address in that range. For network projects, the live hosts are found and port-scanned. See [External perimeter pentests](/getting-started/perimeter-pentests). |
| `203.0.113.10:443` | Only that one service. |

::: warning A path in an in-scope entry does not limit the scope
`https://app.example.com/shop` puts **all** of `app.example.com` on port 443 into scope, including `/admin`. To keep agents away from part of a host, add an out-of-scope entry with that path (see below).
:::

## Out-of-scope entries

Out-of-scope entries always beat in-scope entries ("deny wins"). Use them to cut exceptions out of a wider scope.

| You write | What is excluded |
| --- | --- |
| `payments.example.com` | The whole host, on every port, even if `*.example.com` is in scope. |
| `app.example.com:9000` | Only port 9000 of that host. |
| `https://sso.example.com` | The **whole** host. A URL without an explicit port excludes all ports, not only 443. |
| `app.example.com/admin` | Every path that starts with `/admin` on that host. Choose **Exact** to exclude only that one path, or **Regex** for a pattern such as `users/\d{1,3}/`. |

Path exclusions only work for web traffic that passes through the proxy. Under **Agent egress**, choose **Proxy only** if you use them: with **Allow raw TCP**, an agent could still reach an excluded path over a direct connection, and the form warns you about this.

Typical exclusions are third-party services that the application uses but that you have no permission to test: payment providers, analytics, chat widgets and email services. The agents may still see those services referenced in the application, but they cannot send traffic to them. If the application cannot work without such a service, for example a single sign-on provider for the login, use an [allowed target](#allowed-targets) instead.

## Allowed targets

Allowed targets are hosts the application needs but that are not part of the test, such as a login provider, a CDN or a script host. The agents may reach them, for example to load files or to log in through the login provider, but they never scan, crawl or test them, and they never report findings on them. Anything beyond normal use, such as fuzzing, injection or repeated logins, is scored as critical risk and waits for your approval at every [approval level](/getting-started/safety-controls#approval-levels) except **Never ask**. You can also make a host an allowed target from an approval request with **Allow as allowed target**.

You need [permission](/legal/authorization) for this light use of an allowed target too, if the service requires it.

## Seed URLs

Seed URLs are where recon starts. Surface mapping, crawling and attack planning all begin from them, and their hosts are automatically in scope.

* For web app and API projects at least one seed URL is required. Without seed URLs, recon does not run and the hunting agents work without a map of the application.
* List the entry points completely: the login page, the main application, the API base URL, an admin area, documentation such as an OpenAPI file. A part of the application that recon never reaches is never tested.
* For mobile-only projects the uploaded app (`.apk`) is the entry point, and seed URLs are optional.

## Changing scope during a run

There are two ways the scope changes after a project was created. In both cases you are responsible for having [permission](/legal/authorization) for the new host.

### Edit scope

On the **Overview** tab, **Edit scope** lets you change the in-scope list, the out-of-scope list and the allowed targets at any time. **Test a URL** shows whether a URL would be allowed or blocked before you save.

* The change applies immediately to agents that are already running, both additions and removals. A removed host loses access within seconds.
* Agents are told about the change the next time they continue: a new host is reported as reachable, a removed host as off limits.
* If hosts are added while the project is hunting, the already tested categories are reopened so the new host gets tested too. A paused or finished project needs **Resume** for that.

### Approving an agent's request

When an agent needs a host that is not in scope (for example an API on another subdomain it discovered), it asks you through an approval request. **Allow & add host** adds the host to the scope permanently for the whole project. **Allow as allowed target** makes it reachable without making it a target. **Allow once** only allows that single action. **Deny** blocks it. See [Safety controls](/getting-started/safety-controls#approvals).

## Checklist

* \[ ] Every in-scope entry is covered by my authorization, including all ports and paths of each host.
* \[ ] Third-party services (payment, SSO, CDN, analytics) are out of scope, or allowed targets if the application needs them.
* \[ ] If I exclude paths, agent egress is set to **Proxy only**.
* \[ ] Seed URLs cover every entry point of the application.
* \[ ] Wildcards (`*.example.com`) only cover subdomains I am allowed to test.
