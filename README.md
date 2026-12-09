<h1 align="center">Akhilesh M T</h1>
<p align="center"><b>Backend engineer.</b> Mostly Go and Python, some JavaScript. I build APIs and keep the infra around them simple.</p>

<p align="center">
  <a href="https://labs.akhileshthykkat.in"><img src="https://img.shields.io/badge/Labs-0b0b10?style=for-the-badge&logo=flask&logoColor=white" alt="Labs"></a>
  <a href="https://blogs.akhileshthykkat.in"><img src="https://img.shields.io/badge/Blog-00a862?style=for-the-badge&logo=hashnode&logoColor=white" alt="Blog"></a>
  <a href="https://www.linkedin.com/in/akhilesh-m-t"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://drive.google.com/file/d/1vp60MrWp8xUIpP3FQGs5N0JZsX7uYhDz/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-555555?style=for-the-badge&logo=googledrive&logoColor=white" alt="Resume"></a>
  <a href="mailto:akhileshthykkat843@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## 🛰️ Query me

Click an endpoint to see the response.

<details open>
<summary><code>GET /me</code></summary>

```json
{
  "name": "Akhilesh M T",
  "role": "Backend engineer",
  "languages": ["Go", "Python", "TypeScript"],
  "focus": "APIs, with simple infra around them",
  "os": "Fedora"
}
```
</details>

<details>
<summary><code>GET /projects</code></summary>

```json
[
  { "name": "brag-tracker",   "lang": "TypeScript", "what": "Multi-tenant MCP server + OAuth 2.1 auth server on Cloudflare Workers" },
  { "name": "review-checker", "lang": "Go",         "what": "AI pull-request reviewer as a GitHub Action" },
  { "name": "sprig",          "lang": "C++",        "what": "Coding-agent mascot: one engine, native terminal + 10 KB WebAssembly" },
  { "name": "ez-mig",         "lang": "Go",         "what": "UX wrapper around golang-migrate with saved sessions" },
  { "name": "URL-Shortener",  "lang": "JavaScript", "what": "Shortener with click analytics, Redis caching and rate limits" },
  { "name": "Scrapper-agent", "lang": "Python",     "what": "Review scraper + RAG analysis with Playwright, ChromaDB and LLMs" },
  { "name": "fastapi-hoster", "lang": "Go",         "what": "One-command systemd + NGINX + TLS hosting for FastAPI apps" }
]
```
</details>

<details>
<summary><code>GET /stack</code></summary>

```json
{
  "languages": ["Go", "Python", "TypeScript", "JavaScript", "C++"],
  "backend":   ["FastAPI", "Django", "Express.js"],
  "frontend":  ["React", "Svelte", "Astro"],
  "databases": ["PostgreSQL", "SQLite", "Redis", "MongoDB"],
  "infra":     ["AWS", "Cloudflare Workers", "DigitalOcean", "Docker", "NGINX", "GitHub Actions"],
  "os":        ["Fedora"]
}
```
</details>

<details>
<summary><code>GET /contact</code></summary>

```json
{
  "email": "akhileshthykkat843@gmail.com",
  "linkedin": "https://www.linkedin.com/in/akhilesh-m-t",
  "labs": "https://labs.akhileshthykkat.in",
  "blog": "https://blogs.akhileshthykkat.in"
}
```
</details>

---

## 🔨 Projects

