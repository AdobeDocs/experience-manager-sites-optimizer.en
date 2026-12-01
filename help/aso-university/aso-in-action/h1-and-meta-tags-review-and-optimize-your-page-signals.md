---
title: 'H1 & Meta Tags: Review and Optimize Your Page Signals'
description: Learn how to review and apply Adobe Sites Optimizer recommendations for H1 headings, title tags, and meta descriptions.
role: User
level: Beginner, Intermediate
doc-type: Feature Video
duration: 421
last-substantial-update: 2026-12-01
jira: KT-23323
hide: true
---
# H1 & Meta Tags: Review and Optimize Your Page Signals

This video explains the role of H1 headings and meta tags, then shows how to review the recommendations Adobe Sites Optimizer makes for them.

## Who is this video for?

* SEO practitioners, marketers, content teams, and website owners using Sites Optimizer
* Anyone who reviews and acts on optimization opportunities

## Video content

In this video, you learn:

* The role of H1 headings, title tags, and meta descriptions
* How Adobe Sites Optimizer selects pages and keywords for recommendations
* How to review, edit, or skip a recommendation, and what happens when you apply it

>[!VIDEO](https://video.tv.adobe.com/v/3508901/?learn=on){transcript=true}

## Review H1 and meta tag recommendations in Adobe Sites Optimizer

The **H1 & Meta Tags** opportunity in Adobe Sites Optimizer suggests improvements to a page's main heading, title tag and meta description. It brings together keyword research, page selection and checks on the proposed wording so you can review recommendations rather than draft every change from scratch. You decide which changes to edit or approve. Updating the content source and publishing the live page are separate steps.

This article follows the workflow demonstrated in the video above.

### Key takeaways

- H1s, title tags and meta descriptions communicate page context in different places.
- Recommendations are assessed separately for each tag. A page does not necessarily need all three rewritten.
- **Mark as deployed** records work completed elsewhere in the demonstrated interface. It does not apply a recommendation.

### How do H1s, title tags and meta descriptions differ?

An H1 introduces the page to visitors, a title tag identifies it in the browser and can influence its search-result title, and a meta description summarizes its content.

| Element | Where it appears | What it communicates |
|---|---|---|
| H1 | The main visible heading on the page | The page's primary subject for someone reading it |
| Title tag | The browser tab; it can also influence a search-result title link | A concise description of the page |
| Meta description | Page metadata; a search engine may use it as the result's snippet | A summary that helps someone assess whether the page answers their search |

These elements should accurately describe the same page, but they do not have to use identical wording. A useful recommendation includes the relevant primary keyword naturally without changing the meaning of the content.

Search engines do not always display the authored title or description. Google generates title links from multiple sources, and its snippets primarily come from page content. A meta description may be used when it provides a suitable summary for the query.

### What should you check before using the opportunity?

Confirm that the opportunity is available for your site and that you meet its current eligibility requirements. The video describes a phased rollout with site-level requirements. Check the current page-count and business-type requirements for your site before proceeding.

Eligibility and source connectivity are separate considerations. An eligible site also needs a supported content-source connection and the necessary permissions to apply recommendations. What can be updated depends on that connection and the page's source configuration.

Within an eligible site, the lesson describes recommendations for three page intents:

- **Conversion:** Pages that help someone take an action, such as requesting a demo or signing up.
- **Commercial:** Pages that help someone compare or evaluate options.
- **Informational:** Pages that explain a topic or answer a question, such as guides and how-to articles.

Navigational pages are not included in the candidate set described in the video. An eligible intent does not guarantee a recommendation: the page still needs a relevant keyword match and must pass the other selection checks.

### What does the H1 & Meta Tags opportunity check?

The checks described in the lesson look for missing or empty tags, missing primary keyword concepts, length issues and more than one H1 on a page. Proposed wording is also checked against the page's facts, names, language and brand guidance.

The goal is not to insert a keyword wherever possible. The recommendation should describe what the page actually offers, with the keyword concept included in a natural way. Product names and claims should remain accurate.

Recommendations are evaluated per tag. You might receive a new title while the H1 stays unchanged, or a suggestion may be revised or held back if it does not pass the checks.

Finding multiple H1s does not mean that accepting a heading recommendation will remove the extra headings. Review the page's heading structure separately rather than assuming a text replacement resolves every heading issue.

### How are pages and keywords matched?

The lesson explains how Adobe Sites Optimizer uses search and keyword data from Semrush to help match relevant keyword groups to suitable pages. A keyword group brings together searches that appear to share an intent. Overlap among the pages ranking for those searches is one signal used to identify that relationship.

For each relevant group, the system selects a best-fit eligible page. This helps avoid having several pages compete for the same search intent. If there is not enough information to make a suitable match, a recommendation can be deferred.

Page conditions can also affect selection. The video identifies page errors, noindex directives that ask search engines not to index a page, robots restrictions on crawling, and redirects outside the intended scope as possible blockers. A mismatch with the page's declared preferred URL (its canonical URL), or a redirect within scope, may instead be flagged for review.

The result is a set of recommendations to assess, not an instruction to rewrite the whole website. Search data and automated checks support your review; they do not replace your knowledge of the page.

### How do you review a recommendation in Adobe Sites Optimizer?

Start by comparing the proposed wording with the existing tag and the actual page content.

The walkthrough uses Frescopa Coffee with prepared example data. Autofix and deployment results are locally simulated for the demonstration; they do not represent changes to a real content source or publication. The labels below follow the interface shown in that video.

1. **Find the recommendations you are reviewing.** The **Current**, **Skipped** and **Deployed** tabs help track recommendations and work already handled.
2. **Compare Existing and Recommendation.** Check that the proposed text reflects the page's subject, products and claims. A keyword match is useful only when it fits the content.
3. **Open View AI rationale.** Read the explanation alongside the page itself. The rationale supports the decision; it is not a substitute for checking the facts.
4. **Edit or skip as needed.** Use the pencil control to adjust the wording, or skip a recommendation you do not want to use.
5. **Choose the appropriate completion action.** Use **Mark as deployed** only to record a change completed elsewhere. To apply approved rows through a supported connection, the demonstrated workflow uses **Deploy to author**.

Not every proposed change needs to be accepted. Keep a tag unchanged when its existing wording is appropriate, and check any source field shared by the H1 and title before applying a replacement.

### What happens after you apply an approved recommendation?

In the source-update workflow explained in the video, supported, connected Adobe Experience Manager (AEM) as a Cloud Service sites can update the H1, title and meta description. For Edge Delivery Services sites with a supported Google Docs source, the described update changes the title and description in the document's **Metadata** block, not the H1.

Confirm the supported behavior for your own connection before applying changes. The deployment action is not a guarantee that every selected tag or row was successfully updated.

After applying approved recommendations:

1. **Review each result.** Identify which updates succeeded and which still need attention.
2. **Check the content source.** Confirm that the approved text reached the intended fields, including any shared H1 and title field.
3. **Preview the page.** Review the heading and metadata in the context of the page before publication.
4. **Publish through your normal workflow.** Deploying to the source does not publish the live page.
5. **Verify the live page.** Confirm that the intended changes are present after publication.

Clear headings, titles and descriptions can make a page's subject easier to understand and help someone assess its relevance. They do not guarantee higher rankings, more traffic or clicks. Keep the final wording grounded in the content and publish only the changes you have reviewed.

### Related documentation

- [Get started with Adobe Sites Optimizer](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/basics)
- [Invalid or missing metadata opportunity](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/invalid-or-missing-metadata)
- [How Google generates title links](https://developers.google.com/search/docs/appearance/title-link)
- [How Google generates search snippets](https://developers.google.com/search/docs/appearance/snippet)
