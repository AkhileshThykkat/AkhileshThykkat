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
  "languages": ["Go", "Python", "JavaScript"],
  "focus": "APIs, with simple infra around them",
  "os": "Fedora"
}
```
</details>

<details>
<summary><code>GET /projects</code></summary>

```json
[
  { "name": "review-checker", "lang": "Go",         "what": "AI pull-request reviewer as a GitHub Action" },
  { "name": "ez-mig",         "lang": "Go",         "what": "UX wrapper around golang-migrate" },
  { "name": "pixel-port",     "lang": "JavaScript", "what": "Claude Design output to a production site, with visual diffs" },
  { "name": "fastapi-helmet", "lang": "Python",     "what": "Security-headers middleware for FastAPI, on PyPI" },
  { "name": "CronHive",       "status": "in_progress", "what": "Self-hostable HTTP job scheduler" }
]
```
</details>

<details>
<summary><code>GET /stack</code></summary>

```json
{
  "languages": ["Python", "JavaScript", "Go"],
  "backend":   ["FastAPI", "Django", "Express.js"],
  "frontend":  ["React", "Svelte", "Astro"],
  "databases": ["PostgreSQL", "MongoDB", "SQLite"],
  "infra":     ["AWS", "DigitalOcean", "Docker", "NGINX", "GitHub Actions"],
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

### [review-checker](https://github.com/AkhileshThykkat/review-checker) · ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
AI-powered pull request review as a reusable GitHub Action. On every PR it pulls the diff from the GitHub API, sends it to any OpenAI-compatible LLM (DeepSeek, OpenRouter, Groq, Ollama…) and posts line-level, severity-tagged comments back on the PR.

```yaml
- uses: akhileshthykkat/review-checker@v1
  with:
    config: .review-checker.yaml
```

<details>
<summary>More</summary>

- Stack-specific rule packs (Python backends, JS/TS, React), auto-selected from the files in the diff
- Token budget caps per file and per run to bound cost
- Non-blocking by design: comments only, CI never fails on findings
</details>

### [ez-mig](https://github.com/AkhileshThykkat/ez-mig) · ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
A UX wrapper around golang-migrate for lazy people. Save a DB connection and migrations path once as a named session, then stop copy-pasting connection strings.

```bash
# the old way
migrate -path ./migrations -database "postgres://user:pass@localhost:5432/app?sslmode=disable" up

# the ez way
ez-mig up --db app
```

### [pixel-port](https://github.com/AkhileshThykkat/pixel-port) · ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
An agent skill and CLI that ports an executable Claude Design (HTML/CSS/JS) into a production site: CSS design tokens, a plan gate, and a pixelmatch visual diff against the original. Targets Astro, static Next.js or plain HTML.

```bash
npx pixel-port init --framework astro
npx pixel-port diff <slug>
```

### [fastapi-helmet](https://github.com/AkhileshThykkat/fastapi-helmet) · ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
A helmet.js alternative for FastAPI: security middleware you can install from PyPI.

```bash
pip install fastapi-helmet
```

### CronHive · 🟡 in progress
A self-hostable HTTP job scheduler.

---

## 🧰 Stack

| Layer | Tools |
|---|---|
| **Languages** | ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![Express](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white) |
| **Frontend** *(occasional)* | ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Svelte](https://img.shields.io/badge/Svelte-FF3E00?logo=svelte&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) |
| **Infra** | ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?logo=digitalocean&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![NGINX](https://img.shields.io/badge/NGINX-009639?logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) |
| **OS** | ![Fedora](https://img.shields.io/badge/Fedora-51A2DA?logo=fedora&logoColor=white) |

---

<p align="center">More experiments at <a href="https://labs.akhileshthykkat.in">labs.akhileshthykkat.in</a> · writing at <a href="https://blogs.akhileshthykkat.in">blogs.akhileshthykkat.in</a><br>
📬 <a href="mailto:akhileshthykkat843@gmail.com">akhileshthykkat843@gmail.com</a></p>
