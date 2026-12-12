---
layout: default
title: Launching a developer platform for AI in education
permalink: /work/czi-developer-platform/
description: How Mydhili Bayyapunedi built the team and shipped the Learning Commons developer platform at the Chan Zuckerberg Initiative.
company: Chan Zuckerberg Initiative · Learning Commons
years: 2025–2026
lede: >-
  Set the vision and led a 9-person DevEx team. Shipped Learning Commons'
  platform (<a href="https://platform.learningcommons.org">platform.learningcommons.org</a>)
  from 0 → 1 in under a year.
metrics:
  - { value: "9", label: "people on the Developer Experience team" }
  - { value: "6 months", label: "from start of build to debut" }
  - { value: "1,000", label: "organic sign-ups within two months of general availability" }
facts:
  - { label: "Role", value: "Product Lead, Developer Experience" }
  - { label: "Team", value: "A 9-person Developer Experience team I built from scratch and led" }
  - { label: "Releases", value: "Debuted at ASU+GSV; public announcement September 2026" }
  - { label: "Vendor", value: "Mintlify (documentation)" }
---
{% include case-head.html %}
{% include czi-teams.html %}

<div class="case-body" markdown="1">

<section markdown="1">

## Context

Learning Commons is a team at the Chan Zuckerberg Initiative. Its customers are developers: it is a business-to-developer (B2D) product. It gives developers a Knowledge Graph for aligning content to academic standards and learning science, and Evaluators that test AI-generated content against educational rubrics.

I joined in April 2025 as Product Lead for Developer Experience. There was no developer platform and no public GitHub yet. Our tools reached only a small group of alpha users, through a private Google Drive, and our Partnerships team had recruited each of them.

</section>

<section markdown="1">

## What was needed

Developers needed one open place to find, learn and use what Learning Commons offered, instead of files shared privately with a few alpha users.

AI partners building tools for teachers needed those tools grounded in academic standards. Education publishers needed a safe way to make their work available to edtech builders without losing control of their IP.

</section>

<section markdown="1">

## Work I did

- **Built the team.** Built Learning Commons' Developer Experience team from scratch and led its 9 people: 2 UX designers, a UX researcher, a content designer, a technical documentation designer, an engineering manager and 3 engineers. Worked with product teams, Marketing, Trust, Brand and Press/Comms on every public release.
- **Shipped the platform from zero.** In my first months I formed the team and launched the docs and GitHub home. We started building [platform.learningcommons.org](https://platform.learningcommons.org) in fall 2025 and debuted it at ASU+GSV in April 2026, about six months later: 0 to 1 [in under a year](https://lnkd.in/p/gEsEjN7C) from when I joined. It opened to everyone that summer.
- **Made it the way AI partners plug in.** Supported external partners through the developer-facing launches of Anthropic's Claude for Teachers and OpenAI's launch for educators. Their teacher tools were grounded in academic standards for all 50 states.
- **Created the Dataset Catalog.** Designed the platform's Dataset Catalog, a marketplace that connects education publishers with edtech developers. It now offers machine-readable K–12 data, from standards and skill frameworks to full curricula, from publishers such as Illustrative Mathematics, OpenSciEd and Eedi. Datasets can be open or gated.
- **Designed gated access around trust.** Some datasets, like full curricula, are licensed by their publishers. In Q2 2026 I designed and built a request flow that protects the publisher's IP while keeping the requester informed at every step. It was ready before I left and released after:
    - Before starting, requesters see the whole process and a sample license, and learn that the publisher, not Learning Commons, sets the terms and any fees.
    - The request form tells the publisher how the data will be used: in which products, for educators or students, whether it's shown as is, used to generate new content or adapted, and whether the product is commercial.
    - A one-time domain check confirms the requester belongs to their organization and covers every future request.
    - Every request shows its status, from submitted and in review to approved, not approved, deactivated or withdrawn, so both sides always know where it stands.
    - Access is granted per file and per organization, so a publisher can license exactly what it chooses to.
- **Moved from individual logins to organization accounts.** Rebuilt sign-in around the organization, not the person, and shipped it in April 2026. Admins set up their organization, verify its domain, invite their team and assign Admin or Collaborator roles. API keys, datasets and licenses belong to the organization, so a publisher licenses data to a company, and decision makers manage their team's access. I also built sign-in with Google, GitHub or email. Because teammates at the same company don't always share an email domain, we couldn't group people by domain alone; instead, Admins invite collaborators and manage their roles.
- **Owned every developer-facing tool.** Created one central GitHub home that pulls together repos from other teams, including the evaluators and the knowledge graph, so developers can find and integrate everything in one place.
- **Set the vision for Agent Skills.** Set the direction for Agent Skills: reusable instructional workflows that equip AI agents for classroom tasks. The team built and launched them after I left.
- **Kept the docs right.** Set up and managed the vendor relationship with Mintlify to publish documentation for our developer tools, and created a process with internal product teams so the docs kept pace with each sprint's releases.
- **Tested with the people we built for.** Ran ongoing research with PMs and engineers across the edtech industry, built around three personas: decision makers, content consumers (developers) and content creators. Testing early designs with them shaped the platform roadmap.
- **Built the admin dashboard myself.** Designed and coded the Dataset Catalog's partnerships admin dashboard in one week, mainly with Claude Code and Claude Design. It connects to AWS. Once the partnerships team confirms a request is legitimate and qualified, the dashboard routes it to the right content owner. This saved a designer's sprint and half an engineer's sprint.

</section>

</div>

{% include czi-marketplace.html %}

<div class="case-body" markdown="1">

<section markdown="1">

## What we learned

Content creators would license their data only to organizations, never to individuals. That made organization accounts the foundation of the marketplace, not an add-on. Before making the shift, we talked with edtech companies and looked at market best practices, so it would work for the people buying and building on the data too.

</section>

<section markdown="1">

## What changed

- The developer platform debuted at ASU+GSV in April 2026.
- After general availability in summer 2026, it reached **1,000** organic sign-ups within two months, beating every internal sign-up target.
- The platform became how frontier AI partners plug into Learning Commons.
- The partnerships team uses the admin dashboard in production.

</section>

<section markdown="1">

## In the press

- [Learning Commons Launches Open Platform for K-12 Edtech](https://www.edsurge.com/news/learning-commons-launches-open-ai-platform-for-k-12-edtech), EdSurge, September 22, 2026

</section>

</div>

<nav class="case-nav">
  <a href="{{ '/work/' | relative_url }}">← All work</a>
</nav>
