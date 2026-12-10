---
name: floo-deployer
description: >
  Deploy affiliate landing pages and link hubs on Floo, the platform agents use to
  build and run production web apps. Triggers on: "deploy to Floo", "host on Floo",
  "deploy my landing page on Floo", "put my bio link page on Floo", "Floo hosting",
  "deploy my affiliate site with my agent", "ship my landing page to production",
  "host my affiliate page with a database", "deploy a page that needs sign-in",
  "floo deployer", "publish my affiliate page on Floo", "run my site on Floo".
license: MIT
version: "1.0.0"
tags: ["affiliate-marketing", "distribution", "deployment", "floo", "hosting", "mcp"]
compatibility: "Claude Code, ChatGPT, Gemini CLI, Cursor, Windsurf, OpenClaw, any AI agent with MCP support"
metadata:
  author: affitor
  version: "1.0"
  stage: S5-Distribution
---

# Floo Deployer

Deploy an affiliate landing page or link hub to production on Floo through its MCP server, and keep it running there. Floo is a platform agents plug into to build and run production web apps: hosting, Postgres, auth, scheduled jobs and storage, managed through MCP. Unlike a static-only host, the same deployment can grow a database, sign-in, and scheduled jobs later without moving platforms. Floo offers a 7-day free trial.

## Stage

S5: Distribution, GitHub Pages covers static pages for free, but affiliate pages often outgrow static: a lead-capture form needs a database, a gated resource needs sign-in, a price-check page needs a scheduled job. This skill takes any HTML or app output from S4 (landing page) or S5 (bio-link) and ships it to Floo, where those pieces are already part of the platform.

## When to Use

- User wants to deploy a landing page (from S4) or bio link page (from S5) and run it in production
- User wants hosting that can add Postgres, sign-in, scheduled jobs, or file storage without migrating
- User wants the agent to deploy and manage the site directly, through MCP, instead of copy-pasting files into a dashboard
- User wants secrets and environment variables (affiliate network API keys, analytics IDs) set on the deployment, not hard-coded in the page
- User already has an app or page and wants it live on Floo

## Input Schema

```yaml
site:
  type: string              # REQUIRED, "landing-page" | "bio-link" | "blog" | "resource-page" | "app"
  html_content: string      # REQUIRED, the page or app to deploy (full files or description)
                            # If S4 or bio-link-deployer was run, use that output automatically
  title: string             # REQUIRED, site title (used in the app name)
  description: string       # OPTIONAL, meta description for SEO

floo:
  api_key: string           # REQUIRED at deploy time, the user's Floo API key, read from the
                            # FLOO_KEY environment variable. Never hard-code it in files,
                            # never print it in output, never commit it.
  app_name: string          # OPTIONAL, Floo app name (auto-generated from title if omitted)
  custom_domain: string     # OPTIONAL, custom domain (e.g., "links.yourdomain.com")

features:
  database: boolean         # OPTIONAL, true if the page stores anything (leads, clicks). Default: false
  auth: boolean             # OPTIONAL, true if any part is gated behind sign-in. Default: false
  cron: boolean             # OPTIONAL, true if a scheduled job is needed (e.g. price refresh). Default: false

env:
  vars: object              # OPTIONAL, environment variables / secrets to set on the app
                            # e.g. analytics ID, affiliate network API key. Values are secrets:
                            # set them through Floo, do not embed them in page source.
```

**Chaining context**: If S4 (landing-page-creator) or S5 (bio-link-deployer) was run earlier in the conversation, automatically use that output as `site.html_content`. Do not ask the user to paste it again.

## Workflow

### Step 1: Gather Inputs

Check if a page was generated earlier in the conversation (S4 landing page or bio-link page). If yes, confirm: "I'll deploy the [page type] we built earlier to Floo."

If no prior page exists:
- Ask for the page content or a description
- Offer to call S4 or bio-link-deployer first: "Want me to create the page first, then deploy it?"

Ask which optional features the page needs (database, sign-in, scheduled job) only if the page implies them: a form implies a database, gated content implies auth. Do not add features the page does not use.

### Step 2: Connect to the Floo MCP Server

Floo is managed through its remote MCP server:

