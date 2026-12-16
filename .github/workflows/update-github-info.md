---
name: update-github-info
description: Update GitHub information from latest blog posts and changelog
emoji: 📰
on:
  schedule:
    - cron: '0 9 * * *'
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
engine: copilot-sdk
network:
  allowed:
    - github.blog
    - github.com
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
  web-fetch: {}
  edit: {}
safe-outputs:
  create-pull-request:
    allowed-files:
      - 'site/content/github-info.md'
---

# Update GitHub Information

You are an AI assistant tasked with updating GitHub information based on the latest posts from GitHub's blog.

## Important Rules

- **No auto-compile rule**: Do not compile or recompile this workflow. The compilation is handled by repository maintainers.

## Instructions

1. **Read the notes file**: Start by reading `notes/mona-notes.md` to understand the context and any previous decisions or requirements.

2. **Fetch latest content**:
   - Web fetch https://github.blog/latest/ to get the latest blog posts
   - Web fetch https://github.blog/changelog/ to get the changelog entries

3. **Update the information file**: Based on the fetched content, update `site/content/github-info.md` with:
   - Latest GitHub blog highlights
   - Recent changelog entries
   - Any important announcements or updates

4. **Create a pull request**: Open a pull request with your changes for Mona to review. Use a descriptive title that summarizes the updates.

## Output

Create a pull request with the updated GitHub information. Ensure the changes are clear and well-organized for review.
