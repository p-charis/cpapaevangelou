---
layout: archive
title: "Publications"
permalink: /publications/
---


{% include base_path %}

<p class="archive-intro">Peer-reviewed articles, book chapters, reports, and selected research outputs.</p>

{% assign publications = site.publications | sort: 'date' | reverse %}
{% assign current_year = '' %}
{% for post in publications %}
{% assign publication_year = post.date | date: '%Y' %}
{% if publication_year != current_year %}
<h2 class="archive-year">{{ publication_year }}</h2>
{% assign current_year = publication_year %}
{% endif %}
<article class="publication-entry">
<p class="publication-entry__meta">{% if post.date_precision == 'year' %}{{ post.date | date: '%Y' }}{% else %}{{ post.date | date: '%-d %B %Y' }}{% endif %}{% if post.status %}<br>{{ post.status }}{% endif %}{% if post.venue %}<br><i>{{ post.venue }}</i>{% endif %}</p>
<h3><a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a></h3>
{% if post.authors %}<p class="publication-entry__authors">{{ post.authors }}</p>{% endif %}
<div class="publication-entry__links">
{% if post.paperurl %}<a href="{{ post.paperurl }}">{{ post.link_label | default: 'Publisher / source' }}</a>{% endif %}
{% if post.pdfurl %}<a href="{{ post.pdfurl }}">{{ post.pdf_label | default: 'PDF' }}</a>{% endif %}
<a href="{{ base_path }}{{ post.url }}">Details</a>
</div>
</article>
{% endfor %}
