---
title: "Agent Infrastructure Primitives for 2027"
date: "2026-12-13"
author: Evan Tahler
description: >-
  The agents themselves vary wildly, but underneath them the same requirements
  keep appearing. An agent is a Harness, an LLM, Tools, and Context, and each of
  those quadrants needs infrastructure, networking, and identity. Here's the
  stack that's emerging.
image: /images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/image.png
socialImage: /images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/social.png
tags:
  - engineering
  - ai
  - devops
  - arcade
featured: true
---

![The agent stack](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/image.png)

I've been thinking a lot about what it actually takes to run agents in production, and I get a pretty good seat to gather data.  At [Arcade](https://www.arcade.dev) we build our own agents - they write almost all of our code now, handle support issues, and generally aid the operations of the business - and I get to see what our customers are building on top of our Tool Runtime & MCP gateway.  The agents themselves vary wildly, but when you look underneath them, the same requirements keep appearing, and there are now similar-shaped solutions to solve them.  A common stack is emerging, and this post is an attempt to define it, both for teams building their own agents and for teams who just want to enable a really great Claude or ChatGPT experience for the whole company.

## What even is an agent, anyway?

Before we talk about infrastructure, it helps to agree on what an agent actually is, because the word gets stretched to cover everything from a chatbot to a cron job.  The definition I use is pretty simple: an agent is four things working together in a loop - a Harness, an LLM, Tools, and Context.

<img src="/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/agent-anatomy.png" alt="An agent: the Harness, the LLM, Tools, and Context working together in a loop" style="max-width: 420px; width: 100%; margin: 0 auto;" />

The LLM is the part that thinks: it reads all the context and decides what to do next.  Context is everything the LLM gets to see: the system prompt, the conversation so far, whatever was retrieved along the way, and any memories saved from earlier runs.  The Harness is the loop that ties it all together (Claude Code and Codex are harnesses): it calls the model, runs whatever tools the model asked for, feeds the results back in, and decides when the job is done.  And the Tools are how the agent actually touches the world, whether that's reading a file, querying a database, sending an email, or opening a Pull Request.

Once you have those four boxes, nearly every agent buzzword of the last two years slots neatly into one of them.

![Agent buzzwords sorted into the four boxes: LLM, Context, Harness, and Tools](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/agent-buzzwords.png)

OpenAI, Anthropic, Grok, open-weight models, and custom models are all choices about the LLM, and guardrails mostly live there too, because they're about shaping the prompt and protecting what goes into and comes out of the model.  Prompts, RAG (retrieval-augmented generation: searching a knowledge base and pasting the best matches into the prompt), and memory are all Context: different ways of deciding what goes into the context window.  Handoffs, ambient agents, factories, LangChain, n8n, Temporal, and sandboxes are all flavors of the Harness and where it runs, while orchestrators sit above all four boxes (more on that below).  MCP, skills, CLIs, local tools, and A2A are all Tools[^1], and governance is about controlling them, usually deterministically (but not always).  The next time someone pitches you a new agent product, it's eye-opening to slice through all the buzzwords and focus the conversation on which box we are talking about.

Here's my personal prediction: as agents mature, the LLM and the Tools are what matter most, and both are commoditizing quickly.  What used to require a complex Harness can now be handled by the model.  What used to require a complex RAG database can now be handled by more basic tool calls driven by a smarter model.  The interesting work is moving to the _platforms_ that run and govern all of these agents, and those _platforms_ are what the rest of this post is about.

## I've seen this movie before

Earlier in my career at TaskRabbit and Disney, I got a front-row seat to watch the mobile app revolution take shape.  Mobile didn't replace the cloud... it became the cloud's best customer, and it forced the cloud to grow up.  Agents are stacked on top of everything we've already built, and the trend is repeating.  An agent is a loop that calls a model and then calls tools, and those tools are the APIs, databases, and SaaS products we've spent the last twenty years building.  A cloud agent running in a sandbox is a new type of workload, but it is backed by the infrastructure we’ve come to know and love.  What's different about the category this time is the speed.  It took Instagram about two and a half years to reach 100 million monthly users, and TikTok about nine months.  ChatGPT [did it in about two](https://www.theregister.com/2023/02/03/chatgpt_most_popular_apps/).  And while mobile multiplied the number of users, agents multiply users _and_ agents: every person ends up steering several agents, and every agent calls a pile of tools.  Agents × tools × users is a pretty scary load curve if you're the one holding the pager.

