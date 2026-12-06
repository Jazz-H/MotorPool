## Purpose & direction

**For:** Jazz first; also a shareable template anyone can "Make It Yours" (BACKLOG: shareable, portfolio-worthy).
**Job:** one local-first hub for the vehicles she owns (the Garage) and the next build she's shopping for (the Car Build).
**Direction:** Accounts Phase 4 (more sign-in providers, avatars, delete-account); the portfolio story; real car
candidates and photos in place of the sample build (BACKLOG.md). Beyond that: unknown.
**Never:** require an account or a backend to work; send data off the device unless she signs in (or uses her own AI
key); a build step it doesn't need.
**Constraints:** static files on GitHub Pages (`.nojekyll`), one `index.html` with inline script and styles, plain
`localStorage`, optional Supabase via `config.js` (keys empty today), bring-your-own Anthropic key, offline via `sw.js`.

Layout: By-Feature (target; today everything is in `index.html`, not split yet: Areas Garage, Car Build, Profiles)

## Agent skills

Matt Pocock's skills come from the `mattpocock-skills` plugin (`claude-plugins-official`), turned on for every Claude Code session in this repo by `.claude/settings.json`; it updates itself.

### Issue tracker

Issues and specs live in this repo's GitHub Issues (gh CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root, created only when a term or decision gets settled. See `docs/agents/domain.md`.
