---
title: Preflight Internal Links Audit
description: Learn about the Internal Links audit in Preflight for AEM Sites Optimizer.
badgePreflightSEO: label="Preflight - SEO" type="Caution" url="../seo.md" tooltip="Preflight - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Internal Links audit

The **Internal Links** audit reviews the links on your page that point back to your own site. The audit checks each internal link from the page you are editing and flags the ones that are broken, insecure, or pointed somewhere a visitor cannot follow.

## Why it matters

A broken internal link is a dead end for the reader and a wasted crawl for a search engine, which passes no value on to the page it was meant to reach. Internal links are also the easiest kind to break by accident: a page gets moved or renamed, and every link to it silently stops working. Because the links are all on your own site, they are also the ones you can fix yourself.

## What the audit checks

The audit reports an opportunity for each internal link that has one of the following problems:

* **Broken link:** the link returns `Status 404`, `Status 405`, or `Status 410`, or it redirects in a loop or more than 20 times. A link that reaches one of these errors after a redirect is reported the same way.
* **Insecure link:** the link uses `http://` instead of `https://`. When the secure version of the same URL works, Preflight offers it as the suggestion.
* **Editor URL:** the link points at an AEM editor URL instead of the content page. The link works for you while you are authoring, which is what makes it easy to miss, but every visitor lands on the authoring interface. Preflight suggests the content URL.
* **Missing fragment:** the link points at an anchor, such as `#pricing`, that the target page does not have. The page still opens, but the reader arrives at the top of it instead of the section you meant, so it is less serious than a broken link. If the page has the same anchor capitalized differently, Preflight suggests the corrected anchor. If the target page itself is broken, it is reported as a **Broken link** instead.
* **Unverified link:** Preflight cannot tell whether the link works, so it asks you to check the link yourself rather than reporting it as broken. This happens when:
  * The check times out or hits a network error.
  * The link asks you to sign in: it returns `Status 401`, or redirects to the sign-in page.
  * The link returns `Status 403` (you may not have access to the page), `Status 429` (too many requests), or a server error, such as `Status 500` or `Status 503`.
  * The audit runs out of time before it finishes checking the link.
  * Preflight does not request the link because it is not safe to, for example a link to an AEM system path such as `/libs`.

A link that resolves successfully is not flagged, even when it has multiple redirects on the way. Neither is a link that redirects to a different site, because it is no longer an internal link.

## Which links are checked

A link is internal when its host is the host of the page you are editing. The host is the domain name plus any non-standard port. Links to any other host, including a subdomain of your site, are external. The [External Links](./external-links.md) audit checks them instead.

When you edit a page on an author instance, a link with a full URL to your published site, such as `https://www.example.com/en/page.html`, has a different host. The External Links audit checks it.

The audit skips two kinds of links:

