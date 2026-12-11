---
layout: default
title: Taking CheggMate, Chegg's AI tutor, from zero to launch
permalink: /work/chegg-ai-homework-help/
description: How Mydhili Bayyapunedi led the 0-to-1 launch of CheggMate, Chegg's AI tutor.
company: Chegg
years: 2021–2024
lede: >-
  Led PMs across 7 product areas and about 80 people toward one learner outcome on CheggMate,
  Chegg's AI tutor. I owned the overall tutor experience and the learner
  outcome; each PM owned their area.
metrics:
  - { value: "7", label: "product areas" }
  - { value: "8", label: "PMs across product areas" }
  - { value: "~80", label: "people" }
  - { value: "+40%", label: "engagement per subscriber in beta" }
facts:
  - { label: "Role", value: "Principal Product Manager, product lead for CheggMate" }
  - { label: "Team", value: "A core cross-functional team I built and led, plus 7 product areas whose PMs had a dotted-line report to me for CheggMate work" }
  - { label: "Partners", value: "Scale AI, Galileo" }
---
{% include case-head.html %}
{% include cheggmate-teams.html %}

<div class="case-body" markdown="1">

<section markdown="1">

## Context

Chegg Study, made up of Homework Help and Textbook Solutions, is Chegg's core subscription: a business with $205M in quarterly revenue. Students post a question and get a step-by-step answer from a subject expert.

In 2022 I introduced **Structured Answers**, which gave every expert answer a consistent shape. Experts used it as [Check My Structure](https://qnasupport.cheggindia.com/portal/en/kb/articles/check-my-structure), a guide in Chegg's authoring tool that scores a solution's structure before it can be submitted. It improved search click-through and answer quality, and it gave Chegg the structured content an AI product would later need. In 2023, rapid experimentation on the expert experience added 2.3 million questions from students.

</section>

<section markdown="1">

## What was needed

Generative AI changed what students expected: an instant answer to any question. Chegg needed CheggMate, its AI tutor, to be fast without giving up the accuracy students were paying for.

That set the bar for the product: an AI answer had to meet a clear, measured quality standard before it reached a student.

</section>

<section markdown="1">

## Work I did

- **Led one team across many.** Assembled and led a 21-person core team (learning science, ML research, data analytics, content design, UX design, UX research and full-stack engineering) and aligned 7 product areas around it, about 80 people in all. The product-area PMs had a dotted-line report to me for CheggMate work; I wasn't their line manager. For the SME Team in India, I worked directly with its Director of PM, who shaped his team's roadmap. I owned the overall tutor experience and the learner outcome, and each PM owned their area.
- **Set the direction.** Built the alpha, then set the vision and roadmap for the beta from what we learned. Hired and coached PMs across the US, Israel and India.
- **Listened to students every week.** My 2 UX researchers ran weekly interviews with a group of alpha users, then with a group of beta users, who also kept daily diaries of how they used the tutor.
- **Set up AI evaluations.** Built and led a 4-person AI evaluations team: a data scientist, learning scientists and me.
- **Defined "good."** Co-wrote the rubric for judging AI answers on accuracy, relevance, length and structure.
- **Built the golden dataset.** Worked with subject experts in India to create 100,000 examples, used both to fine-tune and to score Chegg's small language models.
- **Made quality the launch gate.** Set pass criteria with Scale AI and ran weekly readouts. The beta shipped only after the models passed, then went to general availability.
- **Kept checking in production.** LLM judges scored beta conversations, and I reviewed samples myself. With Scale AI and Galileo, this became Chegg's tooling and quality standard for AI content.

</section>

<section markdown="1">

## What we learned

In weekly interviews and diaries, beta students compared CheggMate to ChatGPT. A general chatbot was already free, so being another one wasn't enough. We turned CheggMate into a subject-specific tutor built on learning science:

- **It teaches one step at a time.** We trained the model on the Structured Answers format I built in 2022, so it tutors in the same clear steps.
- **It checks understanding before moving on.** The tutor pauses before the next step and asks the student to answer, or show they understand, the current one.
- **It chooses what comes next.** In one experiment, students rated their confidence after finishing a homework problem. Based on their answer, the tutor offered practice questions or moved them on to the next recommended questions in their curriculum.

The lesson I took from it: the model is not the tutor. The teaching lives in the design around the model.

</section>

<section markdown="1">

## What changed

- The CheggMate beta reached students on time, in January 2024.
- Engagement per subscriber rose **40%** in beta.
- Answer quality improved, as rated by Chegg's subject-matter experts in our quality reviews with Scale AI.
- The rubric, golden dataset and pass criteria became the way Chegg judged AI answer quality.

</section>

<section markdown="1">

## Reflection

My best insights came from reading anonymized conversations between students and the tutor. It worked so well that we made it a team practice: each of us read randomly picked transcripts and brought them to a meeting, where we discussed where the tutor shone and where it fell short. In early 2023, those transcripts showed us what students were really bringing to the tutor, from homework to mental health. That taught us to read the question at every turn and engage the right model to handle it.

</section>

<section markdown="1">

## In the press

- [Chegg announces CheggMate, the new AI companion, built with GPT-4](https://investor.chegg.com/Press-Releases/press-release-details/2023/Chegg-announces-CheggMate-the-new-AI-companion-built-with-GPT-4/default.aspx), Chegg press release, April 17, 2023

</section>

</div>

<nav class="case-nav">
  <a href="{{ '/work/' | relative_url }}">← All work</a>
</nav>
