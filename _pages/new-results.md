---
permalink: /new-results/
title: "New Results"
author_profile: true
---

<style>
  .result-filters { display: flex; gap: 0.8em; margin: 0.4em 0 1.6em 0; flex-wrap: wrap; }
  .result-filter { font: inherit; font-weight: 600; font-size: 0.95em; padding: 0.45em 1.3em; border-radius: 999px; border: 1px solid #555; background: transparent; color: #f0f0f0; cursor: pointer; transition: background 0.15s, border-color 0.15s, color 0.15s; }
  .result-filter:hover { border-color: #00E5FF; }
  .result-filter[aria-pressed="true"] { background: #00E5FF; border-color: #00E5FF; color: #111; }
  .result-item { padding: 0.9em 0; border-bottom: 1px solid #2a2a2a; }
  .result-item[hidden] { display: none; }
  .result-tag { display: inline-block; font-size: 0.75em; font-weight: 600; padding: 0.1em 0.7em; border-radius: 999px; border: 1px solid #555; margin-bottom: 0.4em; }
  .result-item h3 { margin: 0.2em 0 0.3em 0; font-size: 1.1em; }
  .result-item p { margin: 0; }
</style>

<div class="result-filters" role="group" aria-label="Filter results by topic">
  <button type="button" class="result-filter" data-filter="ct" aria-pressed="false">Control Theory</button>
  <button type="button" class="result-filter" data-filter="lt" aria-pressed="false">Learning Theory</button>
</div>

<div class="result-list">

  <div class="result-item" data-topic="ct">
    <span class="result-tag">Control Theory</span>
    <h3>H<sub>&infin;</sub> scalar rational approximation is NP-Hard</h3>
    <p>[<a href="https://github.com/ReGhane/Hinf-Rational-Approximation">GitHub</a>]</p>
  </div>

  <div class="result-item" data-topic="lt">
    <span class="result-tag">Learning Theory</span>
    <h3>A matrix extension to CGMT</h3>
    <p>[<a href="https://github.com/ReGhane/Matrix-CGMT">GitHub</a>]</p>
  </div>

</div>

<script>
  (function () {
    var buttons = document.querySelectorAll('.result-filter');
    var items = document.querySelectorAll('.result-item');
    function apply(active) {
      buttons.forEach(function (b) { b.setAttribute('aria-pressed', b.dataset.filter === active ? 'true' : 'false'); });
      items.forEach(function (it) { it.hidden = active !== null && it.dataset.topic !== active; });
    }
    buttons.forEach(function (b) {
      b.addEventListener('click', function () {
        apply(b.getAttribute('aria-pressed') === 'true' ? null : b.dataset.filter);
      });
    });
  })();
</script>
