# Smart Campus Hub PU — Project Rules

## Repository Structure
- `/web` — Frontend: React (Vite) + Tailwind CSS, deployed on Cloudflare Pages
- `/worker` — Backend: Cloudflare Workers + D1 SQLite
- `/seed-data` — Seed data for local development and D1 initialization
- `/.github` — Repository configuration and assistant instructions

## Strict AI Model Rules
1. **Gemma 4 Only at Runtime**: All app runtime AI calls **MUST** exclusively use Google DeepMind Gemma 4 models via the `@google/genai` SDK:
   - `gemma-4-26b-a4b-it` — Multimodal doubt solving (text + images)
   - `gemma-4-31b-it` — Syllabus + PYQ exam-crunch roadmap JSON generation
2. **Forbidden Models & Fallbacks**: **NEVER** use, import, reference, or fall back to:
   - `gemini-2.5-flash`
   - `gemini-pro`
   - `gemini-live`
   - `hydrogen`
   - Any other non-Gemma model in app code
   If a Gemma 4 call fails, return a proper error response or retry the **same** Gemma 4 model—do not silently fall back to another model.

## Architecture & Stack
- **Frontend (`/web`)**: React (Vite) + Tailwind CSS on Cloudflare Pages. No direct calls to the AI SDK or external AI endpoints from the browser.
- **Backend (`/worker`)**: Cloudflare Workers + D1 SQLite. All AI requests and database operations go through the Worker.

## Security & Secrets
- **Server-Side API Key Only**: Keep all AI API keys strictly server-side in Cloudflare Worker secrets/bindings as `env.GEMINI_API_KEY`.
- Never expose `GEMINI_API_KEY` in `/web`, `VITE_*` environment variables, client bundles, committed files, or logs.
