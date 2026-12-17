---
layout: page
permalink: /repositories/
title: repositories
description: Data science projects, open-source tools, LaTeX templates, teaching resources, and research code.
nav: true
nav_order: 7
_styles: >
  :root {
    --gh-card-bg: #f7f9f8;
    --gh-card-border: rgba(20, 24, 23, 0.14);
    --gh-card-border-hover: var(--global-theme-color);
    --gh-card-shadow: 0 4px 16px rgba(0, 0, 0, 0.05);
    --gh-card-shadow-hover: 0 8px 24px rgba(0, 0, 0, 0.09);
    --gh-muted-text: #4c5552;
    --gh-btn-bg: #141817;
    --gh-btn-text: #ffffff;
  }

  html[data-theme="dark"] {
    --gh-card-bg: #161b19;
    --gh-card-border: rgba(136, 201, 153, 0.24);
    --gh-card-border-hover: var(--global-theme-color);
    --gh-card-shadow: 0 4px 18px rgba(0, 0, 0, 0.35);
    --gh-card-shadow-hover: 0 8px 26px rgba(0, 0, 0, 0.5);
    --gh-muted-text: #adb5b2;
    --gh-btn-bg: #e7ecea;
    --gh-btn-text: #141817;
  }

  .gh-repositories-page {
    display: block;
  }

  .gh-profile-card {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 1.25rem 1.75rem;
    padding: 1.35rem 1.5rem;
    margin-block: 1rem 2rem;
    border-radius: 12px;
    background-color: var(--gh-card-bg);
    border: 1px solid var(--gh-card-border);
    box-shadow: var(--gh-card-shadow);
  }

  .gh-profile-identity {
    display: flex;
    align-items: center;
    gap: 1.15rem;
    min-inline-size: 0;
    flex: 1 1 320px;
  }

  .gh-profile-avatar {
    display: block;
    inline-size: 84px;
    block-size: 84px;
    aspect-ratio: 1;
    border-radius: 50%;
    object-fit: cover;
    border: 2px solid var(--gh-card-border);
    flex-shrink: 0;
  }

  .gh-profile-meta {
    min-inline-size: 0;
  }

  .gh-profile-heading {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 0.25rem 0.6rem;
  }

  .gh-profile-name {
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--global-text-color);
  }

  .gh-profile-handle {
    font-size: 0.95rem;
    color: var(--gh-muted-text);
  }

  .gh-profile-bio {
    margin: 0.25rem 0 0.35rem;
    color: var(--global-text-color);
  }

  .gh-profile-details {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem 1rem;
    margin: 0;
    font-size: 0.88rem;
    color: var(--gh-muted-text);
  }

  .gh-profile-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 1rem 1.25rem;
  }

  .gh-profile-stats {
    display: flex;
    gap: 1.1rem;
    list-style: none;
    margin: 0;
    padding: 0;
  }

  .gh-profile-stats li {
    display: flex;
    flex-direction: column;
    align-items: center;
    line-height: 1.25;
  }

  .gh-stat-value {
    font-size: 1.05rem;
    font-weight: 700;
    color: var(--global-text-color);
  }

  .gh-stat-label {
    font-size: 0.78rem;
    color: var(--gh-muted-text);
  }

  .gh-profile-link,
  .gh-profile-link span {
    color: var(--gh-btn-text);
  }

  .gh-profile-link {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    min-block-size: 40px;
    padding: 0.45rem 0.95rem;
    border-radius: 8px;
    background-color: var(--gh-btn-bg);
    color: var(--gh-btn-text);
    font-size: 0.9rem;
    font-weight: 600;
    text-decoration: none;
    transition: opacity 0.15s ease, transform 0.15s ease;
  }

  .gh-profile-link:hover,
  .gh-profile-link:hover span {
    color: var(--gh-btn-text);
    opacity: 0.9;
    text-decoration: none;
    transform: translateY(-1px);
  }

  .gh-repo-section {
    margin-block-start: 2rem;
  }

  .gh-repo-section-desc {
    color: var(--gh-muted-text);
    margin-block-end: 1rem;
  }

  .gh-repo-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1rem;
    align-items: stretch;
  }

  .gh-repo-card {
    display: grid;
    grid-template-rows: auto 1fr auto;
    gap: 0.6rem;
    min-inline-size: 0;
    padding: 1.1rem 1.2rem;
    border-radius: 10px;
    background-color: var(--gh-card-bg);
    border: 1px solid var(--gh-card-border);
    box-shadow: var(--gh-card-shadow);
    color: var(--global-text-color);
    text-decoration: none;
    transition: border-color 0.15s ease, box-shadow 0.15s ease, transform 0.15s ease;
  }

  .gh-repo-card:hover {
    border-color: var(--gh-card-border-hover);
    box-shadow: var(--gh-card-shadow-hover);
    color: var(--global-text-color);
    text-decoration: none;
    transform: translateY(-2px);
  }

  .gh-profile-link:focus-visible,
  .gh-repo-card:focus-visible {
    outline: 2px solid var(--global-theme-color);
    outline-offset: 3px;
  }

  .gh-repo-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.6rem;
    min-inline-size: 0;
  }

  .gh-repo-title-wrap {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    min-inline-size: 0;
  }

  .gh-repo-icon {
    color: var(--global-theme-color);
    flex-shrink: 0;
  }

  .gh-repo-name {
    font-weight: 700;
    font-size: 1.02rem;
    color: var(--global-theme-color);
    overflow-wrap: anywhere;
  }

  .gh-repo-ext {
    font-size: 0.8rem;
    color: var(--gh-muted-text);
    flex-shrink: 0;
  }

  .gh-repo-desc {
    margin: 0;
    font-size: 0.92rem;
    line-height: 1.48;
    color: var(--global-text-color);
  }

  .gh-repo-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    padding-block-start: 0.25rem;
    font-size: 0.84rem;
    color: var(--gh-muted-text);
  }

  .gh-repo-lang,
  .gh-repo-metrics,
  .gh-repo-metric {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
  }

  .gh-repo-metrics {
    gap: 0.75rem;
    margin-inline-start: auto;
  }

  .gh-lang-dot {
    inline-size: 0.65rem;
    block-size: 0.65rem;
    border-radius: 50%;
    background-color: #8b949e;
    flex-shrink: 0;
  }

  .gh-lang-tex { background-color: #3d6117; }
  .gh-lang-python { background-color: #3572a5; }
  .gh-lang-mathematica,
  .gh-lang-wolfram-language { background-color: #dd1100; }
  .gh-lang-julia { background-color: #a270ba; }
  .gh-lang-html { background-color: #e34c26; }

  @media (forced-colors: active) {
    .gh-profile-card,
    .gh-repo-card,
    .gh-profile-link {
      border: 1px solid CanvasText;
      box-shadow: none;
    }

    .gh-lang-dot {
      border: 1px solid CanvasText;
    }
  }
---

<div class="gh-repositories-page">
  {% if site.data.repositories.github_users %}
  <h2 id="github-profile">GitHub Profile</h2>
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
  {% endif %}

{% if site.data.repositories.repo_groups %}
{% for group in site.data.repositories.repo_groups %}

  <section class="gh-repo-section">
    <h2>{{ group.title }}</h2>
    {% if group.description %}
      <p class="gh-repo-section-desc">{{ group.description }}</p>
    {% endif %}
    <div class="gh-repo-grid">
      {% for repo in group.repos %}
        {% include repository/repo.liquid repository=repo %}
      {% endfor %}
    </div>
  </section>
  {% endfor %}
  {% endif %}

{% if site.data.repositories.github_repos %}

  <section class="gh-repo-section">
    <h2>GitHub Repositories</h2>
    <div class="gh-repo-grid">
      {% for repo in site.data.repositories.github_repos %}
        {% include repository/repo.liquid repository=repo %}
      {% endfor %}
    </div>
  </section>
  {% endif %}
</div>

<script>
  (function () {
    const CACHE_KEY = "gh_repos_cache_v2";
    const CACHE_TTL_MS = 15 * 60 * 1000;
    const profileEl = document.querySelector("[data-gh-user]");
    const username = profileEl ? profileEl.getAttribute("data-gh-user") : null;
    if (!username) return;

    function applyUserData(user) {
      if (!user || !profileEl) return;
      const avatar = profileEl.querySelector(".gh-profile-avatar");
      if (avatar && user.avatar_url) avatar.src = user.avatar_url;
      const setField = (name, value) => {
        const el = profileEl.querySelector('[data-gh-field="' + name + '"]');
        if (el && value !== null && value !== undefined && value !== "") el.textContent = value;
      };
      setField("name", user.name || user.login);
      setField("bio", user.bio);
      setField("company", user.company);
      setField("location", user.location);
      setField("public_repos", user.public_repos);
      setField("followers", user.followers);
      setField("following", user.following);
    }

    function applyReposData(repos) {
      if (!Array.isArray(repos)) return;
      const byName = new Map(repos.map((r) => [r.full_name.toLowerCase(), r]));
      document.querySelectorAll("[data-gh-repo]").forEach((card) => {
        const key = (card.getAttribute("data-gh-repo") || "").toLowerCase();
        const data = byName.get(key);
        if (!data) return;
        const desc = card.querySelector('[data-gh-repo-field="description"]');
        if (desc && data.description) desc.textContent = data.description;
        const stars = card.querySelector('[data-gh-repo-field="stars"]');
        if (stars && typeof data.stargazers_count === "number") stars.textContent = data.stargazers_count;
        const forksWrap = card.querySelector('[data-gh-repo-field="forks-wrap"]');
        const forks = card.querySelector('[data-gh-repo-field="forks"]');
        if (forksWrap && forks && typeof data.forks_count === "number") {
          forks.textContent = data.forks_count;
          forksWrap.classList.toggle("d-none", data.forks_count === 0);
        }
        const langWrap = card.querySelector('[data-gh-repo-field="language-wrap"]');
        const langEl = card.querySelector('[data-gh-repo-field="language"]');
        const dotEl = card.querySelector('[data-gh-repo-field="language-dot"]');
        if (langWrap && langEl && data.language) {
          langEl.textContent = data.language;
          langWrap.classList.remove("d-none");
          if (dotEl) {
            dotEl.className = "gh-lang-dot gh-lang-" + data.language.toLowerCase().replace(/\s+/g, "-");
          }
        }
      });
    }

    try {
      const cached = JSON.parse(sessionStorage.getItem(CACHE_KEY) || "null");
      if (cached && cached.ts && Date.now() - cached.ts < CACHE_TTL_MS) {
        applyUserData(cached.user);
        applyReposData(cached.repos);
        return;
      }
    } catch (_) {}

    Promise.all([
      fetch("https://api.github.com/users/" + encodeURIComponent(username)).then((r) => (r.ok ? r.json() : null)),
      fetch("https://api.github.com/users/" + encodeURIComponent(username) + "/repos?per_page=100").then((r) =>
        r.ok ? r.json() : null
      ),
    ])
      .then(([user, repos]) => {
        if (user) applyUserData(user);
        if (repos) applyReposData(repos);
        if (user || repos) {
          try {
            sessionStorage.setItem(CACHE_KEY, JSON.stringify({ ts: Date.now(), user, repos }));
          } catch (_) {}
        }
      })
      .catch(() => {});
  })();
</script>
