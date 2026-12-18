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

## Latest GitHub Blog highlights

_Updated December 18, 2026 from the [GitHub Blog](https://github.blog/latest/)._

- **Copilot Fusion model selection:** GitHub answers developer questions about how Copilot Fusion chooses models, tunes code reviews, builds automations, and manages AI costs.
- **Evaluate Copilot skills:** A step-by-step guide explains how to use evaluations to make frequently used GitHub Copilot skills more effective.
- **Lower-energy coding agents:** A Microsoft AI for Good Lab analysis estimates that Copilot Fusion used 41% less energy per attempt than the runner-up on Terminal-Bench 4.1.
- **Security incident review:** GitHub shared the root cause, impact, and planned changes after completing its review of the May 2026 security incident.
- **Repository security shortcut:** The new `gh secure` CLI extension can enable core security settings for a public repository in one pass.

## Recent Changelog updates

_Recent releases and improvements from the [GitHub Changelog](https://github.blog/changelog/)._

- **December 18:** AI Scan can now report weak and classical cryptography, while Copilot usage metrics gain corrected VS Code agent counts and Copilot app version data.
- **December 17:** Developers can list Code Quality findings through the GitHub MCP server, rerun checks and manage reviews from the pull request overview, and customize Copilot cloud environments with dotfiles.
- **December 17:** GitHub Copilot is generally available in Xcode.
- **December 16:** New GitHub CLI sign-ins use expiring tokens by default, repositories can run weekly scheduled AI scans, and on-demand secret scanning is available in VS Code Chat.
- **December 15:** GitHub Enterprise Server 3.23 is generally available, pull request artifacts are in public preview, and the Dependabot version-update API is available for triggering updates.

## What to review now

- Enable scheduled security scanning and review AI Scan findings where weak cryptography may affect your code.
- Consider `gh secure` for a quick baseline hardening pass on public repositories, then review each setting for your project's needs.
- If you use Copilot in the cloud, evaluate dotfiles-based customization and track usage with the expanded metrics.
