# QSS Parent Committee — Gemini handoff

Shareable pack for another agent or teammate: what was built, how Gemini is wired, how to run it again, and how to recreate the assistant in Gemini chat (Gems).

There is **no separate “Gemini Marketplace” product** in this project. Access is through:

- [Google AI Studio](https://aistudio.google.com/) (API keys)
- the **Gemini API** (`generativelanguage.googleapis.com`)
- optionally **Gemini Gems** in [gemini.google.com](https://gemini.google.com) (custom chat + uploaded knowledge files)

---

## 1. Project identity

| Item | Value |
| --- | --- |
| Repo | https://github.com/marcondy/QssLLM |
| Live site today | https://marcondy.github.io/QssLLM/ (**GitHub Pages** — this is what was actually shipped) |
| Purpose | QSS Parent Committee knowledge base: parents ask questions; answers **only** from published files |
| Source of truth | `main` (includes multi-turn chat from PR #7) |
| Wiki skill | `.agents/skills/karpathy-llm-wiki/SKILL.md` |
| Cloudflare | **Not deployed yet.** Workers/Pages were discussed as the better chat host (hidden Gemini key + streaming). No `wrangler` config or Worker exists in this repo today. |

**Important:** some agent VMs may still be on an old branch. Always:

```bash
git fetch origin main
git checkout -B work origin/main
```

---

## 2. What was already done (shipped on `main`)

### Merged PRs

| PR | What |
| --- | --- |
| #1–#2 | Document-grounded KB + GitHub Pages UI |
| #3 | Failed inbox uploads kept visible; Gemini key paste normalization |
| #4 | CI fixes; default model toward `gemini-3.8-flash` |
| #5 | Cross-language retrieve (EN/FR asks can hit Arabic law docs) |
| #6 | Parents landing (ask-first, About / Mission / Current work, school-uniform theme) |
| #7 | Multi-turn chat thread, history to Gemini, ask-language fallbacks, `sessionStorage` |

### Data already ingested

- `sources/committee/QSS_Laws_Parents_Committees.docx`
- `raw/committee/2026-11-09-qss_laws_parents_committees.md` (~26k chars of Arabic laws text)
- `wiki/index.md`, `wiki/log.md`
- Editable current work: `site/content.json`
- Hero asset: `site/assets/uniform.jpg`

### How Gemini is used (two places)

#### A. Ingest / compile (GitHub Actions)

- Code: `scripts/qss/gemini.py`, `scripts/ingest.py`, `scripts/qss/compile.py`
- Env: `GEMINI_API_KEY`, optional `GEMINI_MODEL`
- Endpoint: `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`
- Header: `x-goog-api-key`
- Default model on `main`: **`gemini-3.8-flash`** (fallback `gemini-flash-latest`)

#### B. Ask UI (browser on GitHub Pages)

- Code: `site/js/app.js`, `site/js/ground.js`, `site/js/retrieve.js`
- Build writes the key into published `dist/config.js` from the GitHub secret (`scripts/build_site.py`)
- Browser ranks passages, then calls Gemini with system prompt + `<documents>` + `<question>`
- Multi-turn: capped history; documents only on the latest turn
- Limit: 20 written answers per browser per day (`localStorage`)
- If no key: short message + passages — no invented answer

### System prompt contract

Lives in `site/js/ground.js`:

- Answer **only** from passages inside `<documents>`
- No outside knowledge / guessing
- Passages may be another language than the question — answer in the **ask language**
- No child/family PII
- End with `CITATIONS: path1, path2` or `CITATIONS: none`

---

## 3. How to access / configure Gemini

### A. API key (what this repo uses)

1. Open [Google AI Studio](https://aistudio.google.com/).
2. Create or open an API key.
3. Prefer **no billing** while the key is exposed in static Pages `config.js`.
4. Restrict the key to the **Generative Language API**.
5. HTTP referrer allowlist **while the key is still in the Pages browser bundle** (from README):
   - `https://marcondy.github.io/*`
   - `http://127.0.0.1:8765/*` (local preview)
   - After a Cloudflare Worker cutover, prefer an **unrestricted or server-only** key stored as a Cloudflare secret (not a browser referrer key).
6. Store the value for today’s pipeline in GitHub:
   - Repository secret **`GEMINI_API_KEY`**
   - Optional repository variable **`GEMINI_MODEL`** (default `gemini-3.8-flash`)
7. For Cloudflare later: same key name as a **Worker/Pages secret** (Wrangler / dashboard). Do not put it in client JS.
8. Cursor may also hold a personal app secret named `GEMINI_API_KEY`. Manage at [Apps → App Secrets](https://cursor.com/dashboard/apps/security/secrets).

**Never paste the key into chat, commits, or this file.**

### B. Gemini chat ≈ Gems (consumer app)

To recreate this assistant **inside Gemini chat** (not the website):

1. Go to [gemini.google.com](https://gemini.google.com).
2. **Settings → Gems → New Gem**.
3. Name it e.g. `QSS Parent Committee`.
4. Paste the Gem instructions in [section 6](#6-copy-paste-gem-instructions).
5. Under **Knowledge → Add files**, upload:
   - `raw/committee/2026-11-09-qss_laws_parents_committees.md`
   - any other published `raw/` / `wiki/` pages you want the Gem to use
6. Save, then chat with that Gem.

**Limits vs the website:** Gems do not run this repo’s retrieval code, cross-language synonym expansion, daily quota, or Pages UI. They are a parallel consumer chat with uploaded files + instructions.

### C. AI Studio prompt (developer playground)

1. [aistudio.google.com](https://aistudio.google.com/) → new prompt.
2. System instruction = same contract as `SYSTEM_PROMPT` in `site/js/ground.js`.
3. User message shape:

```text
<documents>
<passage path="..." title="..." heading="...">
...text...
</passage>
</documents>
<question>
...parent question...
</question>
```

4. Use **Get code** if you need API snippets — this repo already wraps that in `scripts/qss/gemini.py` and `site/js/ground.js`.

---

## 4. How to run the pipeline again

```bash
# 1. Use latest main
git fetch origin main && git checkout -B work origin/main

# 2. Add a public document
# Drop PDF / DOCX / MD / HTML / CSV / text into inbox/
# (or inbox/regulations/ for the regulations topic)

# 3. Local tools
pip install -r requirements.txt
# optional: export GEMINI_API_KEY from your secrets UI (not from chat)

# 4. Ingest + preview
python3 scripts/ingest.py
python3 scripts/preview.py          # http://127.0.0.1:8765/
# or: python3 scripts/preview.py --demo

# 5. Tests
python3 -m unittest discover -s tests -v
node --test tests/*.mjs

# 6. Ship: commit to main → workflow "Publish knowledge base"
# Actions uses secrets.GEMINI_API_KEY and vars.GEMINI_MODEL
```

**Pages setup (human, once):** repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.

Workflow file: `.github/workflows/publish.yml`.

---

## 5. Hosting reality check (GitHub vs Cloudflare)

| Layer | What exists now | Preferred next step |
| --- | --- | --- |
| Document inbox / ingest / wiki compile | **GitHub** + Actions (`publish.yml`) | Keep on GitHub |
| Public chat UI | **GitHub Pages** static site; Gemini key injected into `config.js` | Move chat to **Cloudflare** |
| Chat API / streaming / secret key | None (browser calls Gemini directly) | **Cloudflare Worker** `POST /api/chat` (SSE), `GEMINI_API_KEY` as a Cloudflare secret |

**Correction for handoff readers:** this project did **not** ship on Cloudflare. Early design notes considered Workers, then stayed on Pages for “all free on GitHub.” Later “best experience” planning preferred a Worker (or Fly.io) so the key is not in the browser. If the team wants Cloudflare specifically, implement:

1. Cloudflare Worker (or Pages Functions) that streams Gemini with server-side key.
2. Serve the ChatGPT-style SPA from Cloudflare Pages (or same Worker static assets).
3. Leave GitHub for `inbox/` → ingest → `raw/` / `wiki/` / `corpus.json`.
4. Point the custom domain at Cloudflare; optionally redirect GitHub Pages.

Self-hosted Ollama on a cheap VPS is **not** the recommended first path for Arabic legal text without a GPU.

---

## 6. Copy-paste Gem instructions

Use this as the Gem’s instructions, then attach the laws `.md` / `.docx` (and other published pages) as Knowledge:

```text
You are the QSS Parent Committee document assistant for Al Qualaa / QSS parents.

Answer only from the knowledge files attached to this Gem (committee laws, rules, published notes). Do not use outside knowledge or guess.

If the files do not answer, say so clearly. Do not invent rules.

Passages may be in Arabic while the question is in English or French — answer in the same language as the question, translating only what the files say.

Do not discuss a specific child or family. Do not repeat phone numbers, addresses, or private details.

Be warm, plain, and short. Prefer citing which document or section you used.
```

---

## 7. Layout cheat sheet

| Path | Role |
| --- | --- |
| `inbox/` | Drop new public documents here |
| `sources/` | Original upload kept after ingest |
| `raw/` | Immutable markdown copy |
| `wiki/` | Compiled pages, index, log |
| `site/` | Pages / chat UI |
| `scripts/qss/gemini.py` | Server-side Gemini client for ingest |
| `site/js/ground.js` | Browser Gemini prompt + parsing |
| `site/js/retrieve.js` | Passage ranking / cross-language fallback |
| `docs/GEMINI_HANDOFF.md` | This handoff |

---

## 8. What another agent should not do

- Paste, commit, or log `GEMINI_API_KEY`
- Enable Google Search grounding (intentionally off)
- Answer outside published files
- Assume a local checkout equals `main` without fetching

---

## 9. Quick links

- Repo: https://github.com/marcondy/QssLLM
- Live Pages site: https://marcondy.github.io/QssLLM/
- AI Studio: https://aistudio.google.com/
- Gemini app / Gems: https://gemini.google.com/
- Cursor App Secrets: https://cursor.com/dashboard/apps/security/secrets
- Gems help: https://support.google.com/gemini/answer/15146780
- Cloudflare dashboard: https://dash.cloudflare.com/ (Worker not created in this repo yet)
