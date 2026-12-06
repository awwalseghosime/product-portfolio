---
title: "City of Winnipeg: Permits Online 2.0"
order: 1
role: Business Analyst
organization: "City of Winnipeg, Innovation and Technology Department"
period: "Oct 2025 to 2026"
stack: "AMANDA (case management), Permits Online portal, Azure DevOps"
summary: "Moved about 50 permit types online and ran Development and Building permits in parallel, with live status and weekly published processing times."
sources:
  - title: "City of Winnipeg: Permits Online improvements (April 15, 2026)"
    url: "https://www.winnipeg.ca/news/2026-04-15-permits-online-improvements-continue-make-process-easier-more-efficient"
  - title: "City of Winnipeg: Development applications online (November 18, 2025)"
    url: "https://www.winnipeg.ca/news/2025-11-18-city-continues-improve-permit-services"
  - title: "City of Winnipeg: Synced development and building reviews (October 30, 2025)"
    url: "https://www.winnipeg.ca/news/2025-10-30-city-rolls-out-improvements-its-permit-services"
  - title: "City of Winnipeg: Improved Permits Online portal (June 23, 2025)"
    url: "https://www.winnipeg.ca/news/2025-06-23-city-winnipeg-continues-improve-online-permits-system"
  - title: "City of Winnipeg: Permits Online third phase (December 9, 2024)"
    url: "https://www.winnipeg.ca/news/2024-12-09-city-winnipeg-continues-expand-online-options-permit-applications"
  - title: "City of Winnipeg: Permits Online first phase (April 15, 2024)"
    url: "https://www.winnipeg.ca/news/2024-04-15-city-winnipeg-expands-online-options-permit-customers"
  - title: "City of Winnipeg: Building permit processing times"
    url: "https://www.winnipeg.ca/building-development/building-renovating/building-trade-permits/permit-processing-times"
---

## Context

Winnipeg secured $122.4M through the federal Housing Accelerator Fund, with each instalment tied to delivery targets. Faster permitting was one of the core reforms.

The City delivered Permits Online in phases. Residential building permits and save-and-return applications came first in April 2024, trade permits followed in mid-2024, and commercial and sign permits arrived in December 2024. A redesigned portal that is mobile-friendly and accessible launched in June 2025. During my engagement the City released synced development and building reviews (October 2025), online development applications (November 2025) and five more application types (April 2026), which brought the total to about 50.

## The problem

Applicants submitted six printed copies, and a Building Permit could not start until the Development Permit was fully approved. Files moved by hand between departments with no visibility into status.

## The solution

Permits Online 2.0 moved about 50 permit types online, ran Development and Building permits in parallel, and fed live AMANDA data to a public portal with weekly published processing times.

## My role

- Ran end-to-end validation and integration testing between the portal and AMANDA across the Building Permit, Development Application, and licensing exam modules.
- Documented and escalated accessibility and UX issues against WCAG 2.1 AA under the Accessibility for Manitobans Act.
- Standardized data labels and entries across the interface, replacing abbreviations with full descriptive terms.
- Built reusable test cases and validation documentation, and managed the post-go-live enhancement tracker in Azure DevOps.

## My UI/UX contribution

<p class="subhead">From my project notes</p>

- Documented and escalated accessibility and UX issues against WCAG 2.1 AA under the Accessibility for Manitobans Act.
- Standardized data labels and entries across the interface, replacing abbreviations with full descriptive terms.

<p class="subhead">What this work involved</p>

- <span class="confirm">A WCAG 2.1 AA review normally covers keyboard-only navigation, screen reader labels, colour contrast, clear form labels, helpful error messages and a logical focus order. I would list here the areas I tested.</span>
- <span class="confirm">Each accessibility or UX issue was written up with the page, the expected behaviour, the WCAG criterion it failed and a severity, then escalated and tracked in Azure DevOps.</span>
- <span class="confirm">Replacing internal abbreviations with full terms means a first-time homeowner does not need to know a permit code to complete a form, and a screen reader reads each label in plain language.</span>

## The decisions I made

- Validated each permit module end to end instead of screen by screen, so that a record was checked from the portal through to AMANDA. <span class="confirm">The reason: an application passes through both systems, and a fault in either one breaks the experience.</span>
- Treated accessibility under the Accessibility for Manitobans Act as a quality issue to raise before and after go-live, not as a later clean-up. <span class="confirm">Confirm the timing.</span>
- Standardized data labels across the interface, replacing abbreviations with full descriptive terms.
- Wrote reusable test cases and validation documents. <span class="confirm">The reason: new permit types kept arriving, so each release could reuse the same checks.</span>
- Kept a post-go-live enhancement tracker in Azure DevOps so that improvement requests had one home.

## The challenges

- <span class="confirm">Two systems had to agree. The public portal and AMANDA hold the same application, so any mismatch in a field, a status or a fee showed up for the applicant.</span>
- <span class="confirm">Running Development and Building permits in parallel changed a long-standing rule, since a Building Permit used to wait for an approved Development Permit. Testing had to prove both permit types moved correctly side by side.</span>
- <span class="confirm">New permit types were released in waves, which raised the risk that a new release would break an earlier one.</span>
- The users ranged from permit technicians to developers and homeowners, so the same screens had to work for experts and first-time applicants.

## The outcomes

- City-reported outcomes of the wider program: 9,716 net new housing units over two years and 50+ permit types online.
- Gave permit technicians, developers, and homeowners a verified, error-free submit, track, and pay experience.
- The City now publishes permit processing times for the public, showing the average number of business days to confirm a complete application and to reach a decision.

## Screenshots

<p class="review-only">No screenshots yet. Only public portal pages should be shown. Nothing from AMANDA or internal City documents should be published. Tell me which pages you want, and I will add them.</p>
