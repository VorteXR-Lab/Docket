# Docket — Legal Client Interview Practice

Live at **https://vortexr-lab.github.io/Docket/**

A recreation of the "Legal Client Interview Simulator" AI Studio app: pick a legal
scenario, interview an AI-played client through a chat interface, then get a
graded performance report. This version talks to **any OpenAI-compatible chat
server** instead of Google's Gemini API — built for a local **Lemonade Server**
reached over **Tailscale**, so no cloud API key is required.

## What's different from the original AI Studio app

- **Local-first AI**: point it at `http://localhost:8000/api/v1` (or any
  OpenAI-compatible endpoint) in Settings, instead of a hardcoded Gemini key.
- **Fixed the grading hang**: the original app's "Finish Conversation" button
  could spin on "Adjudicating Performance…" forever if the AI call stalled.
  Every request here (`src/services/aiClient.ts`) runs under an
  `AbortController` timeout (default 45s, configurable in Settings), so a
  dead connection always surfaces as an error instead of freezing the UI.
- **Tolerant JSON parsing**: local/smaller models are less reliable than
  Gemini at strictly following a JSON schema. `extractJson()` salvages JSON
  from code fences or stray text before falling back to a safe default.
- Everything else — scenario picker, chat, grading rubric, dark mode,
  download/email report — mirrors the original.

## 1. Run it locally

```bash
npm install
npm run dev
```

Open the printed `localhost` URL, click **AI server settings**, and set:

- **Server base URL** — where your OpenAI-compatible server lives, e.g.
  `http://localhost:8000/api/v1` for a same-machine Lemonade Server.
- **Model name** — whatever model Lemonade has loaded (check with
  `lemonade-server status` or the Lemonade UI).
- **API key** — leave blank unless your server requires one.

Click **Test connection** to confirm it works before starting an interview.

## 2. Set up Lemonade Server

Install and run [Lemonade Server](https://lemonade-server.ai/) (AMD's local
LLM server) on the machine you want doing inference. By default it exposes an
OpenAI-compatible API — confirm the exact port/path for your installed
version (recent builds default to `http://localhost:8000/api/v1` or
`http://localhost:13305/api/v1`) and set that in this app's Settings.

## 3. Reach it remotely over Tailscale (for GitHub Pages)

GitHub Pages serves over **HTTPS**. A browser will block a page loaded over
HTTPS from calling a plain **HTTP** address (this is "mixed content"), which
a raw Tailscale IP (`http://100.x.x.x:8000`) will hit. The reliable fix:

```bash
# On the machine running Lemonade Server:
tailscale funnel 8000
```

This gives you a public `https://your-device.your-tailnet.ts.net` URL that
proxies to your local server over real HTTPS — no mixed-content issues, and
it works for anyone (e.g. a lecturer) without them needing to be on your
tailnet. Put that URL (plus `/api/v1`) into Settings as the base URL.

**CORS**: whatever server you point at needs to send
`Access-Control-Allow-Origin` for your GitHub Pages origin (or `*`) on its
responses, or the browser will block the request even if the URL is
reachable. Check Lemonade Server's docs/flags for enabling this if it isn't
on by default.

If you'd rather not deal with Funnel/CORS at all, an easier setup is: run
this site itself with `npm run dev` on the *same* machine as Lemonade (or on
your tailnet) and skip GitHub Pages for actual grading sessions — use GitHub
Pages purely to share a read-only build with your lecturer, and note that
"AI server settings" needs pointing at a reachable server to actually use it live.

## 4. Deploy to GitHub Pages

1. Create a repo named **`Docket`** under the **`vortexr-lab`** account and
   push this project to it.
2. `vite.config.ts` is already set to `base: '/Docket/'` to match — only
   change this if you rename the repo later.
3. In the repo: **Settings → Pages → Source → GitHub Actions**.
4. Push to `main` — `.github/workflows/deploy.yml` builds and deploys
   automatically. Your site will be live at
   `https://vortexr-lab.github.io/Docket/`.

Each visitor's AI server settings are stored in *their own browser's*
localStorage — the deployed site itself holds no server address or API key.

## Editing scenarios / grading rubric

- Scenarios (persona, hidden facts, jurisdiction) live in
  `src/data/scenarios.ts` — add a new object to the `SCENARIOS` array to add
  a scenario.
- The grading rubric prompt is in `src/services/interviewService.ts`
  (`buildAnalysisPrompt`) — tune wording, add fields, or adjust the max score
  there. Update `AnalysisMetrics` in `src/types.ts` if you add fields.

## Known limitations / good next tweaks

- No "resume session by ID" (the original had this; dropped here for scope —
  straightforward to add back with `sessionStorage` if you want it).
- Grading quality depends heavily on how well your local model follows
  instructions — smaller models may need a simplified rubric.
- No streaming responses (`stream: false`) — could be added for a snappier
  feel while an answer is generating.
