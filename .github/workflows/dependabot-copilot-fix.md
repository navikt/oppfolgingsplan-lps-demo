---
name: Dependabot Copilot-fiks
description: Retter kode og tester i Dependabot-PR-er som automerge v2 har overlatt til et menneske, og pusher rettelsen til PR-branchen.
intent: Spare utviklere for manuelt migreringsarbeid på major-oppdateringer. Et menneske reviewer diffen og starter CI før merge.
labels: [dependabot, copilot-fix]
engine: copilot
model: claude-opus-5.5

on:
  schedule:
    # Kl. :15 og :45, et kvarter etter automerge v2, så Copilot rekker å reviewe.
    - cron: "15,45 7-15 * * 1-5"
      timezone: "Europe/Oslo"
  workflow_dispatch:
    inputs:
      pr-number:
        description: Nummeret til én Dependabot-PR. Tom verdi velger den eldste PR-en som kvalifiserer, og starter workflowen på nytt for den.
        required: false
        type: string
  # Selvstartet kjøring har actor github-actions[bot] uten repo-rolle.
  # GitHub krever skrivetilgang for workflow_dispatch, så rollesjekken er overflødig.
  roles: all
  reaction: none
  status-comment: false
  permissions:
    actions: write
    checks: read
    contents: read
    pull-requests: read
  steps:
    - name: Velg Dependabot-PR
      # Den delte delen leser outputs fra steget med id select.
      id: select
      uses: navikt/teamesyfo-github-actions-workflows/actions/dependabot-automerge/copilot-fix@0cbb9aa161036fffc528e1156e0860d98c9931d5
      with:
        pr-number: ${{ github.event.inputs.pr-number }}

if: github.event_name == 'workflow_dispatch' && github.run_attempt == '1' && needs.pre_activation.outputs.pr_number != ''

concurrency:
  group: dependabot-copilot-fix
  cancel-in-progress: false
  job-discriminator: ${{ github.run_id }}

max-ai-credits: 1000
max-daily-ai-credits: 5000
max-turns: 80
timeout-minutes: 45

permissions:
  actions: read
  contents: read
  pull-requests: read
  copilot-requests: write

runtimes:
  node:
    version: "24"

network:
  allowed:
    - defaults
    - node
    - github

# Velgeren, jobbene, verktøyene, safe-outputs og den felles prompten.
imports:
  - uses: navikt/teamesyfo-github-actions-workflows/.github/workflows/shared/dependabot-copilot-fix.md@0cbb9aa161036fffc528e1156e0860d98c9931d5
    with:
      ci-start: empty-commit
---

## Bygg og verifiser

- `@navikt/next-logger` ligger bare i GitHub Packages, og du har ikke token.
  Installer derfor bare offentlige pakker, midlertidig:
  ```bash
  jq 'del(.dependencies["@navikt/next-logger"])' package.json > /tmp/gh-aw/agent/package.json
  cp /tmp/gh-aw/agent/package.json package.json
  printf 'registry=https://registry.npmjs.org/\n' > .npmrc
  corepack pnpm install --no-frozen-lockfile --ignore-scripts
  ```
- Kjør `corepack pnpm exec tsc --noEmit` og `corepack pnpm exec biome check src`.
  Feil som bare gjelder `@navikt/next-logger`, kan du se bort fra. `next build`
  virker ikke uten denne pakken.
- Oppdaterer PR-en `@navikt/next-logger` selv, kan du ikke verifisere endringen.
  Push da ingenting. Skriv bare en kommentar med det du fant, og si tydelig at
  endringen ikke er verifisert.
- Gjenopprett filene før du committer:
  `git checkout -- package.json pnpm-lock.yaml .npmrc`.
- Ikke endre `.npmrc`, `package.json` eller `pnpm-lock.yaml`.
