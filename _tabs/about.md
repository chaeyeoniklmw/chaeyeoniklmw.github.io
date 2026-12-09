---
# the default layout is 'page'
icon: fas fa-user
order: 1
---
{%- assign a = site.data.about -%}
<div class="about-container">
{%- capture c -%}
<div class="about-bio">{{ a.bio | markdownify | strip_newlines }}</div>
<p class="about-links">{%- for l in a.links -%}{%- if l.url contains ':' -%}{%- assign href = l.url -%}{%- else -%}{%- assign href = l.url | relative_url -%}{%- endif -%}<a href="{{ href }}" target="_blank" rel="noopener">{{ l.label }}</a>{%- unless forloop.last -%}<span class="sep">·</span>{%- endunless -%}{%- endfor -%}</p>
{%- endcapture -%}
{%- include about/section.html title="About Me" icon="fas fa-user-graduate" content=c -%}
{%- capture c -%}
<ul class="interest-list">{%- for i in a.interests -%}<li><strong>{{ i.name }}</strong>: {{ i.detail }}</li>{%- endfor -%}</ul>
{%- endcapture -%}
{%- include about/section.html title="Research Interests" icon="fas fa-search" content=c -%}
{%- capture c -%}
{%- for p in a.publications -%}
<div class="publication-item">
<h3 class="pub-title">{{ p.title }}</h3>
<p class="pub-venue"><em>{{ p.venue | markdownify | remove: '<p>' | remove: '</p>' | strip_newlines }}</em></p>
<p class="pub-note">{{ p.note }}{%- if p.link -%}<span class="sep">·</span><a href="{{ p.link }}" target="_blank" rel="noopener">{{ p.link_label | default: 'Link' }}</a>{%- endif -%}</p>
</div>
{%- endfor -%}
{%- for p in a.patents -%}
<div class="publication-item">
<h3 class="pub-title">{{ p.title }}</h3>
<p class="pub-note">Patent · {{ p.status }}</p>
</div>
{%- endfor -%}
{%- endcapture -%}
{%- include about/section.html title="Publications & Patents" icon="fas fa-book" content=c -%}
{%- capture c -%}{%- include about/rows.html items=a.education title="school" sub="degree" date="period" -%}{%- endcapture -%}
{%- include about/section.html title="Education" icon="fas fa-graduation-cap" content=c -%}
{%- capture c -%}{%- include about/rows.html items=a.experience title="org" sub="role" date="period" desc="desc" -%}{%- endcapture -%}
{%- include about/section.html title="Research Experience" icon="fas fa-flask" content=c -%}
{%- capture c -%}{%- include about/rows.html items=a.research_projects title="title" sub="context" date="date" -%}{%- endcapture -%}
{%- include about/section.html title="Research Projects" icon="fas fa-handshake" content=c -%}
{%- capture c -%}{%- include about/rows.html items=a.projects title="title" sub="context" date="date" -%}{%- endcapture -%}
{%- include about/section.html title="Projects & Competitions" icon="fas fa-project-diagram" content=c -%}
{%- capture c -%}{%- include about/rows.html items=a.teaching title="org" sub="role" date="period" -%}{%- endcapture -%}
{%- include about/section.html title="Teaching & Mentoring" icon="fas fa-chalkboard-teacher" content=c -%}
{%- capture c -%}{%- include about/rows.html items=a.activities title="org" sub="role" date="period" -%}{%- endcapture -%}
{%- include about/section.html title="Activities" icon="fas fa-users" content=c -%}
{%- capture c -%}
<div class="skills-grid">
{%- for s in a.skills -%}
<div class="glass-card skill-category">
<h3 class="category-title">{{ s.category }}</h3>
<ul class="skill-list">{%- for i in s.items -%}<li class="skill-item"><span class="label">{{ i.label }}</span><span class="value">{{ i.value }}</span></li>{%- endfor -%}</ul>
</div>
{%- endfor -%}
</div>
{%- endcapture -%}
{%- include about/section.html title="Skills" icon="fas fa-tools" content=c -%}
</div>
