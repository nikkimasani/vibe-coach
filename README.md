# Vibe Coach

A pocket coach for building apps with AI: model picker, task scoper, kickoff prompts, context window health check, per-project security checklist, tools guide and short coding lessons.

Everything runs in the browser. Progress is saved in localStorage. No API keys or backend.

## Deploy
Vercel: import the repo, no build settings.

## Progress sync
Progress syncs through the API in the Cloudflare copy of this app (`vibe-coach-cloudflare` repo, `worker.js`). Nothing extra to set up on Vercel.
