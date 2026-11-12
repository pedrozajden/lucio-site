# Site do Dr. Lúcio: como publicar

Veio da memória das sessões (trazido para cá em 2026-11-12).

- Git repo is only `site-novo/` (parent folder is not a repo) → github.com/pedrozajden/lucio-site, branch `main`. Backup branch `backup/versao-publicada-2026-10-13`.
- Push to `main` auto-deploys to BOTH: Cloudflare Pages project `lucio-site` (lucio-site.pages.dev, build `pnpm build`, output `dist`) and the older Worker `lucio-site` (lucio-site.pedrozajden.workers.dev).
- Production URL: https://psiquiatra.drluciomoreira.com.br — CNAME `psiquiatra` → `lucio-site.pages.dev` at Registro.br (DNS stays at Registro.br, advanced mode). Added 2026-10-15.
- The OLD site (www.drluciomoreira.com.br, apex A records, `lp.` A record, `www` CNAME s.multiscreensite.com) must never be touched — user was emphatic.
- Cloudflare dashboard edits are done via the built-in browser after the user logs in (wrangler is not authenticated).
- `pnpm` is not on PATH; use `corepack pnpm build` / `corepack pnpm preview --port 4329` (Node 24).
