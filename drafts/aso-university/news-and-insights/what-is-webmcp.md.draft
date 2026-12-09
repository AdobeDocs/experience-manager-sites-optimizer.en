---
title: 'What is WebMCP'
description: Learn how WebMCP lets personal AI agents use website tools directly, how it differs from MCP, and how to prepare for agent-driven interactions.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 418
last-substantial-update: 2026-12-04
jira: KT-23352
---
# What is WebMCP

By **Quentin Yacoub**, SEO/GEO specialist

>[!VIDEO](https://video.tv.adobe.com/v/3509194/?learn=on&enablevpops)

WebMCP is a proposed web standard that lets a web page publish tools that personal agents can call directly, instead of
clicking through the page the way a person would. It is being incubated in the W3C Web Machine Learning Community
Group and is still experimental. Today it works in Chromium-based browsers through origin trials and in the ChatGPT
desktop app's built-in browser. For most sites, the best place to start is an accessible site and one read-only tool
on your most useful search or filter. In AEM Sites Optimizer, the
[WebMCP Integration](https://sitesoptimizer.live/opportunities/webmcp-integration) opportunity, in beta, recommends
WebMCP tools for the pages personal agents are most likely to land on.

## Key takeaways

* WebMCP lets a page tell personal agents which actions it offers, so an agent can call a tool instead of guessing its way
  through the interface.
* WebMCP runs in the visitor's browser and complements MCP, which connects AI platforms to your servers.
* Read-only tools are the safest place to start. Any tool that changes something should ask the person to confirm.
* WebMCP is experimental and support is Chromium first, so an accessible site still matters more.

## Why do personal agents struggle with websites today?

Personal agents no longer just answer questions. They search, compare products and book things for the people using them,
on websites that were designed for human eyes. To use a page, an agent typically looks at screenshots, reads the page
code, or reads the accessibility tree, the structured version of the page that screen readers use. It then works out
which control to use, clicks, scrolls, checks the page again and repeats.

Each of those steps takes time and costs money to run, and each one is a chance to get something wrong. A misread
filter or a hidden menu can be enough to make the whole task fail.

## What is WebMCP?

WebMCP lets a web page publish tools that personal agents can call directly. A tool is a function the site already knows
how to run, such as a product search, described in a way an AI model can understand.

WebMCP is a proposed standard, not a finished one. The W3C Web Machine Learning Community Group is incubating it as
an open web standard. In practice, it lets your interface work like an API for personal agents without you having to build and
maintain a separate one.

## What changes when a page offers a tool?

Take an example: a personal agent shopping for running shoes in size 42 under $120.

| Without WebMCP | With WebMCP |
|---|---|
| The personal agent loads the page, finds the filters, clicks a size, then a price, scrolls the results and checks the page again. | The page tells the agent it has a tool called `search_products`. The agent calls it once with a query, a size and a maximum price. |
| Every step depends on the personal agent interpreting an interface built for people. | The agent gets back structured results: product names, prices and stock. |

The task is the same. The difference is that the personal agent asks the site for exactly what it needs instead of working
through the page one click at a time.

## What does a WebMCP tool tell a personal agent?

A WebMCP tool gives the personal agent three kinds of information:

* **A name and a description.** The description is written for a model, not for a person. It works like a meta
  description for AI: the personal agent reads it to decide whether the tool fits the task.
* **Parameters.** A structured definition of what the personal agent can ask for, such as a search query, a size or a maximum
  price.
* **Safety hints.** A tool can declare that it only reads data, so personal agents may call it without asking the person
  first. A tool that books, buys or sends something should be marked as consequential and ask the person to confirm.
  Agents treat these hints as claims made by the site, not as proof, and they still apply their own confirmation
  rules.

Developers declare tools in JavaScript. Chrome also supports a declarative option that turns an existing HTML form
into a tool; the W3C explainer still describes that form-based approach as under exploration.

## How is WebMCP different from MCP?

MCP, the Model Context Protocol, connects an AI platform to a service's backend. WebMCP brings tools into the web page
itself.

| | MCP | WebMCP |
|---|---|---|
| Where it runs | On your servers, connected to an AI platform | In your web page, in the visitor's browser |
| What it reuses | A separate integration you build and maintain | The code your site already runs |
| Login and user state | Handled by the integration itself | The session the visitor is already signed into |
| What the person sees | A conversation with the AI app | The page updating as the personal agent works |

The two are not rivals. WebMCP is designed to complement MCP, not to replace it, and a site can support both.

## What can you use WebMCP for?

It helps to think in two directions: from reading data to taking action, and from simple to complex.

| Level | Examples | Example tool | What it takes |
|---|---|---|---|
| Start here: content search | Blog, news site, help docs | `search_news(query)` | Read-only. A static index of your content can be enough. |
| Light actions | Lead or contact form, quote request | `request_quote(name, email, need)` | Sends information but no purchase or booking. |
| Live data | Product search with filters, stock levels, open dates | `search_products(query, size, maxPrice)` | Read-only, but needs your live APIs. |
| High-stakes flows | Cart, booking, account actions, checkout | `checkout(cartId)` | A signed-in session and explicit confirmation. Payment is often handed back to the person or to a dedicated commerce protocol. |

The further you move toward actions, signed-in users and payment, the more care a tool needs.

## How much does WebMCP help personal agents?

The Adobe Experience Manager (AEM) Forms team ran a controlled benchmark in October 2026 on a sample benefits
application. Compared with scripted clicking and typing, completing the form through WebMCP tools took:

* **85% less execution time:** a median of 4.25 seconds instead of 28.09 seconds.
* **71% fewer steps:** 5 interactions instead of 17.

The test covered 6 scenarios with 3 runs each, used synthetic data and excluded the time a model spends thinking. It
is one sample form in a controlled test, not a measure of results on a live site. It does show the direction: a
structured tool is easier for a personal agent to use than a page built for human eyes.

## Where does WebMCP stand today?

WebMCP has moved from a proposal to real use in about a year:

* **August 2025:** engineers at Microsoft and Google publish the first WebMCP explainer.
* **September 2025:** the W3C Web Machine Learning Community Group adds WebMCP to its charter, so it can develop as an
  open web standard.
* **August 25, 2026:** OpenAI announces WebMCP support in the ChatGPT desktop app.

Support as of November 2026:

| Browser or personal agent | Status |
|---|---|
| Google Chrome | Origin trial from Chrome 149. Developers can also turn WebMCP on locally with a Chrome flag. |
| Microsoft Edge | Origin trial from Edge 150. |
| ChatGPT desktop app | In the app's built-in browser, ChatGPT Work and Codex can discover and use a page's WebMCP tools, which OpenAI calls site tools. |
| Firefox | Mozilla's [position](https://github.com/mozilla/standards-positions/issues/1412) is neutral. |
| Safari | WebKit [opposes](https://github.com/WebKit/standards-positions/issues/670) the proposal. |

## What should you keep in mind before adopting WebMCP?

* **WebMCP is experimental.** The draft specification is still being revised, and the API can change again.
* **Support is limited.** Today it works mainly in Chromium-based browsers and in the ChatGPT desktop app's built-in
  browser.
* **It is one protocol among several.** Personal agents also use MCP, the Universal Commerce Protocol (UCP) and the Agentic
  Commerce Protocol (ACP), and it is not yet clear which ones agents will rely on most.
* **Actions need care.** Tools that touch carts, bookings or accounts need signed-in sessions, confirmation steps and
  a proper security review.
* **Tool calls do not show up as such in your server logs.** A tool runs in the visitor's browser. Your server may see
  the requests a tool makes to your APIs, but nothing marks them as a personal agent's tool call. To measure use, record each
  call as an analytics event.
* **Accessibility comes first.** Most personal agents still navigate pages the way people do. WebMCP is a bonus on top of a
  solid, accessible site, not a replacement for one.

## Where should you start?

1. **Make your site easy for personal agents to read.** Clean, accessible pages are the foundation every agent relies on,
   with or without WebMCP. [Run a free check](https://sitesoptimizer.live/agent-ready) of how well agents can reach
   and read your site.
1. **Pilot one read-only tool** on your most useful search or filter. The risk is low, and you will learn quickly
   whether personal agents use it.
1. **Measure personal agent activity,** including tool calls, so you can see what works.

## How can AEM Sites Optimizer help?

[AEM Sites Optimizer](https://sitesoptimizer.live/) has two beta opportunities for the two ways personal agents use your pages:
calling tools and reading the accessibility tree. Pages that offer both are the only ones every agent can use reliably,
so Sites Optimizer treats them as one job.

### WebMCP Integration (beta)

The WebMCP Integration opportunity recommends WebMCP tools for the pages personal agents are most likely to land on, groups
them into flows, and shows which pages already register them. You can preview the recommended tools on your own site
before you deploy them. The tools are hosted for you: to publish them, you add one script tag to every page, usually
once in your shared head template. [Learn about WebMCP Integration](https://sitesoptimizer.live/opportunities/webmcp-integration)

### Agent-Centric Accessibility (beta)

Many personal agents rely on the accessibility tree to understand a page. The Agent-Centric Accessibility opportunity checks
whether that tree is readable on your pages, so an agent can name, find and act on your elements. Fixing it helps
every agent, including the ones that cannot call WebMCP tools.
[Learn about Agent-Centric Accessibility](https://sitesoptimizer.live/opportunities/agent-centric-accessibility)

Sites Optimizer also has a new tab, in beta for co-innovation customers, that shows personal agent traffic to your
site, so you can measure the result.

## Frequently asked questions

### Does WebMCP help SEO or AI search visibility?

Not directly. Neither the W3C explainer nor Chrome's documentation presents WebMCP as a ranking or citation signal.
WebMCP helps a personal agent complete a task on a page it has already reached. Being found still depends on crawlable,
accessible content and the usual SEO fundamentals.

### Can you test WebMCP without affecting visitors?

Yes. In Chrome, the `chrome://flags/#enable-webmcp-testing` flag turns WebMCP on in your own browser only, so you can
try a tool locally first. Chrome's team also offers testing extensions, such as the Model Context Tool Inspector,
which lets you try a page's tools with a personal agent using plain-language prompts. Chrome visitors get WebMCP only
after you register your site for the origin trial and add its token to your pages.

### Does a WebMCP tool change anything for human visitors?

No. Registering a tool does not change the page people see. In browsers without WebMCP support, a registration script
that checks for the API simply does nothing. The human interface stays the primary way to use the site, and tools
work alongside it for personal agents.

### Does a content site need WebMCP?

Not necessarily. Content search is the easiest place to start, and a static index of your articles can be enough.
The biggest gains are on action-heavy sites, such as e-commerce, travel booking, software dashboards and complex
forms, where a tool saves a personal agent many steps and avoids costly mistakes. For any site, accessibility comes first.

## Related documentation

* [WebMCP explainer, W3C Web Machine Learning Community Group](https://github.com/webmachinelearning/webmcp)
* [WebMCP, Chrome for Developers](https://developer.chrome.com/docs/ai/webmcp)
* [Site tools, ChatGPT Learn](https://learn.chatgpt.com/docs/webmcp)
* [Accessibility issues opportunity, AEM Sites Optimizer](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)

## About the author

**Quentin Yacoub**, SEO/GEO Specialist at Adobe

Quentin started in SEO in 2021. He builds tools that optimize organic performance across traditional search with AEM
Sites Optimizer and AI-driven discovery with Adobe Brand Visibility.

[Connect on LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
