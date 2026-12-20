# gedion-soil-intelligence-ai

Target link: https://gedion-soil-intelligence-ai.vercel.app (name the GitHub repository and the Vercel project `gedion-soil-intelligence-ai`; if taken, try `gedion-soil-ai`).


Files: `index.html` (the app) and `api/chat.js` (AI proxy; the API key never reaches the browser).

## Deploy on Vercel (free)
1. Put this folder in a GitHub repository (or use `npm i -g vercel` then `vercel` inside this folder).
2. On vercel.com choose **Add New → Project** and import the repo (no build settings needed). In "Project Name" type `gedion-soil-intelligence-ai`.
3. In **Settings → Environment Variables** add `ANTHROPIC_API_KEY` (from console.anthropic.com). Optional: `CLAUDE_MODEL`.
4. Redeploy. Your link looks like `https://your-project.vercel.app`. Add your own domain under **Settings → Domains**.

Without the key everything works except the "Ask AI" tab.

## Before you open it to the public
- Set a monthly spending limit in the Anthropic console.
- The proxy limits message size and history, but has no per-user rate limit. Add one (e.g. Vercel firewall rules or Upstash Ratelimit) if traffic grows.
- Test locally with `vercel dev`.
