---
title: 'How do you optimize a website for personal AI agents?'
description: Learn how to help personal AI agents access, read, and use your website, and how to test their progress.
role: Developer, User
level: Beginner, Intermediate, Experienced
last-substantial-update: 2026-12-04
---
# How do you optimize a website for personal AI agents?

By **Quentin Yacoub**, SEO/GEO specialist

To optimize a website for personal AI agents, make sure agents can reach your pages, read your key content even when they don't run JavaScript, and operate your buttons and forms. The ASO University lesson calls this work Personal Agent Optimization (PAO), a new term rather than an industry standard. PAO builds on search engine optimization (SEO) and generative engine optimization (GEO), because an agent still has to find your site first. What changes is how you measure success: by the task the agent completes, such as a booking or a purchase, not by a click or a citation.

**On this page**

* [What is Personal Agent Optimization (PAO)?](#what-is-pao)
* [How is PAO different from SEO and GEO?](#pao-vs-seo-geo)
* [How do you make sure agents can reach your site?](#access)
* [How do you make sure agents can read your content?](#read)
* [How do you help agents use your buttons and forms?](#interact)
* [Where should you start?](#where-to-start)
* [How can AEM Sites Optimizer help?](#how-sites-optimizer-helps)
* [Frequently asked questions](#faq)
* [Related documentation](#related-documentation)

## Key takeaways

* Personal agents don't just read your site. They use it to finish a task for someone, so success is the completed task, such as a booking or a purchase.
* Most problems fall into three areas: the agent can't reach the page, can't see the content, or can't operate the buttons and forms.
* Accessibility work helps agents and people, but a good accessibility score doesn't prove that agents succeed. Test your key journeys with real agents.

## What is Personal Agent Optimization (PAO)? {#what-is-pao}

Personal Agent Optimization (PAO) is the work of making your website easy for personal agents to find, access, read and use, so they can complete the task they came to do. A personal agent is an AI assistant that takes a goal from a person, such as booking a table or buying a product, and completes it on the web for them. The term comes from the presenter of the ASO University lesson. It's new, and not an industry standard yet.

PAO is easiest to follow in the order an agent works:

1. **Find.** The agent finds your site when it searches the web. This is the work of SEO and GEO.
1. **Access.** The agent reaches your pages with no blocks, challenges or dead ends.
1. **Read.** The agent sees your content, including prices and dates.
1. **Interact.** Your search, buttons and forms work for the agent.
1. **Track.** You see which agents visit and where they fail.

Access, Read and Interact are the core. What counts is the result they lead to: a booking, a sign-up, an answer or a purchase.

![Diagram of Personal Agent Optimization in order. Before: Find, where agents find your site when they search the web, which is the work of SEO and GEO. Then the core, three steps: Access, where agents reach the site with no blocks, challenges or dead ends; Read, where agents see the content, prices and dates; and Interact, where search, buttons and forms work for agents. The core ends in a completed task: a booking, a sign-up, an answer or a purchase. After: Track, where you see which agents visit and where they fail.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-1-pao-in-order.png){width="66%" align="center"}

*Finding your site comes first, but the three core steps decide whether the agent completes the task.*

## How is PAO different from SEO and GEO? {#pao-vs-seo-geo}

PAO doesn't replace SEO or GEO. It builds on them, because an agent has to find your site and read it before it can act. The difference is who uses your site and what you get when it works.

| | SEO | GEO | PAO |
|---|---|---|---|
| Who uses your site | Search engines | Generative engines | Personal agents |
| What they do | Crawl, index and rank your pages | Read your pages and cite them in an answer | Use your site to complete a task |
| What it relies on | Pages that can be crawled and indexed | Readable, structured, quotable content | Access, an interface agents can operate, and agent protocols |
| What you win | A click | A citation | A booking, a purchase or a sign-up |

The search and content work you already do carries over. What's new is letting agents through and giving them an interface they can operate.

## How do you make sure agents can reach your site? {#access}

Access starts with a decision: which agents do you want to welcome? Blocking some agents is a valid choice, as long as your setup actually applies the choice you made.

In the presenter's experience, the most common blocker today isn't robots.txt. It's the content delivery network (CDN) or firewall. OpenAI's own guidance also notes that firewalls can [block or interrupt its cloud browser](https://developers.openai.com/commerce/agent-access). Three situations to check:

| What gets in the way | What to do |
|---|---|
| **A bot challenge.** A CAPTCHA or JavaScript challenge stops the agent's browser before the page loads. | Let the agents you welcome through your CDN and firewall. |
| **A default you didn't choose.** Since September 15, 2026, [new Cloudflare domains block bots classified as Agent or Training on pages that display ads](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/), while Search bots stay allowed. Customers can change the setting. | Check your CDN's AI bot settings. |
| **A rule for a name nobody sends.** Some personal agents browse with an ordinary Chrome user agent, so robots.txt rules written for an agent's name miss them. | Don't rely on robots.txt alone. |

### Quick check: find agents in your logs

Here is a real request from OpenAI's Dots agent, taken from the presenter's test site logs in November 2026:

```text
GET /barista-one -> 200
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/156.0.0.0 Safari/537.36
Signature-Agent: "https://chatgpt.com"
```

The user agent looks like an ordinary Chrome browser on Linux, so a rule that looks for an OpenAI bot name wouldn't match it. The `Signature-Agent` header is what gives it away: OpenAI [documents](https://developers.openai.com/commerce/agent-access) that requests from ChatGPT's cloud browser can carry a signature with this header. Then check the status code your site returned. A 200 means the agent got through. A 403 means it was blocked.

## How do you make sure agents can read your content? {#read}

Once an agent gets in, it has to see your content. Some agents read the raw HTML first, without running JavaScript. If your page loads key content, such as the price, with JavaScript, that HTML can be an empty shell:

```html
<body>
  <div id="root"></div>
  <script src="/app.js"></script>
</body>
```

To an agent that reads only this HTML, the page has no product, no price and no button. In the presenter's test, Meta Muse took twice as long to find a price that was loaded by JavaScript.

To make your content readable:

* **Render key pages on the server, or use static pages,** so the content is in the HTML from the start.
* **Keep key content visible without a login, cookie wall or interstitial** in front of it.
* **Use clear headings, and write prices and dates as text,** so the details are easy to find.

## How do you help agents use your buttons and forms? {#interact}

To act, agents that operate a browser read the page's accessibility tree. This is the structure screen readers use: each element's role, such as button or text box, and its name, such as "Add to cart." That makes accessibility the safest bet, and it helps people first.

Names must match what each button does. In the presenter's test with four personal agents in November 2026, each agent had to add a product to the cart:

* **Names swapped.** When the cart button was named "Add to wishlist" and the wishlist button "Add to cart," agents clicked the wishlist first in 5 of 10 runs. All five still got the product into the cart, but on a Pay or Delete button, a wrong click can't be undone.
* **No names.** When the icon buttons had no names at all, agents clicked the wishlist first in 0 of 12 runs.

It's a small test, but the lesson is clear: a wrong name can be worse than no name. A missing name isn't the fix, though. Agents may guess from an icon, but screen readers can't.

![Illustrative diagram of two icon buttons, a cart and a heart, named three different ways in the code agents read. Names swapped: the cart button is named Add to wishlist and the heart button Add to cart. In the presenter's test, agents clicked the wishlist first in 5 of 10 runs. No names: neither button has a name, and agents clicked the wishlist first in 0 of 12 runs, but screen readers can't guess a button's name from its picture. Names that match: the cart button is named Add to cart and the heart button Add to wishlist, which works for agents and for screen readers.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-3-wrong-label.png){width="66%" align="center"}

*A wrong name can mislead an agent more than no name, and only a matching name also works for screen readers.*

Three other things can get in the way:

* **Icon-only buttons.** Give every button and link a clear name that matches what it does.
* **Pop-ups.** In the presenter's WebMCP benchmark in October 2026, a cookie banner blocked Gemini. Keep pop-ups away from the buttons agents need.
* **Forms without labels.** Fields with no visible label leave the agent guessing what to type. Give every field a visible label.

Keep one limit in mind: accessibility scores check prerequisites, not results. A good score shows that the basics are in place, not that an agent can finish the task. Test your key journeys with real agents.

## Where should you start? {#where-to-start}

1. **Check access.** Make sure agents can reach your site, with no CDN blocks, bot challenges or JavaScript-only content.
1. **Test key journeys.** Run your most important tasks with real agents and see where they get stuck. Accessibility fixes remove many blockers.
1. **Experiment, then measure.** Try what isn't proven yet, such as Markdown versions of your pages, llms.txt or WebMCP, and measure what each one brings.
1. **Track agents.** Combine analytics, agent-only files and CDN logs. None of them sees everything on its own.

Agents are changing fast, so keep testing what works on your site.

## How can AEM Sites Optimizer help? {#how-sites-optimizer-helps}

AEM Sites Optimizer can help with several of these steps, from fixing accessibility issues to testing how ready your site is for personal agents.

### Accessibility issues opportunity

The [Accessibility issues opportunity](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) finds accessibility issues across your site and maps each one to the Web Content Accessibility Guidelines (WCAG). For each issue, it shows the guideline, the impact on users, the failing elements and where they appear on the page, with AI-generated suggestions under **How to fix the issue**. Deploying fixes automatically requires Sites Optimizer Ultimate. Otherwise, **Request approval** sends your AEM site administrator an email with the details of the fix.

### Personal Agent Optimization (beta)

Personal Agent Optimization is available in beta for co-innovation customers. It shows which personal agents visit your site and where they fail, scores how ready your site is by having a real agent test your key tasks, and suggests a fix for each issue it finds. The **Readiness** tab breaks the score into the same areas this article covers: Access, Read and Interact, plus an **Agent test** score.

![The Personal Agent Optimization page in AEM Sites Optimizer, on the Readiness tab, for the demo site frescopa.coffee, marked Example data. A readiness score of 51 out of 100 comes from a test by Muse with 5 tasks on November 12, 2026. The score is split into Access 14.4 out of 25, Read 15.5 out of 25, Interact 6.2 out of 25 and Agent test 15 out of 25. A note says Muse completed 2 of 5 tasks in the last test, with a link to 19 high-priority fixes.](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png){align="center"}

*The Readiness tab in Personal Agent Optimization (beta). frescopa.coffee is Adobe's demo site, and the numbers are example data. [View the full-size screenshot](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png).*

To see how ready your own site is for personal agents, run the [free check on sitesoptimizer.live](https://sitesoptimizer.live/). Enter your domain; no sign-in is needed.

## Frequently asked questions {#faq}

### Can you let personal agents in without letting every bot in?

Yes, if your CDN or firewall can check who is asking. Because some agents use an ordinary browser user agent, a rule based on the user agent alone can't single them out. Some agents sign their requests with Web Bot Auth, a signature your CDN can verify. OpenAI, for example, [documents](https://developers.openai.com/commerce/agent-access) that requests from ChatGPT's cloud browser can be signed, and that Akamai, Cloudflare, HUMAN and Vercel verify those signatures automatically. Cloudflare also lets you [manage AI traffic by category](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/): Search, Agent and Training.

### Do you need llms.txt or WebMCP?

Not necessarily. Both are worth testing, but neither is proven yet. [llms.txt](https://llmstxt.org/) is a proposal for a Markdown file that helps agents use a website, and it also suggests offering Markdown versions of your pages. [WebMCP](https://webmachinelearning.github.io/webmcp/) is a draft JavaScript API from a W3C community group that lets a website offer its features to agents as tools they can call. Treat both as experiments: add one, then measure what changes.

## Related documentation {#related-documentation}

* [Get started with AEM Sites Optimizer](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Accessibility issues opportunity](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [OpenAI developer documentation: agent access](https://developers.openai.com/commerce/agent-access)
* [Cloudflare changelog: new options to manage AI traffic](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
* [The llms.txt proposal](https://llmstxt.org/)
* [WebMCP draft specification](https://webmachinelearning.github.io/webmcp/)

## About the author

**Quentin Yacoub**, SEO/GEO specialist

Quentin Yacoub is an SEO and GEO specialist working as a domain expert with the engineering team behind AEM Sites Optimizer.
