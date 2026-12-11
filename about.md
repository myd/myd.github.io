---
layout: default
title: About
permalink: /about/
description: About Mydhili Bayyapunedi, product leader in AI and learning.
---
<div class="prose" markdown="1">

# About

<p class="lede">I've spent my career building products that help people learn, in the US, India and Latin America: as a founder, a Head of Product and a hands-on builder.</p>

Before tech, I wrote and produced youth shows for All India Radio. I joined **Google** in Hyderabad on the AdWords team, then moved to **YouTube**, where I worked with the product team in San Bruno, wrote PRDs from user-support data, helped launch Annotations alongside the lead PM, and set up the Incredible India channel for India's tourism ministry. Later I set up Google India's Best Practices team and became a Six Sigma Green Belt.

Education pulled me in. At the **Harvard Graduate School of Education** I studied Technology, Innovation and Education and received the Faculty Tribute award. Alongside it I did research with the Scratch team in the **MIT Media Lab**'s Lifelong Kindergarten group, interviewing young Scratch users and their parents to understand what kids learn through computational design. At **Microsoft Research India** I was product owner of VidWiki, taking it from hypothesis to v1; that work became papers at CHI and CSCW.

Then I built my own company. **YoungCurrent** published daily news for students at their reading level. I built and led a globally distributed team, including hiring a CMO to lead B2B sales. We were part of Start-Up Chile (Generation 10), Google Launchpad and NASSCOM's 10,000 Startups, and launched a Spanish and bilingual edition while I was in Santiago.

As **Head of Product at STEP, The Hindu Group**, I built and managed STEP's first product team (2 PMs, 3 designers) and served as interim CTO over 9 engineers. A self-serve tool for booking coaching sessions lifted sales by 32% and B2B completion rates by 73%. It grew into STEP Coach, which took off during the pandemic and became STEP's flagship product. With one ML engineer I also built STEP's first AI practice chatbot, which assessed reading, writing, listening and speaking.

At **Chegg** I was product lead for Chegg Study, a business with $205M in quarterly revenue. I introduced Structured Answers, which laid the groundwork for Chegg's move to AI, then led the 0-to-1 launch of CheggMate, Chegg's AI tutor, leading the PMs of 7 product areas and about 80 people toward one learner outcome. The product-area PMs had a dotted-line report to me for CheggMate work: I owned the overall tutor experience and the learner outcome, and each PM owned their area. I hired and coached PMs across the US, Israel and India, built and led a 4-person AI evaluations team, and set our quality standards with vendors like Scale AI and Galileo. In beta, CheggMate lifted engagement per subscriber by 40%.

Most recently, at the **Chan Zuckerberg Initiative**, I built and led a 9-person Developer Experience team (design, research, content, documentation and engineering) and shipped the Learning Commons developer platform from zero in under a year, debuting it at ASU+GSV in April 2026. It passed 1,000 users within two months of launch, beat every internal sign-up target, and became how frontier AI partners plug into Learning Commons, including Anthropic's Claude for Teachers and OpenAI's launch for educators.

</div>

<div class="prose">
<h2>Path</h2>
{% include path.html items=site.data.experience %}
<h2>Education</h2>
{% include path.html items=site.data.education %}
<h2>Recent courses</h2>
<ul class="entries courses">
  {% for c in site.data.courses %}
  <li>
    <div class="when">{{ c.date }}</div>
    <div>
      <span class="kind">{{ c.provider }}</span>
      <h3>{% if c.link != "" %}<a href="{{ c.link }}">{{ c.title }}</a>{% else %}{{ c.title }}{% endif %}</h3>
      <p>{{ c.summary }}{% if c.credential != "" %} <span class="date">Credential {{ c.credential }}</span>{% endif %}</p>
    </div>
  </li>
  {% endfor %}
</ul>
</div>

<div class="prose" markdown="1">

## Outside work

I speak English, Telugu, Hindi and Spanish, and I'm 650+ days into learning Japanese. I also tinker: restoring old e-readers and 3D printers, and building small AI tools for my family.

</div>
