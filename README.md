# Ranktide Site Audit CLI

Run a Ranktide audit from your laptop or CI. The CLI reads your site and sends extracted page data to Ranktide. The terminal lists critical issues and warnings in priority order and links to the full report in the project's Site audit tab.

You need Node.js 22.12 or newer and a Ranktide project. Copy the command under **Settings → Audit terminal access** to run the CLI once, or install it in your project to use the shorter commands below. Enter the code from your terminal in the browser and choose your workspace.

```sh
npm install -D https://app.ranktide.io/downloads/audit-cli-0.1.1.tgz
npx ranktide-audit login
npx ranktide-audit https://example.com --project example.com
```

Use your project ID if multiple projects track the same domain. The ID appears after `/p/` in the project's address. Pass `--server <address>` to use a self-hosted instance or a workspace's own domain.

The terminal prints a report link as soon as Ranktide opens the audit. If the terminal loses contact during final checks, open that link to see whether the report finished.

Run `npx ranktide-audit logout` to disconnect a terminal, or manage it in **Settings → Audit terminal access**. For unattended CI, create an API key with **Allow REST writes** selected and store it as `RANKTIDE_API_KEY`.

- Use `--staging` for a preview URL or localhost. Staging runs stay in audit history and are excluded from live site health and client reports.
- Use `--basic-auth 'user:password'` or `--header 'Cookie: …'` for a protected site you have permission to audit. The CLI sends those values only to the exact origin you enter.
- Use `--max-pages 100` to bound a run. Your workspace's page limit also applies.
- Use `--json` for machine-readable results. Combine it with `--fail-on critical` for CI. Exit code 2 means Ranktide found at least one critical issue. Exit code 1 means the run did not return a report.

## Render JavaScript locally

```sh
npm install -D playwright
npx playwright install chromium
npx ranktide-audit https://example.com --project example.com --render
```

Playwright renders same-origin scripts and resources on your machine. The audit spends no Ranktide credits and skips hosted Lighthouse checks.

The CLI respects robots.txt and stops when the site rate limits it. It uploads titles, search directives, link targets, and other extracted audit fields. The source HTML and any authentication headers stay on your machine.
