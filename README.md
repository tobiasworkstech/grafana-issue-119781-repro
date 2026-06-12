# grafana-issue-119781 reproduction

Self-contained reproduction for [grafana/grafana#119781](https://github.com/grafana/grafana/issues/119781) — "LLM: Dashboard/Panel Title/Description generation is not working after update to 12.4".

The fix is proposed in [grafana/grafana#123233](https://github.com/grafana/grafana/pull/123233).

## Status

**Fix in review.** [grafana/grafana#123233](https://github.com/grafana/grafana/pull/123233) is open and active: a Grafana maintainer ([@sd2k](https://github.com/sd2k)) picked it up and requested a rebase, and the PR was rebased on `main` on **2026-06-12** with tests and typecheck passing. Awaiting final review/merge.

This repo spins up a clean Grafana **13.0.1** (still contains the bug) with the official `grafana-llm-app` plugin and a local Ollama model, so no external LLM API key is needed.

## Root cause (short version)

[grafana/grafana#117275](https://github.com/grafana/grafana/pull/117275) renamed `LiveChannelAddress.namespace` to `.stream`. [grafana/grafana#119108](https://github.com/grafana/grafana/pull/119108) added a back-compat fallback in the `@grafana/data` helpers, but `CentrifugeService.getChannel` in `public/app/features/live/centrifuge/service.ts` was still building the subscription id by hand:

```ts
const id = `${this.deps.namespace}/${addr.scope}/${addr.stream}/${addr.path}`;
```

Plugins that still construct `LiveChannelAddress` with the legacy `namespace` field — including `@grafana/llm` up to and including v1.0.8 (and therefore every Grafana release that ships it) — end up subscribed to a channel id like:

```
default/plugin/undefined/stream/chat-completions
```

The backend has no such channel, so the subscribe is never satisfied, and the frontend times out after 10s with "Failed to generate content using LLM".

The same breakage surfaces in the Pyroscope FlameGraph stream reported in the same issue.

## Prerequisites

- Docker + Docker Compose
- ~1 GB free disk (Ollama model is ~400 MB, Grafana image ~500 MB)

## Run

```bash
docker compose up
```

First boot pulls the `qwen2.5:0.5b` Ollama model and aliases it as `gpt-4.1-mini` / `gpt-4.1` so the `grafana-llm-app` health check passes. Takes ~30 s after the pull finishes.

Grafana: <http://localhost:3005> · admin / admin

## Reproduce the bug

1. Grafana → **Dashboards** → **New dashboard** → add a panel (default TestData source is fine) → **Save**.
2. Hover the panel → press `e` to enter the panel editor. URL ends with `&editPanel=1`.
3. On the right, under **Panel options**, click the **✨ Auto-generate** button next to **Title**.
4. After ~10 seconds an error appears: *"Failed to generate content using LLM. Please try again or if the problem persists, contact your organization admin."*

![Failed to generate content using LLM](docs/failed-to-generate-content-using-llm.png)

### Smoking-gun proof in DevTools

1. Open DevTools → **Network** → filter **WS**.
2. Click the `ws?...` entry → **Messages** tab.
3. Click **Retry** on the Auto-generate button.
4. You see a client frame whose `channel` contains the literal string `undefined`, e.g.

   ```
   default/plugin/undefined/stream/chat-completions
   ```

5. No matching server frame comes back. The `undefined` segment is the bug — the plugin passed `namespace: 'grafana-llm-app'` in the address, but `getChannel` read `addr.stream`, which is undefined.

## Tear down

```bash
docker compose down -v
```

## Scope of the fix

Only a single line in `public/app/features/live/centrifuge/service.ts` has to change:

```diff
-    const id = `${this.deps.namespace}/${addr.scope}/${addr.stream}/${addr.path}`;
+    const id = `${this.deps.namespace}/${toLiveChannelId(addr)}`;
```

`toLiveChannelId` already handles the legacy `namespace` field (added in #119108), so routing this call through it finishes the back-compat fix. PR: [grafana/grafana#123233](https://github.com/grafana/grafana/pull/123233).
