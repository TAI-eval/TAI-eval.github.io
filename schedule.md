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

# Schedule

**Saturday, December 12, 2026, 08:00–17:00 AEDT (Sydney local time).**



#### All times are local time in Sydney, Australia


<style>
  .tae-schedule { --c-talk: #1d58a8; --c-poster: #2b7a45; --c-break: #b36b00; --c-panel: var(--accent); --c-remarks: var(--muted); }
  .tae-legend { display: flex; flex-wrap: wrap; gap: 10px 24px; margin: 18px 0 18px; font-family: var(--font-display); }
  .tae-legend span { display: inline-flex; align-items: center; gap: 8px; font-size: var(--fs-label); font-weight: 500; color: var(--ink-2); }
  .tae-legend i { width: 14px; height: 14px; display: inline-block; }
  .tae-schedule { width: 100%; margin: 0 0 3rem; border-collapse: collapse; border-top: var(--rule-heavy) solid var(--ink); }
  .tae-schedule tr { border-bottom: var(--rule-hair) solid var(--rule); }
  .tae-schedule td { padding: 18px 20px; vertical-align: middle; border: 0; line-height: 1.35; }
  .tae-schedule td.time { width: 190px; font-family: var(--font-mono); font-size: 18px; font-weight: 500; font-variant-numeric: tabular-nums; white-space: nowrap; color: var(--ink); border-left: 5px solid; }
  .tae-schedule .kind { display: block; font-family: var(--font-display); font-size: var(--fs-label); font-weight: 600; margin-bottom: 4px; }
  .tae-schedule .title { display: block; font-family: var(--font-display); font-size: var(--fs-title); font-weight: 500; letter-spacing: -0.01em; color: var(--ink); }
  .tae-schedule .title a { font-weight: 650; color: var(--ink); text-decoration: none; }
  .tae-schedule .title a:hover { color: var(--accent); }
  .tae-schedule .people { display: block; font-family: var(--font-display); font-size: var(--fs-body); font-weight: 500; color: var(--ink); }
  .tae-schedule .moderator { display: block; margin-top: 4px; font-size: var(--fs-meta); font-style: italic; color: var(--ink-2); }
  .tae-schedule .talk-title { display: block; margin-top: 4px; font-size: var(--fs-body); font-style: italic; color: var(--ink-2); }
  .tae-talk td { background: color-mix(in srgb, var(--c-talk) 7%, var(--paper)); } .tae-talk td.time { border-left-color: var(--c-talk); } .tae-talk .kind { color: var(--c-talk); }
  .tae-poster td { background: color-mix(in srgb, var(--c-poster) 8%, var(--paper)); } .tae-poster td.time { border-left-color: var(--c-poster); } .tae-poster .kind { color: var(--c-poster); }
  .tae-break td { background: color-mix(in srgb, var(--c-break) 9%, var(--paper)); } .tae-break td.time { border-left-color: var(--c-break); } .tae-break .kind { color: var(--c-break); }
  .tae-panel td { background: color-mix(in srgb, var(--c-panel) 7%, var(--paper)); } .tae-panel td.time { border-left-color: var(--c-panel); } .tae-panel .kind { color: var(--c-panel); }
  .tae-remarks td { background: var(--paper-2); } .tae-remarks td.time { border-left-color: var(--c-remarks); }
  .tae-legend .c-talk { background: #1d58a8; } .tae-legend .c-poster { background: #2b7a45; } .tae-legend .c-break { background: #b36b00; } .tae-legend .c-panel { background: var(--accent); } .tae-legend .c-remarks { background: var(--muted); }
  @media (max-width: 600px) { .tae-schedule td { padding: 14px 10px; } .tae-schedule td.time { width: 1%; font-size: 14px; } }
</style>

<div class="tae-legend">
  <span><i class="c-talk"></i>Invited Talk</span>
  <span><i class="c-poster"></i>Poster Session</span>
  <span><i class="c-break"></i>Break</span>
  <span><i class="c-panel"></i>Panel</span>
  <span><i class="c-remarks"></i>Remarks</span>
</div>

<table class="tae-schedule">
  <tr class="tae-remarks"><td class="time">08:00 - 08:15</td><td class="what"><span class="title">Opening Remarks</span></td></tr>
  <tr class="tae-talk"><td class="time">08:15 - 09:00</td><td class="what"><span class="kind">Invited Talk 1</span><span class="title"><a href="/speakers">Bin Yu</a></span></td></tr>
  <tr class="tae-talk"><td class="time">09:00 - 09:45</td><td class="what"><span class="kind">Invited Talk 2</span><span class="title"><a href="/speakers">James Bailey</a></span></td></tr>
  <tr class="tae-break"><td class="time">09:45 - 10:15</td><td class="what"><span class="title">Coffee Break and Discussion</span></td></tr>
  <tr class="tae-talk"><td class="time">10:15 - 11:00</td><td class="what"><span class="kind">Invited Talk 3</span><span class="title"><a href="/speakers">Soheil Feizi</a></span></td></tr>
  <tr class="tae-talk"><td class="time">11:00 - 11:45</td><td class="what"><span class="kind">Invited Talk 4</span><span class="title"><a href="/speakers">Jindong Gu</a></span><span class="talk-title">Responsible Text-to-Image Generation</span></td></tr>
  <tr class="tae-poster"><td class="time">11:45 - 12:45</td><td class="what"><span class="title">Poster Session 1 and Lunch Break</span></td></tr>
  <tr class="tae-talk"><td class="time">12:45 - 13:30</td><td class="what"><span class="kind">Invited Talk 5</span><span class="title"><a href="/speakers">Tiberio Caetano</a></span><span class="talk-title">The easiest person to fool: a reminder from Feynman for frontier AI evaluation</span></td></tr>
  <tr class="tae-talk"><td class="time">13:30 - 14:15</td><td class="what"><span class="kind">Invited Talk 6</span><span class="title"><a href="/speakers">Liming Zhu</a></span><span class="talk-title">When Does an AI Evaluation Still Apply?</span></td></tr>
  <tr class="tae-poster"><td class="time">14:15 - 15:15</td><td class="what"><span class="title">Poster Session 2 and Coffee Break</span></td></tr>
  <tr class="tae-talk"><td class="time">15:15 - 16:00</td><td class="what"><span class="kind">Invited Talk 7</span><span class="title"><a href="/speakers">Kate Conroy</a></span><span class="talk-title">AI Safety from benchmarks to systems safety</span></td></tr>
  <tr class="tae-panel"><td class="time">16:00 - 16:45</td><td class="what"><span class="kind">Panel Discussion</span><span class="people">Kate Conroy, Tim Rutherford, Zoe Jay Hawkins, Jindong Gu, Liming Zhu</span><span class="moderator">Moderator: James Bailey</span></td></tr>
  <tr class="tae-remarks"><td class="time">16:45 - 17:00</td><td class="what"><span class="title">Closing Remarks</span></td></tr>
</table>
