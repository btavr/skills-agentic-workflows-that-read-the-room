---
name: update-github-info
description: Draft evidence-backed updates for Mona's GitHub Info website from official GitHub sources.
intent: Prepare useful, source-backed GitHub Info updates for Mona's review without publishing changes directly.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
permissions:
  contents: read
  pull-requests: read
strict: true
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
tools:
  cli-proxy: false
  bash: false
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making any changes. Fetch and review:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Select only recent, verified updates that are useful to Mona's developer
audience. Keep summaries concise and practical, preserve the existing content
style, and cite the source URL for every blog or changelog update. Do not invent
details or repeat information already covered by the site.

Update only `site/content/github-info.md`. If neither source contains a
meaningful, new update, or the available evidence is insufficient, make no
change and call `noop` with a brief reason.

When there are changes, open a draft pull request for Mona to review using the
configured `safe-outputs` `create-pull-request` operation. Use a pull request
title that mentions Mona or GitHub Info. Do not write directly to `main`.
