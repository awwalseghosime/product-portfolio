---
title: "FairMoney Business (PayForce)"
order: 3
role: "Product Manager (earlier: Junior Product Manager, POS Hardware)"
organization: "CrowdForce and PayForce, acquired by FairMoney in 2023"
period: "Jul 2020 to Aug 2022"
team: "Product manager; engineering lead"
stack: "C#, Node.js"
tools: "Jira, Figma, Swagger, Postman, Google Workspace"
summary: "A pivot from agency banking to payment collection and inventory management for small businesses, splitting the business into PayForce Shop (payments and inventory on one platform), POS hardware and agency banking. Plus the Terminal Management Portal for the hardware fleet."
links:
  - label: PayForce website
    url: "https://www.payforce.network/"
  - label: Android app
    url: "https://play.google.com/store/apps/details?id=com.payforceapp"
  - label: Terminal Management Portal (Figma)
    url: "https://www.figma.com/design/X6XF8tSQLKPqLoy2acgE5H/CrowdForce-Terminal-Management-Portal"
sources:
  - title: "TechCrunch: FairMoney acquires PayForce (March 14, 2023)"
    url: "https://techcrunch.com/2023/03/14/nigerian-credit-led-fintech-fairmoney-acquires-payforce-in-retail-merchant-banking-play/"
  - title: "TechCabal: Conversation with FairMoney CEO Laurin Hainy (April 2023)"
    url: "https://techcabal.com/2023/04/27/acquiring-payforce-by-fairmoney-hitting-10000-active-merchants-in-a-month-and-building-africas-money-story-a-conversation-with-laurin-hainy-ceo-co-founder-of-fairmoney/"
  - title: "Techloy: FairMoney acquires PayForce to expand financial services for merchants"
    url: "https://techloy.com/fairmoney-acquires-payforce-to-expand-financial-services-for-merchants-in-nigeria"
---

## Context

PayForce was a sub-brand of CrowdForce, a Y Combinator backed company that ran an agency banking network in Nigeria. In March 2023 FairMoney, a credit-led digital bank, acquired PayForce to serve merchants and small businesses. FairMoney reported more than 10,000 active PayForce merchants a month after the deal, and set a goal of 100,000.

## The problem

The agency banking market had become oversaturated, with over 2 million POS devices competing for market share among 150 companies. While this proliferation benefits customers, it creates a challenging environment for companies to differentiate themselves beyond pricing and marketing. By 2022, the market had consolidated, making it increasingly difficult to maintain a competitive edge.

PayForce needed to find a new market segment that was less influenced by flashy marketing, lower pricing or superficial technology changes, and pivot towards more stable, long-term customers. However, this pivot was limited by the company's existing capabilities, technological expertise and market positioning.

## The solution

The solution was a pivot to provide payment collection and banking services to sole proprietors, small and medium-sized enterprises, and artisans who needed reliable payment and business banking. This approach built on PayForce's existing agency banking expertise, which allowed a smooth transition. The business was split into three parts:

- **PayForce Shop** (later FairMoney Business): a payment collection system for retailers and merchants to accept customer payments, with a built-in inventory management system. Because payments and inventory lived on the same platform, reconciliation happened automatically as each payment was made — payment was the trigger for reconciliation, removing the need to manually reconcile sales against inventory in disjointed systems. PayForce Shop also supported managing payments across multiple stores under one business, with role-based permissions for different users (sales staff, office managers, store owners and business owners).
- **POS hardware**: card payment terminals for merchants.
- **Agency banking**: separated out as its own solution, distinct from PayForce Shop.

## My role

