---
layout: about
title: about
permalink: /
subtitle: Ph.D. Candidate · Electronic Science and Technology, Xidian University
homepage_design: true
intro: >-
  I am a Ph.D. candidate at Xidian University, expected to graduate in December 2026. My research focuses on computer vision and vision-language models, with an emphasis on continual learning and efficient model adaptation. Outside the lab, I enjoy films, music, and connecting with people.

profile:
  image: xwang.jpg
  image_circular: true

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: false
  limit: 3

latest_posts:
  enabled: false
---

<section class="homepage-section" aria-labelledby="research">
  <h2 id="research">Research Interests</h2>
  <ul class="homepage-research">
    <li><strong>Continual learning.</strong> Building models that adapt to new tasks while retaining previously learned knowledge.</li>
    <li><strong>Vision-language models.</strong> Studying robust visual recognition and transfer across vision and language.</li>
    <li><strong>Efficient adaptation.</strong> Exploring effective ways to adapt models to new data, classes, and settings.</li>
  </ul>
</section>

{% if page.announcements and page.announcements.enabled %}
  <section class="homepage-section homepage-news" aria-labelledby="news">
    <h2 id="news"><a href="{{ '/news/' | relative_url }}">News</a></h2>
    {% include news.liquid limit=true %}
  </section>
{% endif %}

<section class="homepage-section" aria-labelledby="experience">
  <h2 id="experience">Experience</h2>
  <div class="homepage-entries">
    <article class="homepage-entry">
      <div>
        <h3>Bosch Corporate Research</h3>
        <p>Research Intern · Multimodal Algorithms</p>
      </div>
      <time datetime="2026-04">Apr 2026 – Present</time>
    </article>
    <article class="homepage-entry">
      <div>
        <h3>Frankfurt Institute for Advanced Studies (FIAS)</h3>
        <p>Visiting Researcher · AI for Science</p>
      </div>
      <time datetime="2024-06">Jun 2024 – Aug 2024</time>
    </article>
  </div>
</section>

<section class="homepage-section" aria-labelledby="education">
  <h2 id="education">Education</h2>
  <div class="homepage-entries">
    <article class="homepage-entry">
      <div>
        <h3>Xidian University</h3>
        <p>Ph.D. in Electronic Science and Technology</p>
      </div>
      <time datetime="2021">Sep 2021 – Present · Expected Dec 2026</time>
    </article>
    <article class="homepage-entry">
      <div>
        <h3>Xidian University</h3>
        <p>B.Eng. in Electronic Information Engineering</p>
      </div>
      <time datetime="2017">Sep 2017 – Jun 2021</time>
    </article>
  </div>
</section>
