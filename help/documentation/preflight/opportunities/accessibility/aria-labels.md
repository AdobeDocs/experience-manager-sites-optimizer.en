---
title: Preflight ARIA Labels Audit
description: Learn about the ARIA labels audit in Preflight for AEM Sites Optimizer.
badgePreflightAccessibility: label="Preflight - Accessibility" type="Caution" url="../accessibility.md" tooltip="Preflight - Accessibility"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - ARIA labels audit

The **ARIA labels** audit identifies elements that assistive technologies can't identify or announce correctly: controls and links without an accessible name, form fields without a label, invalid ARIA markup, and lists that aren't structured correctly.

## Why it matters

Screen readers and other assistive technologies announce each element by its name, role, and state. A button that shows only an icon, a link without text, or a form field without a label is announced as just "button", "link", or "edit text", so people can't tell what it does. Invalid ARIA markup can be worse than none: it can announce the wrong role, or hide content from assistive technologies altogether. Correct names and structure let everyone understand and operate the page.

## What the audit checks

The audit reports an opportunity for each of the following kinds of problems:

* **Missing accessible names:** buttons, links, image buttons, select lists, `<summary>` elements, frames, `<object>` elements, image map areas, and ARIA widgets such as tabs, tooltips, toggles, meters, and progress bars that have no name assistive technologies can announce.
* **Form fields:** fields without a label, and `autocomplete` values that aren't valid.
* **Invalid ARIA markup:** roles that don't exist or are deprecated; attributes that are misspelled, have invalid values, aren't allowed for the element or its role, or are missing when the role requires them; and roles used without the parent or child roles they require.
* **Content hidden from assistive technologies:** `aria-hidden="true"` on the page body, and hidden elements that can still receive keyboard focus.
* **List and control structure:** lists (`<ul>`, `<ol>`, and `<dl>`) that contain elements they shouldn't, list items outside a list, and interactive controls nested inside other interactive controls.

The audit covers the following WCAG success criteria: 1.1.1 Non-text Content; 1.3.1 Info and Relationships; 1.3.5 Identify Input Purpose; 2.4.4 Link Purpose (In Context); 4.1.2 Name, Role, Value.

## How the page is checked

* The audit checks the page as it renders without the editor, in a desktop-size browser window (1920 × 1080 pixels).
* The whole page is checked, including content from the page template, such as the header, navigation, and footer, and content that scripts add to the page, such as a cookie banner.
* Content inside frames (`<iframe>`), such as embedded videos, forms, and maps, isn't checked.

## Suggestions

Each opportunity includes a **Description** of the issue, the related **WCAG Rule**, which links to the W3C explanation of the success criterion, and its **WCAG Level**. Below them, a list such as **Fix any of the following** explains what to change. The ARIA labels audit doesn't generate AI suggestions.

## If a flagged element looks correct to you

If an opportunity doesn't match what you expect, one of the following is usually the reason:

* **The element is part of your page template or a shared component.** Elements in the header, navigation, and footer are checked along with your content. Fixing the template or component resolves the issue on every page that uses it.
* **The element comes from a third-party script.** Cookie banners and other content that scripts add to the page are checked too, unless it's inside a frame. Fix them in the tool's configuration, or contact its vendor.
* **The name is shown visually but isn't available to assistive technologies.** An icon, an icon font, or text in a CSS background image doesn't give an element a name. Add text that assistive technologies can read, such as an accessibility label.

## Known limitations

* **Automated checks only:** the audit finds issues that can be detected automatically. A page with no opportunities isn't necessarily fully accessible, so test the page manually as well, for example with a keyboard and a screen reader.
* **Name quality:** the audit checks that an element has a name, not that the name is meaningful. A button named "Click here" isn't reported. Review names manually.
* **Checks that need review:** some issues can only be confirmed by a person, and Preflight doesn't currently report them: form fields with more than one label, IDs used by ARIA attributes and labels that aren't unique, frames with the same title, and `aria-braille` attributes without a non-braille equivalent.
* **Frames:** content inside frames (`<iframe>`) isn't checked.
* **Universal Editor highlighting:** highlighting is not yet supported for this audit. Use the element's text or CSS selector to locate it.

## How to resolve

1. In the results dashboard, expand **Accessibility** and select **ARIA labels** to review its opportunities.
1. Review the description, the WCAG rule, and the list of what to fix. Use the instance navigator to step through each affected element.
1. Locate the element with **Highlight on page**, or with the text or CSS selector shown in the **Element** section.
1. Update the page content, component, or template responsible for the issue:
    * **Missing accessible name:** add visible text, or an accessible name such as the component's accessibility label, `aria-label`, or `aria-labelledby`. The name should describe what the control does or where the link goes.
    * **Form field:** associate the field with one visible `<label>`, and use a valid `autocomplete` value.
    * **Invalid ARIA:** correct or remove the role or attribute. Native HTML elements, such as `<button>` and `<nav>`, often need no ARIA at all.
    * **Hidden focusable content:** remove `aria-hidden="true"`, or make the hidden elements unfocusable.
    * **Structure:** keep only list items directly inside lists, place list items inside a list, and don't nest interactive controls.
1. Run **Reanalyze** to check the page again after making changes.

How **Highlight on page** works depends on where you run Preflight:

* **Edge Delivery Services:** when Preflight can find the element on the page, it scrolls to the element and outlines it.
* **AEM Sites Page Editor and Adobe Managed Services (AMS):** when Preflight can find the element on the page, it scrolls to the element and outlines it. Highlighting requires **Edit mode**.
* **Universal Editor:** highlighting is not yet supported for this audit. Use the text or CSS selector in the **Element** section to find the element.

For more information, see [Highlight on page](../../audit-results.md#highlight-on-page).

To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md).