Here's the stack most of us have been running for the last fifteen years: networking, an application, and storage, all wrapped in a runtime.

<img src="/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/stack-cloud.png" alt="The cloud stack: networking, application, and storage wrapped in a runtime" style="max-width: 420px; width: 100%; margin: 0 auto;" />

Mobile didn't replace any of it.  It added a thick client and an app store in front.

<img src="/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/stack-mobile.png" alt="The mobile stack: a thick client and an app store in front of the cloud stack" style="max-width: 420px; width: 100%; margin: 0 auto;" />

I bring all of this up to ground this conversation in the reality of the infrastructure needs that are happening _today_.

## The new workload is headless and multiplayer

The most interesting agents folks will be building in 2027 won’t have a chat window of their own.  Work shows up as a Linear issue, a Slack message, or a support ticket, and the results go back to the places where people already review work: specs in Linear, PRs in GitHub, and support issues in Pylon.  The same goes for non-coding agents - Salesforce tasks, Ramp approvals, etc.  Those tools are already great interfaces for _humans_ and _businesses_, and they're already the systems of record, so the best agents borrow their "head" rather than building their own.  Every step the agent takes has to produce something a human can read, in our systems of record rather than keeping context and communication within the agent orchestrator.  Now we can steer agents just like any other piece of work in our process[^2].

These agents are also multiplayer.  A PM shapes the plan, an engineer steers the implementation, and a reviewer kicks it back with comments - all in the same thread (rather than relying on a PR). The run pauses at each of those gates, and picks back up when someone (or something) replies.  A laptop and a terminal can't host that kind of work.  You need somewhere for the agent to live, something that knows who every actor is in the process (both human and machine), and a record of everything it did.  This new multiplayer interaction model, let’s call it [“_agentic pairing,_”](https://en.wikipedia.org/wiki/Pair_programming) has both increased the speed and quality of our work, but that’s a whole other blog post for later…

## Every quadrant needs infrastructure, networking, and identity

Each of those four quadrants (LLM, Context, Harness, and Tools) needs the same three things.  It needs infrastructure to run on.  It needs a network chokepoint that every request passes through, so you have one place to route, enforce policy, and observe.  And it needs a notion of identity, so you always know which agent is doing what, and on whose behalf.  Fill in that grid and you get the stack:

![The agent stack: infrastructure, networking, and identity for each quadrant, with the orchestrator above](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/agent-stack.png)

Zoom in on any of those infrastructure boxes and you'll find a full cloud stack of its own: networking, an application, storage, and a runtime to hold it all.

<img src="/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/stack-expansion.png" alt="Each quadrant's infrastructure is a full cloud stack of its own" style="max-width: 500px; width: 100%; margin: 0 auto;" />

## The orchestrator sits above all four