- Led stakeholder research through surveys and discussions with field staff and PayForce POS agents to identify pain points and desired features, and led about 40 merchant interviews that found fragmented inventory, sales and payment records and no cross-branch visibility.
- Defined requirements and acceptance criteria for PayForce Shop (later FairMoney Business): inventory tracking, reconciliation and multi-branch role-based access.
- Developed and implemented a hybrid project management approach combining Scrum, Kanban and XP, and served as Scrum Master to manage the product backlog.
- Facilitated sessions to map user value streams, organize use cases and define core features.
- Created the user interface design and experience flows, including the CrowdForce Terminal Management Portal.
- Partnered with engineering to select the technology stack and system architecture.
- Led quality assurance by developing and executing test cases for APIs, endpoints, user stories and performance testing.
- Managed alpha and beta testing phases, gathering user feedback on experience, functionality and performance to drive product iterations.
- Designed and executed the product launch strategy.
- Owned the PayForce POS Android application backlog, working with engineering and QA on performance testing and transaction issues for 100K+ agents and 5M+ users.

## My UI/UX contribution

<p class="subhead">From my project notes</p>

- Partnered with designers on wireframes and ran walkthroughs with engineering for PayForce Shop.
- Created the user interface design and experience flows, including the [CrowdForce Terminal Management Portal](https://www.figma.com/design/X6XF8tSQLKPqLoy2acgE5H/CrowdForce-Terminal-Management-Portal).
- Facilitated sessions to map user value streams, organize use cases and define core features.
- Led stakeholder research through surveys and discussions with field staff and PayForce POS agents to identify pain points and desired features, and led about 40 merchant interviews that found fragmented inventory, sales and payment records and no cross-branch visibility.
- Defined requirements and acceptance criteria for PayForce Shop (later FairMoney Business): inventory tracking, reconciliation and multi-branch role-based access.
- Managed alpha and beta testing phases, gathering user feedback on experience, functionality and performance to drive product iterations.

<p class="subhead">What this work involved</p>

- The Terminal Management Portal is an in-house platform for the POS hardware fleet, covering inventory, maintenance, performance monitoring and remote software updates. It replaced Excel records and engineer-run SQL pulls, which I had analyzed to define the requirements. I built it while working as Product Owner for POS hardware (July 2020 to February 2021). <span class="confirm">I would describe its main screens here, for example the terminal list, a terminal detail view and the update view.</span>
- <span class="confirm">Research with field staff and POS agents gave the pain points. The value stream sessions turned those pain points into use cases, and the use cases became the screens and flows.</span>
- <span class="confirm">Alpha and beta users tested the desktop POS software, the hardware and the banking app. Their feedback on experience went back into the design before the wider launch.</span>

## The decisions I made

- Pivoted from agency banking to sole proprietors, small businesses and artisans, because they offer more stable, long-term customers than a price-driven agent market.
- Split the business into three parts: PayForce Shop (the payment and inventory platform), POS hardware, and agency banking as a separate solution. PayForce Shop became FairMoney Business after the acquisition.
- Combined Scrum, Kanban and XP, and acted as Scrum Master for the backlog. <span class="confirm">The reason: the work mixed planned releases with fast fixes.</span>
- Mapped user value streams before choosing core features. <span class="confirm">The reason: features followed the way a merchant earns, pays and saves.</span>
- Chose the technology stack (C# and Node.js) together with engineering.
- Ran alpha and beta phases before the full launch, and wrote the launch strategy.

## The challenges

- PayForce had to move into a new market while limited by its existing capabilities, technology skills and market position.
- <span class="confirm">Three products had to feel like one. A merchant who takes a card payment, checks inventory and moves money should not meet three different experiences.</span>
- <span class="confirm">Hardware raises the cost of a mistake, because a faulty terminal cannot be patched as quickly as an app.</span>
- <span class="confirm">Merchants handle real money every day, so trust, reliability and testing of APIs and performance were not optional.</span>

## The outcomes

- Owned the backlog of the PayForce POS Android application used by 100K+ agents and 5M+ end users.
- Moved a fleet that was managed in spreadsheets and ad hoc database pulls onto one portal for inventory, maintenance, monitoring and remote updates.
- PayForce was acquired by FairMoney in March 2023, and FairMoney reported more than 10,000 active PayForce merchants a month later.

## Screenshots

<p class="review-only">No screenshots yet. The Figma Terminal Management Portal file is linked above. Pick the frames you want to show and I will add them. The Notion banner image is also available.</p>
