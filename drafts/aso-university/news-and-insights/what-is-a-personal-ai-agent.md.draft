---
title: 'What is a personal AI agent?'
description: Learn how personal AI agents find, read, and act on web pages, and how to prepare your website for them.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 383
last-substantial-update: 2026-12-04
jira: KT-23353
hide: true
---
# What is a personal AI agent? {#personal-ai-agent-overview}

By **Quentin Yacoub**, SEO/GEO specialist

>[!VIDEO](https://video.tv.adobe.com/v/3509201/?learn=on&enablevpops)

A personal AI agent is an AI assistant that takes a goal from a person and completes it on the web for them. It uses its own browser to search, click and fill in forms, and it keeps working after the person closes the app. Unlike a chatbot, which reads your pages to answer a question, an agent operates your site, so it needs an interface it can use. Making your pages accessible is the most practical way to prepare, and the same fixes help people too.

**On this page**

* [What is a personal AI agent?](#what-is-a-personal-ai-agent)
* [How quickly are people adopting personal agents?](#adoption)
* [How is a personal agent different from an AI chatbot?](#agent-vs-chatbot)
* [How does a personal agent use your website?](#how-agents-use-your-site)
* [Why does accessibility matter for AI agents?](#why-accessibility-matters)
* [How can you tell when agents visit your site?](#detecting-agents)
* [How can AEM Sites Optimizer help?](#how-sites-optimizer-helps)
* [Frequently asked questions](#faq)
* [Related documentation](#related-documentation)

## Key takeaways

* Personal agents act on a person's behalf. They don't just answer questions; they search, click and fill in forms on your site.
* Agents that operate a browser rely on the structure of the page, the same accessibility tree that screen readers use. Clear names, labeled forms and a stable layout make tasks easier for agents and for people.
* No single signal shows every agent visit. Combining CDN logs, signed requests, user agents, page beacons and agent-only files gives a better estimate.

## What is a personal AI agent? {#what-is-a-personal-ai-agent}

A personal AI agent is an assistant that acts for one person. You give it a goal, such as "find an espresso machine under $300 with great reviews and buy it," and it works through the steps on the web until the job is done.

Four traits set a personal agent apart from other AI tools:

* **It takes a goal, not just a question.** The person describes an outcome, not a search.
* **It uses a real browser.** The agent runs on its own computer in the cloud, where it searches, clicks and fills in forms.
* **It is always on.** It keeps working after the person closes the app and can run tasks on a schedule.
* **It asks before it acts.** Bookings, payments and messages wait for the person's approval.

Well-known examples include Meta's Muse, OpenAI's Dots and Grok Bot.

## How quickly are people adopting personal agents? {#adoption}

Until recently, agents like these were mostly tools for technical users. In fall 2026, consumer versions reached large audiences quickly:

* **Muse:** More than 10 million people in the US and Canada set up Muse after it became available on September 8, 2026, Meta CEO Mark Zuckerberg said on the company's [October 21 earnings call](https://finance.yahoo.com/technology/ai/articles/mark-zuckerberg-says-over-10-183219964.html). That is roughly six weeks.
* **Dots:** OpenAI [introduced Dots](https://openai.com/index/introducing-dots/) on September 29, 2026. On October 11, OpenAI's Thibault Sottiaux posted that 1 million dots were running for their users. That figure counts agents, not unique people.
* **Grok Bot:** Grok Bot reached 800,000 paid weekly users in October, more than doubling in a month, according to Gwynne Shotwell on the SpaceX third-quarter 2026 earnings call on October 20.

## How is a personal agent different from an AI chatbot? {#agent-vs-chatbot}

A chatbot answers questions while you talk to it. A personal agent completes tasks in the background. That difference changes what each one needs from your website.

| | AI chatbot | Personal agent |
|---|---|---|
| What you give it | A question | A goal or a standing job |
| When it works | While you chat with it | In the background, even with the app closed |
| What it does with your site | Reads pages and cites them in an answer | Searches, clicks and fills in forms |
| What it needs from your site | Content it can read | An interface it can operate |

Some chatbots could already browse the web, for example ChatGPT agent mode or Perplexity Comet. What is new is that personal agents act on their own, in the background, without the person watching each step.

## How does a personal agent use your website? {#how-agents-use-your-site}

A typical agent visit has four steps, and each one can break.

1. **Find.** The agent finds your site, often through an AI search engine, before it ever reaches your pages.
1. **Read.** It usually loads the page in its browser, like a person would. Some agents can also fetch only the raw HTML.
1. **Act.** It uses the structure of the page to find the right button or field, then clicks and types.
1. **Confirm.** For anything sensitive, such as a payment, it hands control back to the person.

Common points of failure:

* **Blocked access.** A firewall or bot challenge can stop the agent before the page loads.
* **Hidden content.** Content that appears only after JavaScript runs is invisible to an agent that fetched just the raw HTML.
* **Unclear structure.** An icon button without an accessible name, such as a missing `aria-label` attribute, gives the agent no way to tell what the button does. It may click the wrong one.

![Diagram of a personal agent's visit in four steps. Find: it finds your site, often through an AI search engine. Read: it loads the page in its browser or fetches the raw HTML. Act: it uses the page structure to find the right button or field. Confirm: it hands sensitive steps, such as payment, back to the person. The Read step can fail when a firewall or bot challenge blocks the agent, or when content appears only after JavaScript runs. The Act step can fail when an icon button has no accessible name.](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png){width="66%" align="center"}

*An agent visit has four steps. Most failures happen while it reads the page or tries to act on it.*

[View full-size diagram](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png)

## Why does accessibility matter for AI agents? {#why-accessibility-matters}

Where a person sees a page, an agent that operates a browser reads the accessibility tree. This is the structured version of the page that screen readers use: each element's role, such as heading, text box or button, and its name, such as "Email" or "Book a call." If those names are missing or vague, the agent has to guess.

![Illustrative diagram of one form shown two ways. What a person sees: a form with the heading Book a demo, an Email field and a red Book a call button. What the agent reads: the accessibility tree for the same form, listing a main region, a heading named Book a demo, a textbox named Email and a button named Book a call.](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png){align="center"}

*The same form as a person sees it and as an agent reads it.*

[View full-size diagram](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png)

Four areas matter most:

| Priority | What it means |
|---|---|
| Clear names | Use real links and buttons, labeled for what they actually do. |
| Nothing in the way | Avoid pop-ups and cookie walls that hide content. |
| A stable layout | Content that shifts while it loads can make an agent click the wrong thing. |
| Labeled forms | Give every field a visible label so the agent knows what to type. |

This work is not only for agents. The same fixes make your site easier to use for people, including people who use screen readers and other assistive technology.

## How can you tell when agents visit your site? {#detecting-agents}

Detecting personal agents is harder than it sounds. Most don't identify themselves, they browse from cloud computers that look like regular visitors, and analytics tags either miss them or count them as people.

No single signal sees every agent, so combine several:

| Signal | What it can show |
|---|---|
| CDN logs | Every request, including AI crawlers that never run JavaScript |
| Signed requests | Agents that sign their requests with Web Bot Auth. OpenAI [documents](https://developers.openai.com/commerce/agent-access) this for certain requests from ChatGPT's cloud browser. |
| User agents | Agents that name themselves in the user-agent string |
| Page beacons | Agents that load the page in a browser and run tags, such as Adobe Analytics |
| Agent-only files | Requests for files made for agents, such as `llms.txt` or Markdown versions of pages. People rarely request these, so they are a strong signal. |

Each signal has blind spots. Together, they give you an estimate of activity for each agent.

![Diagram grouping five ways to detect agent visits by where each one observes the visit. In the request itself: the user-agent string, when an agent names itself, and a Web Bot Auth signature, which some agents add. At your servers and CDN: CDN logs, which record every request, including AI crawlers that never run JavaScript, and requests for agent-only files such as llms.txt or Markdown versions of pages. In the browser: page beacons, such as Adobe Analytics, which see only visitors that load the page and run its tags. A note says each signal has blind spots, and together they estimate visits for each agent.](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png){width="66%" align="center"}

*Each signal sees agent visits from a different place. None of them sees every agent.*

[View full-size diagram](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png)

## How can AEM Sites Optimizer help? {#how-sites-optimizer-helps}

AEM Sites Optimizer can detect accessibility issues across your site and suggest fixes based on the Web Content Accessibility Guidelines (WCAG). The ASO University lesson also notes that Sites Optimizer offers a dashboard that tracks the personal agents visiting your site and the tasks they come to do.

### Accessibility issues opportunity

The [Accessibility issues opportunity](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) lists each issue with its WCAG guideline, its impact on users, the failing elements and where they appear on the page. AI-generated suggestions appear under **How to fix the issue**. Deploying fixes automatically requires Sites Optimizer Ultimate; otherwise, **Request approval** notifies your AEM site administrator. Check the current documentation for your site's requirements before applying changes.

## Frequently asked questions {#faq}

### Should you block personal agents?

That is a business decision, but review it deliberately. A firewall or bot challenge set up for unwanted bots can also stop an agent completing a task for a real customer before the page loads.

### Does an accessible site guarantee that agents complete their tasks?

No. Accessibility removes common obstacles, such as unnamed buttons and unlabeled fields, but an agent can still be blocked at the network level or miss content that loads only with JavaScript. Agents also hand sensitive steps, like payment, back to the person.

## Related documentation {#related-documentation}

* [Get started with AEM Sites Optimizer](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Accessibility issues opportunity](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [OpenAI developer documentation: agent access](https://developers.openai.com/commerce/agent-access)
* [What is Poppy: the Personal Agent Protocol?](what-is-poppy-the-personal-agent-protocol.md)
* [What is WebMCP](what-is-webmcp.md)

## About the author

**Quentin Yacoub**, SEO/GEO specialist

Quentin Yacoub is an SEO and GEO specialist working as a domain expert with the engineering team behind AEM Sites Optimizer.
