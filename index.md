---
layout: home
---

<div class="intro-atelier">
  <p style="text-align: justify;">Bienvenue dans cet atelier où se construit une réflexion sur les outils d'intelligence artificielle&nbsp;: des observations, des lectures, des rencontres, des discussions… et surtout une pensée en train de se faire. Cet espace, c'est aussi le vôtre. Appropriez-le vous. À nous tous de réagir et de façonner ensemble la trajectoire IA que nous souhaitons. ReAIct. </p>

  <div class="atelier-image" style="text-align: center;">
    <img src="{{ '/assets/atelier.png' | relative_url }}"
         alt="Atelier"
         style="width: 85%; height: auto;">
  </div>
</div>

<h2 class="section-title">chroniques</h2>

<div class="chroniques-logo" style="display: flex; justify-content: center;">
  <img src="{{ '/assets/' | append: site.logo | relative_url }}"
       alt="Logo"
       style="width: 60px; height: 60px;">
</div>

{%- assign sorted_posts = site.posts | sort: "date" | reverse -%}
<ol>
  {%- for post in sorted_posts -%}
    <li>
      <a class="entry-title" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      <span class="entry-date">{{ post.date | date: "%d/%m/%Y" }}</span>
    </li>
  {%- endfor -%}
</ol>
