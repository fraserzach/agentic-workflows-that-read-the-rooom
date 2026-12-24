# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Latest GitHub Updates

### Build Copilot skills that improve over time

A December 22 post explores a self-improving analytics agent, and December 16 guidance walks through evaluating and improving reusable Copilot skills.

*Source: GitHub Blog — December 22, 2026, [latest GitHub posts](https://github.blog/latest/)*

### Explore faster pushes in Git 2.98

Git 2.98 improves push performance for large repositories and repositories that share objects through alternates.

*Source: GitHub Blog — December 21, 2026, [latest GitHub posts](https://github.blog/latest/)*

### Reuse practical Copilot skills from GitHub employees

Five GitHub employees explain how they use Copilot skills for everyday work and how developers can create a skill of their own.

*Source: GitHub Blog — December 21, 2026, [latest GitHub posts](https://github.blog/latest/)*

### Strengthen repository security with CodeQL and `gh secure`

Recent posts show how to add custom CodeQL queries to code scanning and use the `gh secure` CLI extension to enable core security settings for a public repository in one pass.

*Source: GitHub Blog — December 18, 2026, [latest GitHub posts](https://github.blog/latest/)*

### React to completed SARIF uploads by webhook

A new code scanning webhook reports completed SARIF uploads, allowing integrations to respond when scan processing finishes.

*Source: GitHub Changelog — December 21, 2026, [latest changelog entries](https://github.blog/changelog/)*

### Use Actions workflows as GitHub App credentials

GitHub Apps can now trust GitHub Actions workflows as credentials, reducing the need for long-lived secrets in supported automation.

*Source: GitHub Changelog — December 18, 2026, [latest changelog entries](https://github.blog/changelog/)*

### Manage pull request checks and reviews from Overview

The pull request Overview now lets developers rerun checks and manage reviews without moving through as many separate views.

*Source: GitHub Changelog — December 17, 2026, [latest changelog entries](https://github.blog/changelog/)*

### Expand Copilot model options and secret detection

Claude Opus 5.6 and Claude Sonnet 5.6 became available in Copilot on December 21, while GPT-Ada entered private preview. Secret scanning also added Confluent, CrowdStrike, and GoDaddy detectors.

*Source: GitHub Changelog — December 23, 2026, [latest changelog entries](https://github.blog/changelog/)*

## Important developer takeaways

- Review security defaults and scan integrations regularly, especially as new detectors and SARIF webhooks become available.
- Prefer short-lived workflow identity over stored credentials where GitHub Apps and Actions support it.
- Use evaluations to validate reusable Copilot skills before adopting them across a team.
- Check model availability and deprecation notices before standardizing on a Copilot model.
