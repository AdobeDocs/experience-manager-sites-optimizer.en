---
title: 'What is Poppy: the Personal Agent Protocol?'
description: Learn how Poppy helps businesses work with personal AI agents, how customers control access, and how to get started.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 205
last-substantial-update: 2026-12-04
jira: KT-23351
---
# What is Poppy: the Personal Agent Protocol?

By **Quentin Yacoub**, SEO/GEO specialist

>[!VIDEO](https://video.tv.adobe.com/v/3509193/?learn=on&enablevpops){transcript=true}

Poppy, short for Personal Agent Protocol, is an open standard from Meta and Sierra for how a personal agent works
with a business on one person's behalf. A business publishes one file, poppy.json, at `/.well-known/poppy.json`, to
tell agents who it is and how to reach it: through its website, its APIs or Model Context Protocol (MCP) server, or
its own agent. Version 1.0 came out on November 13, 2026, and Meta's personal agent, Muse, is the first to support
it. A good first step is a Poppy file that points agents to one read-only search tool, so you learn what they ask.
In AEM Sites Optimizer, [Personal Agent Optimization](https://sitesoptimizer.live/opportunities/personal-agent-optimization),
in beta, shows how personal agents experience your site.

## Key takeaways

* Poppy gives businesses choices between blocking personal agents and letting them act as the customer with full
  access.
* It starts with one file at `/.well-known/poppy.json` that tells personal agents how they can reach you: your website, your
  APIs or MCP server, or your own agent.
* When a task needs the customer's account, the customer signs in on your own page and chooses what their personal agent can
  do.
* Muse is the first personal agent to support Poppy. Start by listening: point agents to one read-only tool and
  record what they ask.

## What is Poppy?

A personal agent is an AI agent that acts for one person. It searches, compares, books and buys on their behalf, and
many of those tasks end at a business. Poppy, the Personal Agent Protocol, is an open standard for how a personal
agent works with a business on that person's behalf: how it finds what the business offers, how the customer signs
in, and which path the agent uses to get the task done.

Meta and Sierra announced Poppy on October 6, 2026, and released version 1.0 on November 13, 2026. Muse, Meta's
personal agent, is the first personal agent to support it, and Poppy has been on for everyone who uses Muse since
November 13. In my tests, Muse requested the Poppy file when it navigated a site with its browser. It didn't request
it when it only fetched a page to read it.

## Why does Poppy matter?

Until now, it has been all or nothing. A business either blocks personal agents, or lets them sign in as the customer and do
anything the customer can do. As agents do more, both sides waste effort: businesses try to detect agents, and agents
try to avoid detection.

Poppy adds the steps in between. Here is what they could look like for an online shop:

| Level | What the personal agent can do (example for a shop) |
|---|---|
| Blocked | Nothing: no personal agents allowed |
| Any personal agent | Search products and ask questions |
| After sign-in | See the customer's orders |
| With the customer's approval | Place an order |
| Full access | Act as the customer |

With those steps, a business can:

* **Recognize real customers.** Many businesses can't easily tell a personal agent acting for a real customer from
  unwanted bots, so they block both. Poppy lets you identify personal agents that use the protocol and let them through.
* **Guide each task.** Instead of leaving a personal agent to learn by trial and error, you can point it to the path that
  works best for each task: a page, an API or your own agent.
* **See the whole visit.** Website visits, API calls and conversations with your personal agent are connected in one session,
  so you see the whole interaction instead of disconnected pieces.

## What does a Poppy file look like?

A Poppy file is a JSON file at a fixed address on your domain, `https://your-domain/.well-known/poppy.json`, served
over HTTPS. It tells personal agents who you are and how they can reach you: through your website, your APIs or MCP
server, or your own agent. Agents look for it at that address, so no page needs to link to it.

### An example Poppy file

Here is an example for a fictional shop that offers one read-only MCP server:

```json
{
  "protocol_version": "1.0",
  "organization": {
    "name": "Example Outdoors",
    "domain": "example.com"
  },
  "web": {},
  "apis": [{
    "type": "mcp",
    "url": "https://example.com/mcp",
    "description": "Search products, sizes and stock. Read-only."
  }]
}
```

### What each field tells a personal agent

| Field | What it tells a personal agent |
|---|---|
| `protocol_version` | The version of Poppy the file follows: here, 1.0. |
| `organization` | Your name and your domain. The domain must match the host that serves the file. |
| `web` | Your website. Left empty, it means personal agents browse it as ordinary signed-out visitors. |
| `apis` | Each API you offer, with its type, its address and a short description that helps the personal agent pick the right one. |

A file can also describe your own personal agent (`agent`) and the permissions customers can grant when they sign in (`auth`),
and give an address where agents find the tasks you don't offer through Poppy, your skills and where to send feedback
(`tasks`). These are optional, but every file needs at least one way to reach you: your website, an API or your agent.

## How does sign-in work with Poppy?

A personal agent can start as a guest, which may be enough to check what's in stock or ask about a returns policy.
When a task needs the customer's account, such as checking an order or completing a purchase, the customer signs in
on your own page. Poppy uses OAuth, an established standard for authorizing access, so the agent doesn't handle the
customer's password in that flow.

You define the permissions available and describe them. The customer chooses what to grant, such as read-only or
write access, and can change or revoke that access later. A question asked before sign-in and an order placed after
it are part of the same session, whether the personal agent used your website, your APIs or your agent.

## What happened when I tested Poppy with four personal agents?

On November 18, 2026, I tested Poppy on a demo shop on my own site. Its Poppy file offered the shop's APIs, including
an MCP server, and customer sign-in. Four personal agents got the same request: buy a red toque. The request never
mentioned Poppy.

| Personal agent | Used the Poppy file? | How it shopped |
|---|---|---|
| Muse | Yes | Found the file on its own, used the shop's MCP server and had the customer sign in through Poppy |
| Dots | No | Website only |
| Gemini | No | Website only |
| Grok Bot | No | Website only |

Only Muse used Poppy. Here is what it did:

1. **Read the Poppy file on its own,** with no link from any page.
1. **Built the cart and the checkout** through the shop's MCP server.
1. **Asked the customer to sign in** on the shop's own page, because completing the order needed their account.
1. **Showed a permission screen in the file's own words.** The access it asked for was described exactly as the shop
   wrote it in its Poppy file.
1. **Placed the order through MCP,** with the customer approving each step.

Step 4 has a practical lesson: write your permission descriptions for customers, not for developers, because a personal agent
may show them word for word.

For example, a fictional shop could describe `orders:read` as "See your orders and deliveries" and `orders:write` as "Buy items and start returns." An agent might show those same descriptions on its permission screen.

This was one demo shop on one day, with a few runs per personal agent. A test account played the customer: it approved each
step and signed in when asked. Results varied between runs, and agents change quickly. The test shows what Muse could
do with a Poppy file, not how every visit will go.

## Where should you start?

Start by listening: learn what personal agents ask for before you build more.

1. **Publish a Poppy file** at `/.well-known/poppy.json`, so personal agents stop getting a 404.
1. **Offer one read-only tool,** such as your site search on an MCP server, and list it in the file.
1. **Record what personal agents ask, and send them on to your website.** An agent such as Muse sends the customer's request
   to your tool in plain words, for example "Find a waterproof jacket under $200". Keep a record of each request, and
   answer with links to the right pages so the agent continues on your website. You learn what customers want before
   they reach your pages.
1. **Add skills for your key tasks.** A skill explains how to complete a task with your APIs: what's needed first,
   the order of the calls and how to handle common outcomes.
1. **Test with real personal agents,** and check your setup with the validator in the Poppy implementation kit. Agents are
   changing fast, so keep testing what works on your site.

To see how personal agents experience your site today, [run a free check](https://sitesoptimizer.live/agent-ready)
of how well they can reach and read it.

## How can AEM help?

Adobe Experience Manager (AEM) can help you set up Poppy in two ways.

### Experience Hub (rolling out)

In Experience Hub, you can turn on Poppy for your AEM sites. Adobe publishes the Poppy file on your sites, records
what personal agents ask, and sends them on to your website. Your pages don't change.

### AEM Sites Optimizer (beta)

In [AEM Sites Optimizer](https://sitesoptimizer.live/), the Poppy for personal AI agents opportunity drafts your
Poppy file, a tasks list and one skill per task. The skills are written from real personal agent runs on your key tasks, and
you review the drafts before you publish anything. Sites Optimizer also checks whether your site serves a valid Poppy
file and, if it doesn't, tells you why, such as a 404 or a redirect to your home page. These features are in beta, for
co-innovation customers.
[Learn about Poppy for personal AI agents](https://sitesoptimizer.live/opportunities/poppy-for-personal-ai-agents)

## Frequently asked questions

### Does Poppy replace MCP or your APIs?

No. Poppy points personal agents to the APIs, MCP server or agent you offer, and adds what happens around them: how an agent
finds you, how the customer signs in and what the agent is allowed to do. Version 1.0 is built largely on existing
standards, such as MCP, OpenAPI and the Universal Commerce Protocol (UCP), with OAuth for sign-in.

### Do you need customer sign-in to start?

No. A website-only setup can start with the Poppy file alone, without customer sign-in. You can add APIs, sign-in and
your own personal agent in stages, starting with one customer task and adding more over time.

### How do you check that personal agents can read your Poppy file?

Start by opening `https://your-domain/.well-known/poppy.json` in a browser. You should get the JSON file itself, not
a web page, and the domain named in the file must match the host that serves it, after any redirects. Your content
delivery network (CDN) may treat personal agents differently from your browser, so make sure it serves `/.well-known/` to
agents without blocking the request or redirecting it to your home page. The Poppy implementation kit includes a
validator that acts as a test personal agent and reports which requirements your setup meets. In AEM Sites Optimizer,
the Poppy site check flags these problems too.

### Does Poppy help SEO or AI search visibility?

Not directly. The Poppy specification and announcements don't present it as a ranking or citation signal. Poppy helps
a personal agent that has already reached your site work with you. Being found still depends on crawlable, useful
content and the usual SEO fundamentals.

## Related documentation

* [Personal Agent Protocol](https://personalagentprotocol.org/)
* [Personal Agent Protocol 1.0 specification](https://personalagentprotocol.org/docs/1.0/spec)
* [Company implementation kit, Personal Agent Protocol](https://personalagentprotocol.org/kit/company)
* [More Ways for Muse to Work With Businesses, Muse blog](https://muse.ai/blog/poppy-personal-agent-protocol)

## About the author

**Quentin Yacoub**, SEO/GEO Specialist at Adobe

Quentin started in SEO in 2021. He builds tools that optimize organic performance across traditional search with AEM
Sites Optimizer and AI-driven discovery with Adobe Brand Visibility.

[Connect on LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