* Site navigation links, unless you include them. See [Include site navigation links](#include-site-navigation-links).
* Links that match an entry in **URLs to ignore**. See [Ignore specific URLs](#ignore-specific-urls).

## How the links are checked

The audit checks links from your authoring session, so it sees them the way you are signed in to see them. A page that exists only on the author instance resolves correctly instead of looking broken. Because the site is running and you are signed in, an error such as `Status 404` points to a problem with the linked page.

Links to the page you are editing, including links to a section of the same page, are checked against the page as Preflight captured it. Preflight does not load the page again. On a Universal Editor site, a link to the page that has an entry in the redirects sheet follows that redirect instead.

Links that AEM's link checker has already marked as invalid are included in the audit, even though the editor removes the clickable link from the page. They are then rechecked rather than taken on trust, so a link that has since started working is not reported.

Each link gets up to 30 seconds. A check that times out is not retried. A check that hits a network error or a server error is retried once. A link that works on the retry is not reported.

One link that Preflight cannot check does not stop the audit. Preflight reports that link as unverified and checks the rest. The audit cannot be completed when your sign-in session is no longer valid, for example when every link that the author instance answered asked you to sign in. See [Audits that could not be completed](../../audit-results.md#audits-that-could-not-be-completed).

On a slow site, the audit can take several minutes. If the audit runs out of time, the links that it already checked keep their results. The links that it did not finish checking are reported as unverified, not as passing.

One opportunity is reported for every place a link appears, so a bad link used in three spots gives you three instances to fix, each highlighting its own spot on the page. When one of those spots has more than one problem, Preflight shows them together on one card.

## Include site navigation links

By default, the Internal Links audit skips site navigation links. These links are neither checked nor reported. A link in the page body is still checked even if the same URL also appears in a menu.

A link counts as navigation if the link itself or any ancestor is a `<nav>` element or has a `role="navigation"` attribute.

To include navigation links in the next audit run:

1. Before starting an audit or after a run finishes, open **Options** (the sliders icon) in the Preflight header. If the sliders icon is not visible, open **More actions** (**...**) and select **Options**.
1. Select **Show site navigation links**.
1. Select **Analyze page** to start a run, or **Reanalyze** if results are already displayed.

![The Preflight Options menu with the Show site navigation links option](./assets/internal-links/options-menu.png){align="center"}

**Show site navigation links** controls which links the audit checks, not just which results it displays.

Changing the setting does not start an audit or change the results already on screen. When those results used a different setting, a dot appears on **Reanalyze**, with the label **Reanalyze to apply new settings**. Run the audits again to apply the change, or restore the previous setting to clear the dot.

Preflight saves the setting in your browser and retains it after you sign out. Tabs on the same site share the setting. To skip navigation links again, clear **Show site navigation links** before the next run.

The setting is not available while audits are running.

## Ignore specific URLs

Some links work, but the audit reports them anyway. For example, a link with a fragment that JavaScript handles, such as a route in a single-page app, can be reported as a **Missing fragment**. To stop reporting these links, add them to **URLs to ignore** in the [Preflight audit settings](../../audit-settings.md#internal-links-urls-to-ignore). The audit does not check, count, or report a link that matches an entry.

You can set **URLs to ignore** for one site, or for your whole organization if you have permission. In short:

* Enter the path that the page links to. On an AEM site, that is the content path, for example `/content/site/en/page.html`. On a Universal Editor site with Edge Delivery Services, it is the site path, for example `/en/page`.
* Matching is exact and case-sensitive. Wildcards are not supported.
* The query string and the trailing slash are ignored.
* An entry without a fragment ignores every link to that page. An entry with a fragment, such as `/page#pricing`, ignores only links with exactly that fragment.

The Internal Links audit checks only links to the host of the page you are editing. To stop checking links to another site, add its domain to **Domains to ignore** for the [External Links](./external-links.md) audit instead.

For all the rules, see [Internal Links: URLs to ignore](../../audit-settings.md#internal-links-urls-to-ignore). The settings apply to the next Preflight run.

To open these settings from Preflight, select **Internal Links settings** (the gear icon) at the end of the audit title on the detail page. They open in a new browser tab.

## Filter the results

On the detail page, use the filter beside the **Instances** heading to show only some of the opportunities:

| Filter | Opportunities shown |
|---|---|
| **All** (default) | Every opportunity |
| **Broken** | Broken links and editor URLs |
| **Needs verification** | Insecure links, missing fragments, and unverified links |

An insecure `http://` link whose `https://` version is broken has two opportunities on the same card. **Broken** shows only the broken-link opportunity, and **Needs verification** shows only the insecure-link opportunity. For more information, see [Filter instances](../../audit-results.md#filter-instances).

## Where the audit runs

The audit runs in the AEM Sites Page Editor, in the Universal Editor, in Adobe Managed Services (AMS), and in document-based authoring through the Sidekick.

## How to resolve

When the audit finds opportunities, each one describes the problem and the recommended change, and identifies the link involved. Use **Highlight on page** to jump to the link in your content, and use the **Current URL** section to copy the URL or open it in a new tab so you can confirm the problem for yourself. To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md).
