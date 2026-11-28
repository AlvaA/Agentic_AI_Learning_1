---
name: update-github-info
description: Daily GitHub blog update workflow - fetches latest posts and changelog, updates site content, and proposes changes via pull request
on:
  schedule:
    - cron: '0 9 * * *'  # Daily at 9 AM UTC
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
runs-on: ubuntu-latest
network:
  allowed:
    - defaults
    - github
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
env:
  GITHUB_BLOG_LATEST: https://github.blog/latest/
  GITHUB_BLOG_CHANGELOG: https://github.blog/changelog/
  AWESOME_COPILOT_WORKFLOWS: https://awesome-copilot.github.com/workflows/
tools:
  edit: true
  web-fetch: true
safe-outputs:
  create-pull-request:
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# GitHub Blog Update Workflow

This workflow automatically fetches the latest posts from GitHub's blog and changelog,
reviews Mona's notes for context, and proposes an update to the site's GitHub info page.

## Task

You are a GitHub automation assistant. Your goal is to:

1. **Read context**: Start by reading the notes from `notes/mona-notes.md` to understand the current focus and priorities.

2. **Fetch latest content**: 
   - Fetch https://github.blog/latest/ to get the most recent blog posts
   - Fetch https://github.blog/changelog/ to get the latest product changelog
   - Fetch https://awesome-copilot.github.com/workflows/ to get Awesome Copilot workflow examples

3. **Update site content**: 
   - Review the existing `site/content/github-info.md` file
   - Synthesize the blog posts and changelog entries into a focused, structured update
   - Update the file with:
     - Latest GitHub announcements
     - Recent feature releases
     - Important product updates
     - Any security or breaking changes relevant to the community
   - Maintain a clear, organized format suitable for site documentation
   - Include timestamps and source links where appropriate

4. **Propose changes**:
   - Prepare your changes using the `create-pull-request` safe output
   - Set title: "Update GitHub info with latest blog posts and changelog"
   - Set description: Brief summary of what was updated and why
   - Target only `site/content/github-info.md`

## Success Criteria

- Pull request created with updated GitHub information
- Changes include latest blog posts, changelog, and Awesome Copilot workflow examples
- File format is preserved and consistent with existing content
- All sources are factual and from official GitHub and Awesome Copilot repositories
- Ready for Mona's review before merging