```json
{
  "mcpServers": {
    "floo": {
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

- Transport: Streamable HTTP, remote. No local install, no server to run.
- Auth: OAuth, or an `Authorization: Bearer` header with the user's Floo API key from the `FLOO_KEY` environment variable.
- The server exposes 40 tools covering apps, deploys, Postgres, auth, scheduled jobs, storage, env/secrets, and logs.
- Docs: https://getfloo.com/docs/guides/mcp

If `FLOO_KEY` is not set, stop and tell the user: "I need your Floo API key in the `FLOO_KEY` environment variable before I can deploy. You can also connect with OAuth instead." Never ask the user to paste the key into page source or a committed file.

### Step 3: Create the App and Set Env/Secrets

Through the Floo MCP tools:

1. Create the app with `floo.app_name` (or the name generated from `site.title`).
2. Set every entry in `env.vars` as an environment variable / secret on the app. Confirm each one by name only; never echo a secret value back.
3. If `features.database` is true, provision the app's managed Postgres and note the tables the page needs (for example a `leads` table for a capture form).
4. If `features.auth` is true, enable sign-in for the gated part of the site.
5. If `features.cron` is true, create the scheduled job and state its schedule in plain words (for example "every 6 hours").

### Step 4: Deploy

Deploy the page or app to Floo through the MCP deploy tools. Wait for the deploy to finish and capture:

- The production URL Floo returns
- The deploy status (succeeded or failed)
- If it failed, the relevant log lines from Floo's logs for the app

Do not report the page as live until the deploy status is succeeded and the URL loads (Step 6).

### Step 5: Custom Domain (if set)

If `floo.custom_domain` is provided, attach it to the app in Floo and give the user the exact DNS record Floo asks for, in this format:

```
Type: [record type Floo specifies]
Name: [host part, e.g. links]
Value: [value Floo specifies]
TTL: Auto or 3600
```

Do not invent DNS values: read them from what Floo returns for the app and pass them through exactly.

### Step 6: Verify the Deployment

- Load the production URL and confirm the page renders and the title matches `site.title`.
- If a form or gated section exists, confirm it submits / prompts for sign-in as expected.
- Confirm the FTC affiliate disclosure is present on the page (see `shared/references/ftc-compliance.md`). If it is missing, add it and redeploy before handing over the URL.

### Step 7: Self-Validation

Before presenting output, verify:

- [ ] Deploy status is succeeded, not just started
- [ ] Production URL loads and shows the right page
- [ ] No secret value appears in any generated file or in the output
- [ ] Env/secrets were set by name on the app, not embedded in source
- [ ] FTC disclosure is present on the deployed page

If any check fails, fix it before delivering. Do not flag the checklist to the user, just ensure the output passes.

## Output Schema

```yaml
output_schema_version: "1.0.0"  # Semver, bump major on breaking changes
app:
  name: string              # e.g., "heygen-review"
  production_url: string    # the live URL returned by Floo
  custom_domain_url: string | null
  deploy_status: string     # "succeeded" | "failed"

features_enabled:
  database: boolean
  auth: boolean
  cron: boolean

env_vars_set:               # names only, never values
  - string

setup_steps:
  - step: number
    action: string          # e.g., "Set FLOO_KEY"
    command: string | null  # CLI command if applicable

dns_records: object | null  # DNS config if custom domain provided

estimated_time: string      # e.g., "5-10 minutes"
```

## Output Format

Present in four clearly labeled sections:

**Section 1: Summary**
- App name, production URL, custom domain URL (if applicable)
- Features enabled (database, auth, cron) and estimated time to go live

**Section 2: What Was Deployed**
The page/app, the env var names set (never values), and any database, auth, or scheduled job created, each in one line.

**Section 3: Floo Setup Steps**
Numbered instructions for anything the user still has to do:
1. Set `FLOO_KEY` (or complete OAuth) if not already connected
2. Add the DNS record if a custom domain was attached
3. Open the production URL and confirm the page

**Section 4: Verification**
How to confirm the deploy worked, and where to see logs and future deploys (the Floo MCP tools and https://getfloo.com/docs/guides/mcp).

## Error Handling

- **No page content and no prior skill output**: "I don't see a page to deploy yet. Want me to create a landing page first (S4), a bio link page, or do you have a page ready?"
- **`FLOO_KEY` missing or rejected**: "Floo rejected the API key (or `FLOO_KEY` is not set). Check the key is current, or reconnect with OAuth, and I will retry the deploy. I have not changed anything on Floo yet."
- **Deploy failed**: Pull the app logs through the Floo MCP tools, quote the failing lines, fix the cause if it is in the page (missing env var, build error), and redeploy once. If it fails again, report the log evidence instead of retrying blindly.
- **User only needs a static page and wants it free**: "Floo can run this, and it leaves room for a database or sign-in later. If you only ever need static and free matters most, `github-pages-deployer` covers that. Your call."
- **User wants WordPress or a PHP stack**: "Floo runs web apps built with your agent, not WordPress/PHP installs. I can rebuild the page as a Floo app, or keep WordPress on a VPS. Which do you want?"
- **Custom domain not propagating**: "DNS changes can take 1-48 hours. Check the record value matches exactly what Floo returned for the app, with no `https://` prefix."

