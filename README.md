# rig

Keeps a lane's lights on while nobody is in it. When agents work overnight, the person who owns
the lane needs three answers in the morning without reading logs: is it alive, what state is it
in, and what ran. rig answers each with one page:

- **beat**: a heartbeat every minute, written to a file anyone can read ([`src/heartbeat.ts`](src/heartbeat.ts))
- **show**: a status board at `/`, readable in under a minute ([`src/status.ts`](src/status.ts))
- **digest**: the night's run log turned into a breakfast read at `/digest/:night`, and as JSON at `/api/digest/:night` ([`src/digest/`](src/digest))

Small on purpose: not a scheduler, not a dashboard product, no database ([`docs/vision.md`](docs/vision.md)).

```sh
cp .env.example .env   # set LANE_MARKER
pnpm install
pnpm dev               # http://localhost:8787
```

## Design decisions

Each one is an ADR in [`docs/adr/`](docs/adr):

- **Server-rendered JSX, no client JS** ([0001](docs/adr/0001-server-rendered-jsx-no-client-js.md)). The pages are read in a browser, in a screenshot, or by an agent fetching the HTML, and all three must see the same thing. Hono with `hono/jsx`, one inline stylesheet.
- **Plans are files, work is issues** ([0002](docs/adr/0002-plans-are-files-work-is-issues.md)). Plans in chat vanish with the session, and one big issue gets worked top to bottom by a single agent. A plan is a reviewed file, split into issues that one worker each picks up.
- **Previews are public and short-lived** ([0003](docs/adr/0003-previews-are-public-and-short-lived.md)). Written after a preview with lane data stayed public for two days because cleaning it up was nobody's issue. Every preview now has an owner and an expiry.
- **Issues on GitHub, or as files** ([0004](docs/adr/0004-issues-on-github-or-as-files.md)). Some lanes can't reach GitHub's API, so the same issue shape can live in `docs/issues/` instead of falling back to chat.

## How it was built

Every feature went plan → issues → one agent worker per issue → closing comment, as described in [`AGENTS.md`](AGENTS.md). Finished plans with their issue lists are in [`docs/plans/done/`](docs/plans/done).

## Tests

```sh
pnpm test        # vitest: status board, digest reader, digest routes
pnpm typecheck
```

CI runs both on every push ([`.github/workflows/test.yml`](.github/workflows/test.yml)).