There's one more box that doesn't belong to any single quadrant: the orchestrator.  It decides which agents run, when, and on what, and it looks a lot like my old job at Airbyte.  A data sync runs for hours, dies halfway through, and has to [resume from a checkpoint](/blog/post/2023-06-01-airbyte-checkpointing) without duplicating anything.  Agent runs need all of that, plus one new trick: they stop and wait for a human too.  The orchestrator has to hold that state somewhere durable, possibly for days, and then wake the run back up when someone finally leaves a comment or approves the tool call (that wake-up arrives over the event bus, which we'll get to in the Harness quadrant).  The orchestrator itself never sleeps.  It looks a lot like a traditional application: always-on services and a database, scaling up and down with the number of runs in flight, which is good news, because we already know how to run those.

Now let's walk through the four quadrants one at a time.

## The LLM quadrant

### Infrastructure: you'll use more than one model

The infrastructure here mostly belongs to someone else: frontier models from OpenAI and Anthropic, open-weight models that you didn’t build, but host yourself or rent from a provider, and maybe a custom model or two.  Whatever mix you pick today, plan for it to change every few months.  Why? Cost.  This is the most expensive part of the stack, and you’ll want to use the cheapest model that gets the job done.

### Networking: the LLM router keeps you vendor-neutral

Every model call should pass through one place, because the best model for the job keeps changing.  One month, a frontier model is the only thing that can do a tricky task.  A few months later, an open-weight model handles half of your routine tasks well enough, for a fraction of the price.  A router lets you follow that curve: send the hard planning work to the strongest model, send the routine work to whatever is cheapest and good enough, and shift traffic as the open-weight models keep getting better.  Without a router, every model swap is a code change in every agent.  It's also the natural place to keep chat history company-wide.  It also allows you to A/B test models, run evals on historical tasks, etc.

### Identity: every agent gets its own key

Agents shouldn't share one company-wide API key.  Each agent should have its own credential at the router, so you can see which agent burned through the budget, set quotas per team, and switch off one misbehaving agent without taking down the rest.  The router is also where you make sure every call honors your data commitments, like zero data retention.  Then, the router can talk to the LLM in the most cost-effective way. Maybe you are pooling user accounts, maybe API Keys… all options are on the table, and opaque to your agent if they are fronted by the model router.  The router holds the provider API keys and swaps them in as needed, so no agent ever sees one.

## The Context quadrant

### Infrastructure: research beats memory

Memory is a specific slice of Context: information an agent chooses to save for later, so that a future session (or a different agent) can pick it up.  It's the primitive I'm most suspicious of.  Memory is a cache, and like every cache, it goes stale.  An agent that trusts an old memory over the current plan will confidently do the wrong thing.  I'd much rather pay the tokens for agents to re-read the System of Record, the plan in Linear and the code in GitHub every time, and to do their research from first principles.  The Claude Code team learned this the hard way: early versions used RAG with a local vector database, and they [found that agentic search simply worked better](https://x.com/bcherny/status/2017824286489383315), with fewer problems around staleness, security, and reliability.

When you do keep memory, make sure unused memory decays.  A memory that nobody has read in a month is far more likely to be wrong than useful, and it should quietly fall out of the cache rather than waiting around for an agent to trip over it.  Prompts and goals live in Context too, but they belong to a project explicitly and change on purpose, so they don't need to decay.

### Networking: the RAG/memory service

The chokepoint in this quadrant is a RAG or memory service.  Every retrieved document and every saved memory should flow through one place, so you can scope what each agent is allowed to see, let unused memories decay, and audit exactly what got pulled into an agent's context.

[Great RAG systems look a lot like data warehouses](/blog/post/2025-01-15-the-components-of-an-ai-data-pipeline) - they are constantly refreshing information from the Systems of Record, preparing it for task-specific search (e.g. embedding the relevant parts), and self-tuning for cost and accuracy.  Again, it’s a form of cache… but a fancy one if you need it.

### Identity: memory is scoped

Memory needs scoping, just like tools do.  What an agent learned in one Slack channel shouldn't leak into another, and what one agent remembers shouldn't quietly become another agent's truth.  A RAG database needs to import the permission model of the upstream system, [not just the content](/blog/post/2025-01-14-permissions-for-ai-use-cases).

## The Harness quadrant

### Infrastructure: harnesses and sandboxes

Don't build your own harness.  Claude Code, Codex, pi, Hermes, and friends have ecosystems moving faster than any one team can keep up with, and you can encode your own process as a plugin on top of them.  Plan to run more than one, so you can test the next great harness when it shows up.

What you do need is somewhere for those harnesses to run, and that's the sandbox.  A run might last days, and its sandbox holds real state the whole time: a checked-out repo, a running dev server, a pile of half-finished work.  That leads to 2 important properties of a good sandbox.  The first is durable: it survives reboots and changes to the infrastructure underneath it, so a week-long run doesn't die just because someone recycled a K8s node.  The second is resumable: while the agent waits on a human, the sandbox goes to sleep with its disk intact, and then wakes up when an event arrives right where it left off.  Nobody should be paying for a warm VM while the reviewer is asleep.  When the run finally ends, everything that matters has been pushed to the system of record, and the sandbox can vanish.

Sandboxes also need hard walls on disk and on the network, with an egress allowlist at a minimum.  And they shouldn't hold long-lived secrets, so a compromised sandbox costs you one run rather than your whole GitHub org - which implies a good network proxy too.

### Networking: the event bus

A headless agent is only as good as its inbox, and the event bus is that inbox.  It routes external events to the right agent: a new Linear issue, a Slack mention, a failed deploy, or a PR comment should start a run or wake up a paused one.  Messages from humans matter even more.  When someone replies to the agent in a thread or leaves a review note, that message needs to find the run it belongs to, even if that run has been asleep since Tuesday.  The same path runs in reverse, too: updates flow back out as notifications to the places people already watch, so nobody has to open yet another dashboard to find out their agent got stuck.

What about agents talking to other agents?  I think most of that should happen through the systems of record, too.  If one agent needs another to do something, it can file the ticket, leave the comment, or open the PR, just like a human would.  That keeps the whole conversation visible and auditable, and it means a human can step in at any point without learning a new protocol (sorry, Gas Town).

### Identity: agents are users now

Agents need real accounts in your orgs, projects, and roles, sitting right next to the humans in the systems of record.  The rule I like is simple: if an agent mostly wrote a PR, the agent's service account should be the one to open it.  Sometimes an agent should act as itself, and sometimes it should act on behalf of the person steering it, so Harness has to model both.  Accountability still lands on a human, but at least now you can see who typed what.  Creating the service accounts and building the proxy around the sandbox to inject short-lived tokens for your harness is the hard part, and it's vendor-specific.  DM me if you want to talk about strategy.

## The Tools quadrant

### Infrastructure: MCP servers

Agents only get dangerous (and useful!) through their tools.  A model on its own can only produce text; a model with tools can send email, merge code, and spend money.  More and more of those tools are MCP servers: some you run yourself, some your vendors run for you, and a growing number hosted remotely by the SaaS products themselves.  Build your servers in a way that allows for easy composition - hide as much complexity as you can from the agent to save tokens.  Make a “change-account-status” MCP tool, rather than asking the agent to cobble together a read, write, email, and database tool call.

### Networking: the MCP gateway is where policy lives

This is the chokepoint we build at Arcade, so feel free to discount my enthusiasm here.  The MCP gateway [picks the handful of tools](https://www.arcade.dev/blog/tool-recommendation) that matter for a task out of the hundreds available, checks [policy at every tool call](https://www.arcade.dev/blog/one-question-every-tool-call), and writes down who did what, on whose behalf, with which inputs and outputs.  It's also your best defense against what Simon Willison calls [the lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/): an agent that can see private data, read untrusted content, and talk to the outside world.  This is the most important quadrant for safety and identity. Getting this right is hard, but if you do it right, you end up with fine-grained control over every potentially sensitive thing the agent could do.

The gateway is also a natural home for the skills router.  A skill is a packaged chunk of know-how (instructions, examples, and sometimes a script) that an agent loads when the task calls for it.  5 years ago we would call these “runbooks”.  Once your library grows into the hundreds, nobody can load them all, so you need a skills router: something that looks at the agent and the task and hands over the few skills that actually fit.  It's the same job the gateway already does for tools, just for knowledge instead of actions.  Skills are moving onto MCP, too: the [MCP Skills Extension](https://modelcontextprotocol.io/seps/2640-skills-extension) went final in September, so any MCP server can publish a library of SKILL.md files.  Popular frameworks like [FastMCP](https://gofastmcp.com/docs/python-sdk/fastmcp-skills-extension) already support it, and the GitHub, Hugging Face, and Cloudflare MCP servers are already shipping skills alongside their tools.

### Identity: credentials per action

The Tools quadrant is where identity gets real, because this is where the agent borrows someone's access (potentially), integrates with other systems, and blends its permission model with “real” humans.  The gateway should fetch credentials per action, scoped to the run and to the human steering it, and get them from your identity provider rather than from a secrets file sitting in the sandbox.  Newer MCP authorization work, like enterprise-managed authorization and cross-app access, is about plugging all of this into the IdP you already have.  You can also use API keys for service accounts, and again, that shouldn’t ever be seen by the agent - the MCP gateway can hold and inject those credentials when needed.  Good MCP gateways separate the identity of the agent connecting to it from the identity of the tool call in the remote system.

Skills belong to everyone, which is exactly why they need governance.  A skill is a set of instructions that an agent will follow with your credentials (via tools), so it deserves to be treated like code.  It should be versioned and changed through review, whether that history lives in a repo or in the control plane itself.  It should be scoped by role and org, so the skill that can touch production isn't loaded into every intern's session.  You should know where it came from, because provenance matters just as much for a skill as it does for a package from npm.  And it should be measured, so a change to a skill only ships when your evals say it actually made things better.

## It's agents all the way down

Here's the part I'm most excited about for 2027: every one of those quadrants is ripe for an agent of its own.  I've started calling this turtling, as in "it's turtles all the way down."  Once you have good infrastructure for running agents, the pieces of the agent stack start to look like great places to put more agents.

Take the LLM router.  Today it's mostly rules: send this team's traffic to that model, and fall back to another when the first one is down.  In 2027 the router becomes an agent of its own.  It reads each request, compresses the context so you aren't paying for 200k tokens of stale history, and picks the cheapest model that can actually do the job.  The Context quadrant goes the same way, with refresh agents that keep the RAG index in sync with the Systems of Record, and compression agents that decide which memories are still worth keeping and let the rest decay.  And some tools are getting so complex that they already are agents - a "research this account" tool that plans, searches, and summarizes is a whole loop hiding behind a single tool call.

Turtling is powerful, but it raises the stakes on everything above.  Each inner agent needs the same three things as the outer one: infrastructure to run on, a chokepoint to watch it, and an identity of its own.  A tool that is secretly an agent still has to act on behalf of the human who started the run, and its tokens and tool calls need to show up in the same trace as its parent's.  Skip that, and you end up with agents calling agents calling agents, and no way to tell which turtle made the mistake.

## Watching all four quadrants

OpenTelemetry carries over nicely for the boring stuff like latency and errors.  But agents add a whole new layer (turns, tokens, and cost per task), and tools add another: which tool ran, with what arguments, and on whose authority.  Traces for agents aren't a solved problem yet.  I'm a member of one of the [Agentic AI Foundation](https://aaif.io)'s working groups (the AAIF is where MCP lives now), and I get to work alongside the people leading those groups and shipping things like MCP elicitation.  Agentic tracing is one of the active proposals there.  Whatever lands, plan for the storage bill, and make sure you can export the data to systems you own.

All that data only matters if something reads it.  Evals tell you whether a new model or skill made things better.  Memory analysis finds what agents keep re-learning.  Then you tune: collect the comments humans keep leaving on PRs and fold them into your review skills, and preload the files that every agent ends up reading anyway.  This is the layer that lets your agents get better on their own over time, and it's where tools like [Harbor](https://www.harborframework.com) come in.

## Rent the models and the harness.  Own the rest.

If you're building custom agents, you'll end up running all four quadrants, though you should still buy the models, the harnesses, and the sandboxes rather than building them.  If you're rolling out an off-the-shelf experience, like Claude for the whole company, the vendor runs most of the LLM and Harness quadrants for you, and you get a lot for free.  What you can't outsource is identity in every quadrant, the skills and memory that describe how your company works, the gateways where policy lives, and the telemetry that tells you whether any of it is working.  Those describe your business, not your vendor's.

Sometimes the best option for a box is open source ([LiteLLM](https://github.com/BerriAI/litellm) is a great LLM router), and sometimes it's a commercial product ([Arcade](https://www.arcade.dev) for the MCP gateway of course, or [Render Sandboxes](https://render.com/sandboxes) for, well, sandboxes).  I'm not going to pick a winner for every box, and the right answer will change next quarter anyway.  What doesn't change is that you need _something_ in every box.  Treat this post as a checklist: walk the grid, and for each quadrant make sure you can name your infrastructure, your network chokepoint, and how identity works.  The empty boxes are where your incidents will come from.

See you in 2027.  Bring a bigger telemetry budget.

_The diagrams in this post are made with [Mermaid](https://mermaid.js.org), and you are welcome to borrow them.  Here's the source for [the agent](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/agent-anatomy.mmd), [the buzzwords](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/agent-buzzwords.mmd), [the cloud stack](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/stack-cloud.mmd), [the mobile stack](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/stack-mobile.mmd), [the agent stack](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/agent-stack.mmd), and [the expanded quadrants](/images/posts/2026-12-13-agent-infrastructure-primitives-for-2027/stack-expansion.mmd)._

[^1]: Skills could arguably live in Context.  I chose to put them in Tools because they aren't pre-loaded into the context: the agent searches for the skills it needs, as it needs them, via tool calls.  It's a subtle distinction, and I could be wrong about it.

[^2]: Some people call this an “Agent Factory”, but I’m wary of using that term - folks are arguing over the definition right now (Does it need to be self improving? Can it have a human in the loop?). I’m staying out of this fight for now.