### [brag-tracker](https://github.com/AkhileshThykkat/brag-tracker) · ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
An achievement tracker that fills itself in. Coding agents log finished work through a remote **MCP server**, and a per-user dashboard turns it into résumé bullets and LinkedIn posts. Live at [bragger.online](https://bragger.online).

<details>
<summary>More</summary>

- Cloudflare Worker + D1, **multi-tenant**: every query is scoped to the signed-in user
- The Worker is its own **OAuth 2.1 authorization server** (dynamic client registration, PKCE, RFC 8414 / 9728 discovery), so Claude.ai, ChatGPT, Cursor and VS Code can all connect with one URL
- Google sign-in done in-worker, signed HS256 session cookies, admin block/delete
- Workers AI classifies every write and quarantines personal entries so they never reach an export
- Ports-and-adapters core: the same app also runs fully offline on SQLite (`pnpm local`), with Docker and self-hosting docs
- Contract, security and sync test suites in CI
</details>

### [review-checker](https://github.com/AkhileshThykkat/review-checker) · ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
AI pull-request review as a reusable GitHub Action. It pulls the PR diff from the GitHub API, sends it to any OpenAI-compatible LLM (DeepSeek, OpenRouter, Groq, Ollama…) and posts line-level, severity-tagged comments back on the PR.

```yaml
- uses: akhileshthykkat/review-checker@v1
  with:
    config: .review-checker.yaml
```

<details>
<summary>More</summary>

- Maps model line numbers to GitHub diff positions by parsing patch hunks
- Incremental re-reviews: remembers the last reviewed SHA, dedupes repeat findings, falls back to a full review after a force-push
- Stack-specific rule packs (Python backends, TS, React) auto-selected from the diff
- Per-file and per-run token budgets bound cost; strict config parsing rejects typos
- Non-blocking by design: comments only, CI never fails on findings
</details>

### [sprig](https://github.com/AkhileshThykkat/sprig) · ![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
A tiny sprout that shows what your coding agent is doing: thinking, busy, happy, error, asleep. One freestanding C++20 engine (no heap, no exceptions, no standard library) runs natively in the terminal and as a **10 KB WebAssembly** module in the browser. Hooks into Claude Code, Codex and pi.

### [ez-mig](https://github.com/AkhileshThykkat/ez-mig) · ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
A UX wrapper around golang-migrate. Save a DB connection and migrations path once as a named session, then stop copy-pasting connection strings.

```bash
# the old way
migrate -path ./migrations -database "postgres://user:pass@localhost:5432/app?sslmode=disable" up

# the ez way
ez-mig up --db app
```

### [URL-Shortener](https://github.com/AkhileshThykkat/URL-Shortener) · ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
Express + PostgreSQL URL shortener with Google sign-in, per-link click analytics (unique visitors, device, OS, daily totals), Redis read-through caching with invalidation on every click, and per-route rate limits. Dockerised, documented with Swagger.

### [Scrapper-agent](https://github.com/AkhileshThykkat/Scrapper-agent) · ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
Give it a company name: it browses Google, Trustpilot, G2, Capterra and Reddit with Playwright, embeds the reviews into ChromaDB, and has an LLM (Ollama, OpenAI or Anthropic) group pain points and sentiment into an HTML/PDF report.

### [fastapi-hoster](https://github.com/AkhileshThykkat/fastapi-hoster) · ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
An interactive CLI that takes a FastAPI app from a folder to HTTPS: systemd unit, UFW rules, Let's Encrypt certificate, and a hardened NGINX reverse proxy.

---

## 🧰 Stack

| Layer | Tools |
|---|---|
| **Languages** | ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![Express](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white) |
| **Frontend** *(occasional)* | ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Svelte](https://img.shields.io/badge/Svelte-FF3E00?logo=svelte&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white) |
| **Infra** | ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white) ![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?logo=digitalocean&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![NGINX](https://img.shields.io/badge/NGINX-009639?logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) |
| **OS** | ![Fedora](https://img.shields.io/badge/Fedora-51A2DA?logo=fedora&logoColor=white) |

---

<p align="center">More experiments at <a href="https://labs.akhileshthykkat.in">labs.akhileshthykkat.in</a> · writing at <a href="https://blogs.akhileshthykkat.in">blogs.akhileshthykkat.in</a><br>
📬 <a href="mailto:akhileshthykkat843@gmail.com">akhileshthykkat843@gmail.com</a></p>
