# School SaaS Frontend

The Next.js 16 web app (Tailwind 4, shadcn/ui) for school-saas. This repo is the `web/` submodule of
[school-saas-ALL](https://github.com/Ahorsode/school-saas-ALL). The ALL repo holds the
requirements, the build plan, AGENTS.md (the architecture rules ARC-01 to ARC-09) and the full setup guide.

```powershell
npm ci
Copy-Item .env.example .env.local
npm run dev -- -p 3001   # http://localhost:3001
```

Checks: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`.
Only public values go in `.env.local`. Secrets stay in the backend (ARC-01, ARC-03).
