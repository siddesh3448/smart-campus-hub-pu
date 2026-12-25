# Copilot Instructions — Smart Campus Hub PU

Follow these strict rules for all code, suggestions, and edits in this repository.

## 1. Strict AI Model Policy (Gemma 4 Only)
All app runtime AI calls **MUST** exclusively use Google DeepMind Gemma 4 models via `@google/genai`:
- **`gemma-4-26b-a4b-it`**: Multimodal doubt solving (text + images).
- **`gemma-4-31b-it`**: Syllabus + PYQ exam-crunch roadmap JSON generation.

## 2. Forbidden Models & Fallbacks
**NEVER** use, suggest, or fall back to any non-Gemma model in app code, including:
- `gemini-2.5-flash`
- `gemini-pro`
- `gemini-live`
- `hydrogen`
- Any other non-Gemma model

On API errors or rate limits, handle the failure explicitly or retry the exact same Gemma 4 model—never switch to a fallback model.

## 3. Tech Stack & Layout
- `/web`: React (Vite) + Tailwind CSS deployed on Cloudflare Pages.
- `/worker`: Cloudflare Workers + D1 SQLite API backend.
- `/seed-data`: Seed datasets for syllabus, PYQs, and D1 initialization.
- `/.github`: GitHub metadata and assistant instructions.

## 4. API Keys & Security
- Store and access the API key **exclusively server-side** in the Cloudflare Worker via `env.GEMINI_API_KEY`.
- Never place API keys in `/web`, `VITE_*` variables, client-side requests, logs, or committed config files.
- Route all `@google/genai` calls through `/worker`.
