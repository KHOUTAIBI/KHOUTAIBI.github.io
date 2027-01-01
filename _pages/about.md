---
layout: home
permalink: /
title: "Iliass Khoutaibi"
redirect_from:
  - /about/
  - /about.html
  - /publications/
  - /cv/
  - /resume
---
<p class="lead" id="about">I work on machine learning, with a focus on representation learning, generative models, and robotics.</p>
<p>I am a Research Scientist Intern at Meta FAIR in Paris. Previously, I was a visiting research intern at Harvard University, in the Harvard AI and Robotics Lab.</p>
<p>I hold an engineering degree from Télécom Paris and the MVA master's in machine learning and computer vision from ENS Paris-Saclay.</p>

<h2 id="journey">My journey</h2>
<ul class="journey">
  <li>
    <span class="logo" aria-hidden="true"><i class="fa-brands fa-meta"></i></span>
    <div><strong>Meta FAIR</strong><br>Research Scientist Intern, Fundamental AI Research - Paris, France</div>
    <span class="date">Nov 2026 - present</span>
  </li>
  <li>
    <span class="logo" aria-hidden="true"><img src="/images/logos/harvard.svg" alt=""></span>
    <div><strong>Harvard AI &amp; Robotics Lab</strong><br>Visiting Research Intern, Harvard University - Cambridge, MA</div>
    <span class="date">Apr 2026 - Oct 2026</span>
  </li>
  <li>
    <span class="logo" aria-hidden="true"><img src="/images/logos/mva.jpg" alt=""></span>
    <div><strong>Master MVA, ENS Paris-Saclay</strong><br>Mathématiques, Vision, Apprentissage: research master's (M2) in machine learning and computer vision</div>
    <span class="date">2025 - 2026</span>
  </li>
  <li>
    <span class="logo" aria-hidden="true"><img src="/images/logos/telecom-paris.png" alt=""></span>
    <div><strong>Télécom Paris</strong><br>Diplôme d'Ingénieur - Palaiseau, France</div>
    <span class="date">2023 - 2026</span>
  </li>
  <li>
    <span class="logo" aria-hidden="true"><i class="fa-solid fa-graduation-cap"></i></span>
    <div><strong>Bachelor of Science</strong><br>Undergraduate program - Marrakech / Rabat, Morocco</div>
    <span class="date">2021 - 2023</span>
  </li>
</ul>

<h2 id="publications">Publications</h2>
{% assign publications = site.publications | sort: "date" | reverse %}
{% for pub in publications %}
<article class="entry">
  <h3><a href="{{ pub.link }}">{{ pub.title }}</a></h3>
  <p class="meta">{{ pub.authors }}</p>
  <p class="meta">{{ pub.venue }}{% if pub.status %} &middot; {{ pub.status }}{% endif %} &middot; <a href="{{ pub.paperurl }}">PDF</a></p>
</article>
{% endfor %}
<article class="entry">
  <h3>CCMR: Conditional Cross-Modal Reasoning</h3>
  <p>A vision-language reasoning framework in which a textual condition decides which visual facts may support the answer. The model first selects the permitted evidence, then computes the answer only from it.</p>
  <p class="meta">Submitted to CVPR 2027 (under review)</p>
</article>
<article class="entry">
  <h3>MultipathSurv</h3>
  <p>A lightweight continuous-time survival head for multimodal LLMs and deep learning models that pools latent risk pathways without subtype labels.</p>
  <p class="meta">Submitted to Nature Machine Intelligence (under review)</p>
</article>
<p class="meta">See also my <a href="{{ site.author.googlescholar }}">Google Scholar profile</a>.</p>