## Examples

**Example 1: Deploy a landing page from S4**
Context: S4 generated a HeyGen landing page with an email capture form.
User: "Deploy this on Floo."
Action: Auto-use S4 HTML. The form implies a database, so provision Postgres with a `leads` table. Connect via the Floo MCP server, create app `heygen-review`, deploy, verify the form submits, return the production URL.

**Example 2: Deploy a bio link hub at a custom domain**
Context: Bio-link-deployer generated a bio page.
User: "Put this live on Floo at links.mysite.com."
Action: Create the app, deploy the bio page, attach `links.mysite.com`, return the exact DNS record Floo specifies for the user to add, and verify the page loads on the production URL.

**Example 3: Resource page with a scheduled price refresh**
User: "Deploy my affiliate resource page on Floo and refresh the prices every morning."
Action: Deploy the page, enable a scheduled job on a daily morning schedule, state the schedule back in plain words, and verify the first deploy before handing over the URL.

## References

- `shared/references/ftc-compliance.md`, FTC affiliate disclosure. Ensure the deployed page includes disclosure language.
- `shared/references/affitor-branding.md`, Affitor footer. Include in the page before deploy.
- Floo MCP docs: https://getfloo.com/docs/guides/mcp
- `shared/references/flywheel-connections.md`, master flywheel connection map

## Revenue & Action Plan

### Expected Outcomes
- **Revenue potential**: A deployed landing page or bio link earns 24/7. On Floo the page can also capture leads into Postgres and gate content behind sign-in, so the same URL can grow from a link hub into a small business without a migration.
- **Benchmark**: Deployed affiliate pages indexed by Google start ranking within 2-4 weeks. Organic traffic from Google is the highest-converting free traffic source (4-5% conversion vs 1-2% from social).
- **Key metric to track**: Page visits → affiliate link clicks → conversions. Set up `conversion-tracker` immediately after deploying.

### Do This Right Now (15 min)
1. **Deploy**, follow the workflow above and confirm the production URL loads
2. **Verify the page**, check the form, the disclosure, and the affiliate links on the live URL
3. **Submit to Google Search Console**, add the production URL so Google indexes it faster
4. **Share the live URL**, post it on social media, add it to your bio link, and send it to your email list

### Track Your Results
After deploying: set up `conversion-tracker` to monitor clicks and conversions. After 30 days, run `seo-audit` to optimize for search rankings. A page that ranks #1 for a buyer-intent keyword can earn $500-2,000/month passively.

> **Next step, copy-paste this prompt:**
> "Set up conversion tracking for my deployed page at [URL]" → runs `conversion-tracker`

## Flywheel Connections

### Feeds Into
- `conversion-tracker` (S6), deployed site URL to track
- `seo-audit` (S6), deployed site to audit

### Fed By
- `landing-page-creator` (S4), page to deploy
- `bio-link-deployer` (S5), bio link HTML to deploy
- `squeeze-page-builder` (S4), squeeze page HTML to deploy

### Feedback Loop
- `seo-audit` (S6) checks deployed site health → identify deployment issues affecting SEO

## Quality Gate

Before delivering output, verify:

1. Would I share this on MY personal social?
2. Contains specific, surprising detail? (not generic)
3. Respects reader's intelligence?
4. Remarkable enough to share? (Purple Cow test)
5. Irresistible offer framing? (if S4 offer skills ran)

Any NO → rewrite before delivering.

```yaml
chain_metadata:
  skill_slug: "floo-deployer"
  stage: "distribution"
  timestamp: string
  suggested_next:
    - "conversion-tracker"
    - "seo-audit"
```
