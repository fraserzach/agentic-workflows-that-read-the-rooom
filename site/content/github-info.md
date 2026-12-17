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

*Updated December 17, 2026.*

- **Evaluate Copilot skills with clear success criteria.** GitHub's step-by-step eval guide shows how to turn recurring tasks into repeatable tests, compare model performance, and improve skills from the results. [GitHub Blog, December 16](https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/)
- **Copilot Fusion reports lower energy use for coding-agent tasks.** An analysis with Microsoft's AI for Good Lab estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1. The post explains how model orchestration and cascades can trade stronger models only when they are needed. [GitHub Blog, December 15](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)
- **Review the May 2026 security incident update.** GitHub published the incident review's root cause, impact, and planned changes. Security and platform teams should read the official findings alongside their own controls. [GitHub Blog, December 10](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)
- **Enable core repository security controls quickly.** The `gh secure` extension can turn on the main security settings for a public repository in one pass, giving maintainers a practical starting point for a hardened configuration. [GitHub Blog, December 8](https://github.blog/latest/)

## Recent GitHub Changelog entries

- **Copilot is generally available in Xcode.** Xcode 27.3 users can configure GitHub Copilot in Xcode's built-in coding assistant and use agentic help without installing a beta Xcode build. [GitHub Changelog, December 17](https://blog.github.com/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/)
- **GitHub CLI now defaults new browser sign-ins to expiring tokens.** Starting with GitHub CLI 2.108, OAuth device-flow sign-ins use short-lived, automatically refreshed tokens. Existing credentials do not change automatically; users can reauthenticate to adopt the safer default. [GitHub Changelog, December 16](https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/)
- **Enterprise teams support up to 15,000 members.** GitHub Enterprise Cloud teams can now manage larger groups and assign Copilot seats without splitting them across multiple enterprise teams. [GitHub Changelog, December 16](https://blog.github.com/changelog/2026-12-16-enterprise-teams-now-support-up-to-15000-members/)
- **Code scanning alerts can be assigned to agentic autofix through the REST API.** Automations can now send up to 25 alerts from one repository to a single agentic autofix assignment. [GitHub Changelog, December 16](https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/)
- **MCP Apps are available in public preview in the GitHub Copilot app.** Connected MCP servers can return interactive apps such as charts, dashboards, and forms directly inside Copilot conversations. [GitHub Changelog, December 16](https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/)

## Important updates to watch

- **Authentication:** Plan a reauthentication pass for GitHub CLI users who should move to expiring tokens, and use `gh auth setup-git` with HTTPS Git workflows so refreshed credentials remain usable.
- **Security automation:** Review both human and API-driven code-scanning workflows before enabling broader agentic autofix coverage; retain review gates for proposed fixes.
- **Copilot evaluation:** Treat skill evaluations as an ongoing regression check, especially when changing instructions or models.
- **Model and platform deprecations:** Check the [GitHub Changelog](https://github.blog/changelog/) for time-sensitive retirement notices before pinning workflows to a specific model or behavior.
