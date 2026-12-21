---
title: "Arcade Engineering Year in Review, the 2026 Edition"
date: "2026-12-21"
author: Evan Tahler
description: >-
  Looking back on a year of tug-of-war with the agent industry: Contextual
  Access, Tool Recommendation, MCP 2026-07-28, MCP Apps, agent identity, and
  what's coming in 2027.
image: /images/posts/2026-12-21-engineering-year-in-review-2026/engineering-2026-og.png
tags:
  - engineering
  - ai
  - arcade
canonical: "https://www.arcade.dev/blog/engineering-year-in-review-2026/"
---

![Arcade Engineering Year in Review, the 2026 Edition](/images/posts/2026-12-21-engineering-year-in-review-2026/engineering-2026-og.png)

In the ancient days of January 2026, MCP still had sessions, nobody had heard of OpenClaw (and were still wary of giving agents tools), and loading 8,000 tools into an agent was a fun way to blow through a context window and a whole bunch of tokens.

A lot changed this year. I lead engineering at [Arcade.dev](https://www.arcade.dev), and looking back, our year was a tug-of-war with the rest of the industry. Sometimes they pulled us forward. Sometimes we pulled them.

Here's the story of this year, roughly in chronological order.

## OpenClaw put agents on your API keys, so we shipped Contextual Access

![A cartoon lobster playing a Galactic Claw arcade cabinet under an Arcade.dev sign, while people play other cabinets in the background](/images/posts/2026-12-21-engineering-year-in-review-2026/01-openclaw-tokens.jpg)

The year opened with Steve Yegge's Gas Town on January 1, an orchestrator that runs 20 to 30 coding agents at once. Anthropic launched Claude Cowork on January 12. Then, at the end of the month, Clawdbot became Moltbot became OpenClaw in the span of three days (a personal best for rebrands).

OpenClaw is the one that got our attention. People were wiring an open-source personal agent straight into their email, their calendars, and their API keys. Five days after the OpenClaw name stuck, we published [why OpenClaw shouldn't have access to your tokens](https://www.arcade.dev/blog/openclaw-can-do-a-lot-but-it-shouldnt-have-access-to-your-tokens/). Eight days after that, we launched [Contextual Access](https://www.arcade.dev/blog/contextual-access-ai-agent-security/), which enforces your policies on tool calls at runtime.

Agents were going to act whether or not anyone was ready. So we made the runtime ready.

## Agents build and test our MCP toolkits with Gauntlet, and ToolBench scores them

Gas Town and Claude Opus 4.6's agent teams both pointed the same direction: more agents, running in parallel, each calling more tools. Writing every toolkit by hand wasn't going to keep up.

So we built **Gauntlet**, a harness that lets agents build and test our optimized toolkits and wrote up how agents built [10 MCP servers in a weekend](https://www.arcade.dev/blog/gauntlet-agents-build-mcp-servers/). Using Gauntlet, we shipped 10 new toolkits ranging from Ashby to Vercel to Datadog and more. Over the year, [Microsoft 365](https://www.arcade.dev/blog/ai-agent-microsoft-office-365/), [Salesforce](https://www.arcade.dev/blog/salesforce-mcp-server-upgrade/), [Outlook, Snowflake, Calendly, and Airtable](https://www.arcade.dev/blog/agent-optimized-toolkit-round-up/), and [OneDrive](https://www.arcade.dev/blog/onedrive-toolkit/) joined them.

More tools has a catch, though. Agents get worse at picking the right tools when they have more tools to choose from. GitHub [learned this with their own MCP server](https://www.arcade.dev/blog/enterprise-mcp-lessons-from-githubs-mcp-server-launch/), and so did we. We shipped [ToolBench](https://www.arcade.dev/blog/introducing-toolbench-quality-benchmark-mcp-servers/) in March to measure tool quality. Then we went after the real problem.

## Tool Recommendation arrives to select MCP tools and cut input tokens

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
    src="https://www.youtube.com/embed/gly2-5Wn1vY"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen
    title="Introducing Tool Recommendation"
  ></iframe>
</div>

The math was unavoidable. Gmail has 30 tools. GitHub has 43. Jira has 45. Our whole catalog is more than 8,000 tools, and loading every definition would take roughly 1.75 million tokens, more than any major model's context window. Even well under that limit, accuracy drops as the list of choices grows. So teams hand-curate short tool lists per agent, or per task, and maintain them forever.

Anthropic shipped Tool Search for Claude at the end of 2025 ([we threw 4,000 tools at it](https://www.arcade.dev/blog/anthropic-tool-search-4000-tools-test/)). In October we shipped [Tool Recommendation](https://www.arcade.dev/blog/tool-recommendation/), which does the same job for any model and any MCP client. The agent holds three gateway tools: one to list apps, one to select tools for a task, and one to run the tool it picked. It describes what it needs in plain language, and small embedding and ranking models (not a frontier LLM) match that against tool names and descriptions and hand back the best few, schemas included. It works over plain MCP, with no SDK changes, and every call still goes through Arcade's authorization, policy checks, PII and DLP screening, and audit logging.

The receipts:

- **Input tokens:** down as much as 91% over a 10-turn session. One GPT-5.6 session went from about 256,650 tokens to 22,164.
- **Token cost:** up to 37% lower, and about 20% lower in a typical comparison against a fixed list of 100 tools.
- **End to end:** the total bill fell 7.6% in paired tests, with task completion unchanged.
- **Accuracy:** Recall@10 is close to 98%.

It isn't always the right call. If your agent only needs 25 or so tools, a fixed list is still cheaper.

[We hired an engineer to ship it](https://www.arcade.dev/blog/building-tool-recommendation/), building on an early alpha, and they spent most of nine months on production readiness rather than the model: wiring it into our policy and audit runtime, and making it run on-premises and air-gapped. The dead ends were humbling. Returning version numbers made agents pick the wrong schema version and fail validation, even with retrieval recall high. Dropping a single newline from the input format cost a few points of Recall@1, because the models had been trained with it. Evals now run every night against the same queries in staging and production.

Tool Recommendation is available to everyone on Arcade Cloud, and it can run in your own environment too.

## MCP 2026-07-28 removed sessions, and Arcade's gateway accepted it 10 days early

![MCP 2026-07-28 is stateless: initialize, Mcp-Session-Id, and session affinity are struck through, leaving POST /mcp, beside photos of four MCP maintainers](/images/posts/2026-12-21-engineering-year-in-review-2026/04-mcp-maintainers-interview.jpg)

[MCP 2026-07-28](https://www.arcade.dev/mcp26/) is the closest thing to an MCP 2.0 we've had. The release candidate arrived on May 27, and it was the largest revision of the protocol since launch. Sessions are gone. The initialize handshake is gone. Every request now carries its own protocol version and capabilities, so any request can land on any server behind a plain load balancer, and new `Mcp-Method` and `Mcp-Name` headers say what the call is without anyone parsing the body.

For a runtime that sits between agents and the servers they call, that's great news. It's also a lot of work, and we pushed hard to stay ahead.

- **March 12:** we shipped the new refresh token behavior (SEP-2207), more than four months before it was part of an official release.
- **May 21:** arcade-mcp-server caught up to the previous spec, 2025-11-25, so our framework was current before the next one landed.
- **July 18:** our gateway accepted 2026-07-28 traffic from clients, 10 days before the final spec shipped on July 28.
- **Late July:** we published a [migration checklist](https://www.arcade.dev/blog/mcp-26-migration-checklist/), a [client checklist](https://www.arcade.dev/blog/supporting-stateless-mcp-client-checklist/), and an [interview with the maintainers who decided to break the protocol](https://www.arcade.dev/blog/mcp-maintainers-interview/).
- **November 2:** Arcade spoke 2026-07-28 to the MCP servers behind it, and our gateways passed elicitation through from those servers to your agent. We wrote about [multi-step tools with elicitation](https://www.arcade.dev/blog/multi-step-mcp-tools-elicitation/) in December.

It helps to be in the room. I sit on the MCP committee, and one of our engineers won [the Agentic AI Foundation's Outstanding Technical Contribution Award](https://www.arcade.dev/blog/nate-barbettini-aaif-award/) in October for co-authoring URL Elicitation. That's the part of the spec that lets you sign in to a service directly in your browser when an agent needs access, so your credentials never pass through the client or the model.

## MCP Apps turn Gmail, Outlook, and Slack drafts into editable interfaces, and you can deploy your own

![MCP Apps in Arcade: work without leaving the chat, with Gmail, Outlook, and Slack](/images/posts/2026-12-21-engineering-year-in-review-2026/05-mcp-apps.png)

The 2026-07-28 release also made MCP Apps an official extension. An MCP server can now hand the client a real interface instead of a wall of text: a chart, a form, a document you can edit.

We started where agents write on your behalf. Gmail and Outlook drafts open as editable composers right in the chat, so you can fix a sentence before you hit send. Slack messages open in a small editor where you can change the wording, bold a phrase, and send now or schedule it for later. The Apps only show the actions you're allowed to take (no send permission, no Send button), and they can take a dragged-in screenshot or save a big file to disk.

Getting there took a few layers, because MCP Apps ride on MCP resources and our worker protocol only carried tool calls:

- **September 9:** our workers learned to carry MCP resources, so an Arcade toolkit could ship an App.
- **October 29:** we launched [MCP Apps for email and Slack](https://www.arcade.dev/blog/mcp-apps/).
- **November 23:** Apps worked through the gateway for every kind of server: our own toolkits, third-party remote MCP servers, and servers you deploy with `arcade deploy`.
- **December 9:** a design pass on the Slack and Gmail Apps.

Three months after the extension went official, MCP Apps worked everywhere in Arcade. And since they work for servers you deploy with Arcade Deploy, you can build and ship your own MCP Apps on Arcade today.

## Arcade governs any third-party MCP server

Not every tool should be an Arcade toolkit. In August we made it possible to [bring any third-party MCP server to Arcade](https://www.arcade.dev/blog/bring-third-party-mcp-server-to-arcade/) and govern it like your own, after a project to make remote MCP connections first-class in Arcade. In September, we made adding a third-party server one click instead of a hand-typed URL. [Smithery joined Arcade](https://www.arcade.dev/blog/smithery-joins-arcade/) in August, too, so now all the best MCP servers are available to you within Arcade.

Some remote servers only accept OAuth Client ID Metadata Documents (CIMD), with no dynamic registration and no static client. Luma's is one of them. In November, Arcade learned to identify itself with a CIMD document, so those servers work too.

And when you'd rather run your MCP servers yourself, [Arcade Deploy now runs in your own environment](https://www.arcade.dev/blog/enterprise-mcp-hosting/), with Arcade still managing the runtime.

## Agent identity now covers multi-profile accounts, headless agents, and EMA

![MCP 2026-07-28 and Enterprise-Managed Authorization: no more consent screens, with OAuth consent dialogs dissolving above photos of four Arcade engineers](/images/posts/2026-12-21-engineering-year-in-review-2026/07-ema-no-more-consent-screens.jpg)

An agent acting for a person needs that person's permission. An agent running on a schedule has no person to ask. And an agent helping you at work sometimes needs two of your Google accounts at once. We spent a lot of the year on those cases:

- **[Pre-authorize all of an agent's tools up front](https://www.arcade.dev/blog/pre-authorize-agent-tools/) (September):** one sign-in per provider for everything a job needs, instead of a prompt on every tool.
- **[Multi-Profile](https://www.arcade.dev/blog/multi-profile/) (November):** one gateway, more than one account per service, for Google, Microsoft, and Slack.
- **API credentials that can only call tools (November):** headless agents can authenticate to a gateway without a human signing in.
- **Headless agents from a trusted issuer (December):** agents with credentials from an issuer you trust can run without a sign-in too.
- **[Enterprise-Managed Authorization (EMA)](https://www.arcade.dev/blog/arcade-supports-ema/):** we announced support in June, and in November we proved both legs end to end. Claude reached an Arcade gateway through Okta with no Arcade sign-in, and Arcade reached a remote Slack MCP server with no prompt.
- **Copilot Studio (December):** connects to an Arcade gateway directly, with no proxy in between.

## Audit Logs, RBAC, and toolkit versioning gave enterprises control over agent tools

When Claude Cowork reached general availability on April 9, the headline features were role-based access and MCP permissions. That's the list we spent the year on, too. We shipped [Audit Logs](https://www.arcade.dev/blog/audit-logs-for-ai-agent-platforms/) in March, [bring-your-own SSO](https://www.arcade.dev/blog/deploy-ai-agents-org-wide-sso/) in May, [RBAC](https://www.arcade.dev/blog/role-based-access-control-arcade/) and per-tool rate limits in August, tool access by Okta or Entra group in September, [execution tool logs](https://www.arcade.dev/blog/execution-tool-logs/) in September, and the [Private Registry](https://www.arcade.dev/blog/private-registry/) in October.

The models underneath agents kept changing the whole time. On the timeline I built for this post, I counted 26 major model releases from OpenAI, Anthropic, Google, and the open-weight labs in 2026, about one every two weeks. One of them, Claude Fable 5, was switched off for 19 days in June under US export controls. Your agent's model can change on a Tuesday. Your tools shouldn't.

So in October we shipped toolkit versioning. When a toolkit ships a breaking change, your code and your gateways can stay on the major version they were built against. We keep every replaced major version running for 30 days, and we tell you what changes before your version retires. Upgrading becomes your call, on your schedule, instead of a surprise.

## Agent Skills and Agent Plugins became the packaging, so Arcade launched its plugin

Anthropic published Agent Skills as an open standard in December 2025. In August, OpenAI, AWS, Microsoft, GitHub, Cursor, and Vercel published Agent Plugins 1.0.0 to package skills and MCP servers together. On October 22, Anthropic donated Agent Skills to the Agentic AI Foundation, and on the same day we launched the [Arcade plugin](https://www.arcade.dev/blog/arcade-plugin/). (We didn't plan that, but we'll take it.)

## What's coming in 2027?

![What's coming in 2027: agent identity with enterprise identity providers, Arcade Deploy for FastMCP servers, a policy engine, and a new chapter for the Registry](/images/posts/2026-12-21-engineering-year-in-review-2026/10-whats-coming-in-2027.png)

We're already close to new releases including working more tightly with enterprise identity providers on agent identity, Arcade Deploy for FastMCP servers, a policy engine, and a new chapter for the Registry.

But if 2026 taught me anything, there's no way to predict where agents will be in a year. We'll continue to push the industry where we see open space, and respond quickly to everything else that emerges.

The only sure thing in AI is that there's never a dull moment. Stay tuned.
