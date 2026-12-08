---
layout: default
title: Taking AI Homework Help from zero to launch
permalink: /work/chegg-ai-homework-help/
description: How Mydhili Bayyapunedi led the 0-to-1 launch of Chegg's AI-powered Homework Help.
company: Chegg
years: 2023–2024
lede: >-
  Students paid Chegg for answers they could trust. I led the team that rebuilt
  Homework Help around AI, and the evaluation system that decided when it was
  good enough to put in front of them.
metrics:
  - { value: "40%", label: "lift in engagement per subscriber" }
  - { value: "100K", label: "examples in our golden dataset" }
  - { value: "50+", label: "people on the cross-functional team" }
  - { value: "Jan 2024", label: "beta shipped to students, on time" }
facts:
  - { label: "Role", value: "Principal Product Manager, product lead" }
  - { label: "Team", value: "Data science, engineering, learning design, UX research" }
  - { label: "Partners", value: "Scale AI, Galileo" }
---
{% include case-head.html %}

<div class="case-body" markdown="1">

<section markdown="1">

## Context

Chegg Study, made up of Homework Help and Textbook Solutions, is Chegg's core subscription: a business with $205M in quarterly revenue. Students post a question and get a step-by-step answer from a subject expert.

In 2022 I introduced **Structured Answers**, which gave every expert answer a consistent shape. It improved search click-through and answer quality, and it gave Chegg the structured content an AI product would later need. In 2023, rapid experimentation on the expert experience added 2.3 million questions from students.

</section>

<section markdown="1">

## What was needed

Generative AI changed what students expected: an instant answer to any question. Chegg needed AI-powered Homework Help that was fast, without giving up the accuracy students were paying for.

That set the bar for the product: an AI answer had to meet a clear, measured quality standard before it reached a student.

</section>

<section markdown="1">

## Work I did

- **Built the team.** Brought together 50+ data scientists, engineers, learning experience designers and researchers to build the alpha, then set the vision and roadmap for the beta from what we learned.
- **Set up AI evaluations.** Started a four-person evaluations team: a data scientist, learning scientists and me.
- **Defined "good."** Co-wrote the rubric for judging AI answers on accuracy, relevance, length and structure.
- **Built the golden dataset.** Worked with subject experts in India to create 100,000 examples, used both to fine-tune and to score Chegg's small language models.
- **Made quality the launch gate.** Set pass criteria with Scale AI and ran weekly readouts. The beta shipped only after the models passed, then went to general availability.
- **Kept checking in production.** LLM judges scored beta conversations, and I reviewed samples myself. With Scale AI and Galileo, this became Chegg's tooling and quality standard for AI content.

</section>

<section markdown="1">

## What changed

- The AI Homework Help beta reached students on time, in January 2024.
- Engagement per subscriber rose **40%**.
- The rubric, golden dataset and pass criteria became the way Chegg judged AI answer quality.

</section>

</div>

<nav class="case-nav">
  <a href="{{ '/work/' | relative_url }}">← All work</a>
</nav>
