---
title: "HadiFinance"
order: 2
role: "Co-Founder and Head of Product"
organization: HadiFinance
period: "Sep 2022 to Dec 2024"
team: "Startup CEO and product owner; engineering lead"
stack: "Python, React Native"
tools: "Figma, Slack, Jira, Swagger, Postman"
summary: "A B2B Android platform that lets distributors and wholesalers offer structured inventory credit to retailers without draining their own liquidity. Retailers apply, receive goods on credit and repay after selling."
links:
  - label: HadiFinance website
    url: "https://www.hadifinance.com/"
  - label: Android app
    url: "https://play.google.com/store/apps/details?id=com.hadifinance.hadifinanceapp"
  - label: Process board (Figma)
    url: "https://www.figma.com/board/ClnTepKxjF04gEZZb9Qerd/Hadi-Process"
sources:
  - title: "ThisDay: Hadi Finance boosts financial inclusion in informal markets (February 2023)"
    url: "https://www.thisdaylive.com/2023/02/15/hadi-finance-boosts-financial-inclusion-in-informal-markets/"
  - title: "The Guardian Nigeria: Hadi Finance boosts financial inclusion in informal markets"
    url: "https://guardian.ng/saturday-magazine/brand-intelligence/hadi-finance-boosts-financial-inclusion-in-informal-markets/"
  - title: "TechCabal: How Hadi Finance is building trust (October 2025)"
    url: "https://techcabal.com/2025/10/25/how-hadi-finance-is-building-trust-day-1-1000/"
  - title: "Google Play: HadiFinance"
    url: "https://play.google.com/store/apps/details?id=com.hadifinance.hadifinanceapp"
  - title: "CB Insights: Hadi Finance company profile"
    url: "https://www.cbinsights.com/company/hadi-finance"
---

## Context

Hadi Finance was founded in 2022 and is based in Abuja, Nigeria. Press coverage describes it as a B2B platform that connects informal retailers with manufacturers and distributors, and adds financial services such as credit and insurance. Its inventory financing product lets a retailer restock in larger amounts through credit that a distributor facilitates.

## The problem

In emerging markets, small and mid-sized retailers struggle to finance inventory purchases, a challenge worsened during economic downturns. Many lack access to working capital, limiting their ability to stock products at scale, stunting growth and threatening long-term sustainability.

Distributors and wholesalers, attempting to bridge this gap by offering credit, often face their own financial strain. Extending loans from their operating capital exposes them to significant risk, disrupts other business operations and threatens customer relationships, all without a sustainable credit framework. Without intervention, this cycle threatens to choke both retail expansion and supply chain health.

## The solution

HadiFinance is a B2B Android platform that enables distributors and wholesalers to offer structured credit to retailers without compromising their own liquidity. The process works as follows: a retailer applies for credit, we process the credit application, and when it is approved, the distributor the retailer wants to buy from is notified. The distributor then delivers the goods, we make payment to the distributor, and the retailer repays us after selling and earning from the goods. Retailers can scale inventory with confidence, while distributors gain a reliable, risk-managed way to retain and grow their customer base.

## My role

I led the end-to-end lifecycle of HadiFinance from concept to launch, driving product vision, user experience and delivery across cross-functional teams.

- **Agile delivery:** designed a hybrid agile framework (Scrum, Kanban and XP); managed the roadmap, backlog and team velocity.
- **User research:** led monthly interviews with about 30 retailers and 3 manufacturers, read against usage data, to define user needs, personas and use cases. This work led the move from a B2B marketplace to inventory financing.
- **UX and architecture:** created wireframes, mapped user flows and collaborated on scalable system architecture.
- **Quality and testing:** led API and feature testing (Postman and manual), coordinated alpha testing and iterated based on live user feedback.
- **Launch and feedback:** managed the go-to-market rollout, onboarding and post-launch feedback loops to guide iterations. The lending workflows, with Duplo-funded payments, launched in two markets.
- **Documentation:** authored the MVP spec, technical documentation and end-user guide to align stakeholders and speed up handoffs.
- **Team building:** established the product and technology function, recruiting engineers, DevOps specialists, designers and product owners to deliver two products.

## My UI/UX contribution

<p class="subhead">From my project notes</p>

- Led monthly interviews with about 30 retailers and 3 manufacturers, read against usage data, to define user needs, personas and use cases.
- Created wireframes, mapped user flows and collaborated on scalable system architecture. The flows and process are kept on a [Figma process board](https://www.figma.com/board/ClnTepKxjF04gEZZb9Qerd/Hadi-Process).
- Built dynamic reminders and in-app nudges around actual user behaviour and communication preferences.
- Authored the end-user guide and managed onboarding and post-launch feedback loops.

<p class="subhead">What this work involved</p>

- The product serves two kinds of user with different jobs. A retailer applies for credit, receives goods and repays after selling. A distributor is notified of an approved application, delivers the goods and receives payment from us. Each had a separate persona and a separate flow.
- The flows were built for retailers working in busy environments. The language used in the interface was kept plain, the process flows to complete a task were kept short with few steps, and the application was developed primarily for Android.
- Interview findings fed straight into the wireframes, so each screen traces back to something a retailer or distributor said.

## The decisions I made

- Used a hybrid agile framework (Scrum, Kanban and XP) and managed the roadmap, backlog and team velocity. The engineering team was small and needed to work fast and flexibly, responding to review points from customers while also taking the executive team's input into consideration on those changes.
- Moved from a B2B marketplace to inventory financing after monthly interviews with retailers and manufacturers, read against usage data.
- Built a behaviour-aware credit scoring engine around informal retail finance patterns. Informal retailers rarely have formal credit histories, so behavioral patterning — understanding basket sizes and repayment timelines — was a better signal than traditional credit scores.
- Used dynamic reminders and in-app nudges, designed around how each user actually communicates, to support repayment.
- Wrote an MVP spec first, so that stakeholders and the engineers shared one scope.
- Chose an Android-first platform. Android is the dominant phone platform for small retailers in Nigeria.

## The challenges

- Two sides had to join before the product worked. We had to prove to distributors that our credit models could be trusted to score retailers correctly, so distributors were not oversupplying a retailer for what they could not pay back.
- Internally, we had to trust our own credit scoring decision-making, because there is historically a low repayment rate among borrowers in this market. We had to refine the algorithm enough to trust its decisions on who to give credit to and what the basket size should be.
- There is little formal, organized credit information on individuals in this market. Retailers rarely have an existing credit score. We had to do extensive behavioral patterning to understand what basket size a retailer would pay back and how long it typically takes them to repay after goods have been delivered.
- Without a sustainable credit framework, distributors risked their own operating capital, so the design had to protect them as well as the retailer.

## The outcomes

- Launched the lending workflows with Duplo-funded payments in two markets, delivering nearly $1M in loans to about 5,000 retailers.
- Established a product and technology function that delivered two products.
- The HadiFinance app is live on Google Play, and the company has since expanded into products such as invoice financing and asset financing.

## Screenshots

<p class="review-only">No screenshots yet. Candidates from Notion: the Credix logo, the app screens and the backend architecture diagram. Export the ones you want into the product-portfolio folder. Please check that no real customer data appears in any screen.</p>
