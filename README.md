# Prepify

An interview practice app with a voice-enabled AI interviewer. Give it a role, company, resume, and job description; answer its questions and review the feedback afterward.

## Run locally

Requires Node.js and configured Supabase, LiveKit, and Tavus credentials. Copy the example environment file and fill in the values from your service accounts.

```bash
npm install
cp .env.example .env
npm run dev
```

Vite prints the local URL. Keep the values in `.env` private; do not commit API keys or secrets.
