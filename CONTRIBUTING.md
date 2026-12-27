# Contributing to Hint Hub

Thanks for helping. Bug fixes, features, documentation and design improvements are all welcome.

## Set up

You need Node.js 20 or higher.

1. Fork the repository on GitHub, then clone your fork:

   ```bash
   git clone https://github.com/<your-username>/Hint-Hub.git
   cd Hint-Hub
   npm ci
   cp .env.example .env
   npm run dev
   ```

2. Open http://localhost:8080.

Add your own OpenRouter key to `.env` if you are working on the AI features. The LeetCode proxy in `api/` also needs `vercel dev`; the README explains how to run it.

The default Firebase and Supabase settings point at the live project. Don't run bulk writes, schema changes or load tests against them. Use your own projects for that kind of work.

## Find your way around

| Path | Contents |
| --- | --- |
| `src/pages` | One file per screen |
| `src/components` | Shared UI |
| `src/lib` | OpenRouter, Firebase, Supabase and LeetCode clients |
| `api` | Vercel function that proxies LeetCode |

## Make a change

1. Pick an [open issue](https://github.com/shubhamk0205/Hint-Hub/issues) and comment that you are taking it. For a large change, open an issue first so we can agree on the approach.
2. Create a branch from `main`.
3. Keep the pull request to one topic.
4. Run `npm run build`. CI runs it too, and it must pass.
5. Run `npm run lint` and don't add new problems. The existing code still has some, so a clean result isn't required yet.
6. Open a pull request that says what changed and how you tested it. Add screenshots for UI changes.

Never commit `.env` or an API key. Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

By contributing, you agree that your work is licensed under the [MIT License](LICENSE) and that you will follow the [Code of Conduct](CODE_OF_CONDUCT.md).
