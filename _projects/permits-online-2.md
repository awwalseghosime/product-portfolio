---
title: "City of Winnipeg: Permits Online 2.0"
order: 1
role: Business Analyst
organization: "City of Winnipeg, Innovation and Technology Department"
period: "Oct 2025 to Apr 2026"
stack: "AMANDA (case management), Permits Online portal, Azure DevOps"
summary: "Validated the move of about 50 permit types online, where Development and Building permit reviews now run in parallel and processing times are published."
links:
  - label: Permits Online portal
    url: "https://permitsonline.winnipeg.ca/"
  - label: Building and trade permits info
    url: "https://www.winnipeg.ca/building-development/building-renovating/building-trade-permits"
sources:
  - title: "City of Winnipeg: Housing Accelerator Fund"
    url: "https://www.winnipeg.ca/building-development/housing/housing-accelerator-fund"
  - title: "City of Winnipeg: Additional $4 million for homebuilding (May 13, 2026)"
    url: "https://www.winnipeg.ca/news/2026-05-13-winnipeg-secures-additional-4-million-accelerate-homebuilding-while-meeting-all-housing-targets"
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
  - title: "City of Winnipeg: Development permit processing times"
    url: "https://www.winnipeg.ca/building-development/building-renovating/permit-processing-times/development-permits"
---

## Context

Winnipeg secured $122.4M through the federal Housing Accelerator Fund, with each instalment tied to delivery targets. Faster permitting was one of the core reforms.

The City delivered Permits Online in phases. Residential building permits and save-and-return applications came first in April 2024, trade permits followed in mid-2024, and commercial and sign permits arrived in December 2024. A redesigned portal that is mobile-friendly and accessible launched in June 2025. During my engagement the City released synced development and building reviews (October 2025), online development applications (November 2025) and five more application types (April 2026), which brought the total to about 50.

## The problem

Before the change, an applicant needed an approved Development Permit before a Building Permit could begin on the same project. Many permit types also had no online option, so applicants could not apply, pay or follow progress in one place.

## The solution

Permits Online 2.0 moved about 50 permit types online and let Development and Building permit reviews run in parallel. It showed live case data from AMANDA in a public portal, and the City published average processing times for the public.

## My role

- Validated Permit 2.0 against AMANDA across the Building Permit, Development Application, and City Licensing and Inspection Certification Exam modules, giving developers reproducible results.
- Compared implemented behaviour with business rules and acceptance criteria, coordinated clarifications, and supported defect triage and retesting.
- Assessed usability and accessibility against compliance standards, replacing abbreviations with full terms to improve readability and data accuracy.
- Created validation records and testing procedures, and managed the Post-Go-Live Enhancements sheet, validating closed items in Azure DevOps.

## My UI/UX contribution

<p class="subhead">From my project notes and resume</p>

- Documented and escalated accessibility and UX issues against WCAG 2.1 AA under the Accessibility for Manitobans Act.
- Standardized data labels and entries across the interface, replacing abbreviations with full descriptive terms.

<p class="subhead">What this work involved</p>

- <span class="confirm">A WCAG 2.1 AA review normally covers keyboard-only navigation, screen reader labels, colour contrast, clear form labels, helpful error messages and a logical focus order. I would list here the areas I tested.</span>
- <span class="confirm">Each accessibility or UX issue was written up with the page, the expected behaviour, the WCAG criterion it failed and a severity, then escalated and tracked in Azure DevOps.</span>
- <span class="confirm">Replacing internal abbreviations with full terms means a first-time homeowner does not need to know a permit code to complete a form, and a screen reader reads each label in plain language.</span>

## The decisions I made

- Validated each permit module end to end instead of screen by screen, so that a record was checked from the portal through to AMANDA. <span class="confirm">The reason: an application passes through both systems, and a fault in either one breaks the experience.</span>
- Raised accessibility under the Accessibility for Manitobans Act as a quality issue, not as a later clean-up. <span class="confirm">Confirm the timing.</span>
- Standardized data labels across the interface, replacing abbreviations with full descriptive terms.
- Wrote reusable validation records and testing procedures. <span class="confirm">The reason: new permit types kept arriving, so each release could reuse the same checks.</span>
- Kept a Post-Go-Live Enhancements sheet so that improvement requests had one home, and validated each closed item in Azure DevOps.

## The challenges

- <span class="confirm">Two systems had to agree. The public portal and AMANDA hold the same application, so any mismatch in a field, a status or a fee showed up for the applicant.</span>
- <span class="confirm">Running Development and Building permits in parallel changed a long-standing rule, since a Building Permit used to wait for an approved Development Permit. Testing had to prove both permit types moved correctly side by side.</span>
- <span class="confirm">New permit types were released in waves, which raised the risk that a new release would break an earlier one.</span>
- The users ranged from permit technicians to developers and homeowners, so the same screens had to work for experts and first-time applicants.

## The outcomes

- The City reported 9,716 net new permitted housing units at its two-year Housing Accelerator Fund reporting deadline on December 4, 2025, against a two-year target of 8,521. This is a program result, not mine alone.
- About 50 permits and applications were available through Permits Online by April 2026.
- The City now publishes average processing times for building permits (updated weekly) and development permits (updated monthly).

## Screenshots

<p class="review-only">No screenshots yet. Only public portal pages should be shown. Nothing from AMANDA or internal City documents should be published. Tell me which pages you want, and I will add them.</p>
