---
layout: page
title: Can We Trust AI Evaluation?
subtitle: "Robustness, Causality, and Risk in Modern AI Assessment"
use-site-title: true
---
<div class="venue">
  NeurIPS 2026, Sydney, Australia, December 12, 2026
</div>
<p class="venue-room">Room: MR C2.2 &amp; C2.3 &middot; <a href="https://neurips.cc/virtual/2026/loc/sydney/workshop/137525">Official NeurIPS workshop page</a></p>


# Confirmed Speakers and Panelists

Listed in alphabetical order by first name.

{% assign sorted_speakers = site.data.speakers | sort %}
{% for p in sorted_speakers %}
{% include speaker-bio.html p=p %}
{% endfor %}
