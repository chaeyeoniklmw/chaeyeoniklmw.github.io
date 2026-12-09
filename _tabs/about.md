---
# the default layout is 'page'
icon: fas fa-user
order: 1
---
{%- assign a = site.data.about -%}
<div class="about-container">
<div class="about-hero">
<div class="about-name">{{ a.name }} <span class="about-name-ko">{{ a.name_ko }}</span></div>
<div class="about-links">
{%- for l in a.links -%}
{%- if l.url contains '://' or l.url contains 'mailto:' -%}{%- assign href = l.url -%}{%- else -%}{%- assign href = l.url | relative_url -%}{%- endif -%}
<a class="about-btn" href="{{ href }}" target="_blank" rel="noopener"><i class="{{ l.icon }}"></i> {{ l.label }}</a>
{%- endfor -%}
</div>
</div>
{%- capture body -%}<div class="about-bio">{{ a.bio | markdownify | strip_newlines }}</div>{%- endcapture -%}
{%- include about/section.html title="About Me" icon="fas fa-user-graduate" body=body -%}
{%- capture body -%}
<div class="chip-row">{%- for i in a.interests -%}<span class="chip chip-accent">{{ i }}</span>{%- endfor -%}</div>
{%- endcapture -%}
{%- include about/section.html title="Research Interests" icon="fas fa-search" body=body -%}
{%- capture body -%}
<ol class="pub-list">
{%- for p in a.publications -%}
<li class="pub-item">
<div class="pub-title">{%- if p.badge -%}<span class="pub-badge">{{ p.badge }}</span>{%- endif -%}{{ p.title }}</div>
{%- if p.authors -%}<div class="pub-authors">{{ p.authors | markdownify | remove: '<p>' | remove: '</p>' }}</div>{%- endif -%}
<div class="pub-venue"><em>{{ p.venue }}</em>, {{ p.year }}</div>
{%- if p.note -%}<div class="pub-note">{{ p.note }}</div>{%- endif -%}
{%- if p.paper or p.code -%}
<div class="pub-links">
{%- if p.paper -%}<a href="{{ p.paper }}" target="_blank" rel="noopener">[Paper]</a>{%- endif -%}
{%- if p.code -%}<a href="{{ p.code }}" target="_blank" rel="noopener">[Code]</a>{%- endif -%}
</div>
{%- endif -%}
</li>
{%- endfor -%}
</ol>
{%- if a.patents -%}
<h3 class="about-sub">Patents</h3>
<ul class="pub-list plain">
{%- for p in a.patents -%}
<li class="pub-item">
<div class="pub-title">{{ p.title }}</div>
<div class="pub-note">{{ p.status }}</div>
<div class="pub-authors">{{ p.desc }}</div>
</li>
{%- endfor -%}
</ul>
{%- endif -%}
{%- endcapture -%}
{%- include about/section.html title="Publications & Patents" icon="fas fa-book" body=body -%}
{%- capture body -%}
<div class="org-list">
{%- for e in a.education -%}
<div class="org-item">
{%- include about/logo.html e=e -%}
<div class="org-body">
<div class="tl-head"><div class="tl-title">{{ e.school }}<span class="tl-role"> — {{ e.degree }}</span></div><div class="tl-period">{{ e.period }}</div></div>
{%- if e.detail -%}<div class="tl-sub">{{ e.detail }}</div>{%- endif -%}
</div>
</div>
{%- endfor -%}
</div>
{%- endcapture -%}
{%- include about/section.html title="Education" icon="fas fa-graduation-cap" body=body -%}
{%- capture body -%}{%- include about/timeline.html entries=a.research -%}{%- endcapture -%}
{%- include about/section.html title="Research Experience" icon="fas fa-flask" body=body -%}
{%- capture body -%}{%- include about/timeline.html entries=a.proposals -%}{%- endcapture -%}
{%- include about/section.html title="Research Proposals & Industry Collaboration" icon="fas fa-handshake" body=body -%}
{%- capture body -%}
<div class="proj-grid">
{%- for p in a.projects -%}
<div class="proj-card">
<div class="proj-head"><span class="proj-title">{{ p.title }}</span><span class="tl-period">{{ p.period }}</span></div>
<div class="proj-desc">{{ p.desc | markdownify | remove: '<p>' | remove: '</p>' }}</div>
<div class="chip-row">{%- for t in p.tags -%}<span class="chip">{{ t }}</span>{%- endfor -%}</div>
{%- if p.code -%}<a class="proj-link" href="{{ p.code }}" target="_blank" rel="noopener"><i class="fab fa-github"></i> Code</a>{%- endif -%}
</div>
{%- endfor -%}
</div>
{%- endcapture -%}
{%- include about/section.html title="Selected Projects & Competitions" icon="fas fa-project-diagram" body=body -%}
{%- capture body -%}
<ul class="award-list">
{%- for w in a.awards -%}
<li><span class="award-year">{{ w.year }}</span><span><strong>{{ w.title }}</strong><br><span class="tl-sub">{{ w.org }}</span></span></li>
{%- endfor -%}
</ul>
{%- endcapture -%}
{%- include about/section.html title="Awards & Honors" icon="fas fa-trophy" body=body -%}
{%- capture body -%}{%- include about/timeline.html entries=a.teaching -%}{%- endcapture -%}
{%- include about/section.html title="Teaching & Mentoring" icon="fas fa-chalkboard-teacher" body=body -%}
{%- capture body -%}{%- include about/timeline.html entries=a.leadership -%}{%- endcapture -%}
{%- include about/section.html title="Leadership & Activities" icon="fas fa-users" body=body -%}
{%- capture body -%}
<div class="skill-table">
{%- for s in a.skills -%}
<div class="skill-row"><div class="skill-group">{{ s.group }}</div><div class="chip-row">{%- for i in s.items -%}<span class="chip">{{ i }}</span>{%- endfor -%}</div></div>
{%- endfor -%}
</div>
{%- endcapture -%}
{%- include about/section.html title="Skills" icon="fas fa-tools" body=body -%}
</div>
