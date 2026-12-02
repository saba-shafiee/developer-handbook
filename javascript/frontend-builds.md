# Reproducible frontend builds

**Type:** Runbook

1. Check `node --version` and `npm --version` against the project's supported versions.
2. Run `npm ci` with a matching, committed npm lockfile. Investigate discrepancies before releasing.
3. Run `npm run build` and serve the configured output directory in staging. For a single-page app, verify deep links and configure the app entry point as a fallback where appropriate.
4. Verify asset requests and the API target in the browser. Only use public values in frontend build-time settings because those values can appear in the bundle.
5. Retain the previous artifact and configuration for rollback. Repeat smoke tests after restoring them.

Use source bind mounts and dev servers for local iteration. Re-check dated Node or Ubuntu installation instructions for the target release.
