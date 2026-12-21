---
layout: page
title: "WoW: Forever"
nav_title: WoW # short label for the menu
permalink: /wow-forever/
description: "A data-science side project on the economy of World of Warcraft: Forever."
nav: true
nav_order: 8
_styles: >
  .wow-forever .tool-card { display: block; margin: 1.5rem 0 2.5rem; border-radius: 0.6rem; overflow: hidden;
    border: 1px solid rgba(199, 154, 62, 0.55); box-shadow: 0 8px 28px rgba(0, 0, 0, 0.18); transition: transform 0.15s, box-shadow 0.15s; }
  .wow-forever .tool-card:hover { transform: translateY(-2px); box-shadow: 0 12px 34px rgba(0, 0, 0, 0.26); }
  .wow-forever .tool-card img { display: block; width: 100%; height: auto; }
  .wow-forever .tool-card .bar { display: flex; flex-wrap: wrap; gap: 0.5rem 1rem; justify-content: space-between; align-items: center;
    padding: 0.9rem 1.2rem; background: #1b130c; color: #efe3c8; }
  .wow-forever .tool-card .bar strong { font-family: Palatino, "Book Antiqua", Georgia, serif; font-size: 1.15rem; color: #f5cf68; }
  .wow-forever .tool-card .bar span.go { white-space: nowrap; padding: 0.35rem 0.9rem; border-radius: 0.35rem; border: 1px solid #c79a3e;
    color: #f5cf68; font-weight: 600; }
  .wow-forever .tool-card:hover .bar span.go { background: rgba(245, 207, 104, 0.12); }
  .wow-forever ul { padding-left: 1.3rem; }
  .wow-forever .small-print { font-size: 0.85rem; opacity: 0.8; margin-top: 2.5rem; }
---

<div class="wow-forever">

<p>
  <em>World of Warcraft: Forever</em> launched on November 4, 2026, with a fresh economy that players are building from scratch. That makes it a rare chance to watch a whole market grow, so I am treating it as a data-science side project. It tries to answer three questions:
</p>
<ul>
  <li><strong>Is the economy healthy?</strong> Are prices rising, how much gold changes hands, and how far apart are the Alliance and Horde markets?</li>
  <li><strong>Which profession earns the most?</strong> If you invest your time in a profession, which one adds the most value at the auction house, and which pair of professions works best together?</li>
  <li><strong>When are the farming areas busiest?</strong> A longer-term idea: guessing it from when herbs, ore and leather reach the auction house.</li>
</ul>
<p>
  Answering them will take time and effort. I started by collecting every recipe in the game, together with the materials each one needs, and turned that into my first tool: the Recipe Explorer.
</p>

<h2>Recipe explorer</h2>

<a class="tool-card" href="{{ '/assets/wow-forever/recipe-explorer.html' | relative_url }}">
  <img src="{{ '/assets/img/wow-forever/recipe-explorer.jpg' | relative_url }}" alt="The recipe explorer showing the crafting chain of Arcanite Reaper, from ore and leather to the finished axe" loading="lazy" width="1600" height="912">
  <div class="bar"><strong>Every craft, back to the raw materials</strong><span class="go">Open the explorer →</span></div>
</a>

<p>It covers all 2,494 crafting recipes in the game:</p>
<ul>
  <li>Pick a recipe and see its <strong>whole chain</strong>, from raw materials to the finished item, coloured by the profession that does each step.</li>
  <li>Get the <strong>shopping list</strong> of raw materials and the <strong>crafts each profession</strong> performs, including cooldowns such as the 47-hour Arcanite transmute.</li>
  <li>Hover any item for its <strong>in-game tooltip</strong>, click a crafted item to open its own recipe, or follow the <strong>"Used for"</strong> arrow to see what a product is used to make next.</li>
</ul>
<p>It works best on a computer screen; on a phone the chart scrolls sideways.</p>

<h2>Profession profits</h2>

<a class="tool-card" href="{{ '/assets/wow-forever/professions.html' | relative_url }}">
  <img src="{{ '/assets/img/wow-forever/professions.jpg' | relative_url }}" alt="The profession profits page for Alchemy on the Horde auction house: summary tiles and the top sellers with skill level, material cost, sale price, profit and daily sales" loading="lazy" width="1600" height="912">
  <div class="bar"><strong>Which profession, and which pair, earns the most</strong><span class="go">Open the rankings →</span></div>
</a>

<p>The second tool puts auction prices on every recipe, updated daily:</p>
<ul>
  <li>Pick a profession, or <strong>two of them</strong> for a pair, and see its <strong>best sellers</strong>: what the materials cost, what the product sells for, the profit, and how many sell each day.</li>
  <li><strong>Add your bags</strong>: enter the materials you already have, and every cost and profit is recomputed for you (count them as free, or at what you could sell them for).</li>
  <li>Compare professions and pairs on <strong>profit per craft</strong>, and follow it day by day.</li>
  <li>Click any item to open its recipe in the Recipe Explorer and see what you need to make it.</li>
</ul>

<h2>Coming next</h2>
<ul>
  <li><strong>Price indices</strong>: an inflation measure for the whole market and for raw materials, raid consumables and each profession's products. They already run every hour; they will appear here once a few weeks of data have built up.</li>
  <li><strong>Alliance vs Horde</strong>: the two factions trade on separate markets, and prices already differ. On December 18, Azerothian Diamonds were listed at about 3.1 gold on the Alliance side and 1.1 gold on the Horde side.</li>
</ul>

<h2>For CS and math nerds</h2>
<p>All the data come from Blizzard's official API. For every recipe, I work backwards through the chain: which materials a craft needs, and where each one comes from (gathered, crafted, dropped or bought from a vendor). Every hour, I also save the listings of the Alliance, Horde and Blackwater auction houses, and follow each listing from one hour to the next to tell sales from cancellations and expiries. I have used Claude Code a lot for the coding.</p>

<p class="small-print">
  Data: recipes, item tooltips and auction listings from the Blizzard Battle.net API; cooldowns from the game client tables (via wago.tools); item sources from QuestieDB. World of Warcraft and Blizzard Entertainment are trademarks of Blizzard Entertainment, Inc. This is a personal fan project, not affiliated with or endorsed by Blizzard.
</p>

</div>
