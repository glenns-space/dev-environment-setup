# dev-environment-setup

## Project Overview 
Setting up an integrated developer environment on MacBook with VS Code, Claude Code, GitHub, and AWS.

## Workflow
- Work is tracked via GitHub Issues organized as Epics, Stories, and Tasks
- Each Epic is a milestone, Stories are issues, Tasks are checkboxes within issues
- Branch naming: `epic-1/story-1-description`
- Commit messages should reference issue numbers: `fixes #12`

## Stack
- macOS / Homebrew
- Node.js, Python
- VS Code
- Claude Code CLI
- GitHub CLI
- AWS (CDK - TBD)

## Current Focus
Epic 2 — GitHub Setup (next story: #12)

## Progress Summary
**Epic 1 — MacBook Dev Environment: COMPLETE**
- Story 1.1 (#7): Core packages verified (Homebrew 5.0.16, Python 3.13.2, Node.js 25.8.0) ✓
- Story 1.2 (#8): Git configured, SSH key connected to GitHub ✓
- Story 1.3 (#9): VS Code extensions installed (GitHub Pull Requests, GitLens, AWS Toolkit, Claude Code) ✓
- Story 1.4 (#10): Claude Code v2.1.76 and GitHub CLI v2.87.3 installed and authenticated ✓

**Epic 2 — GitHub Setup: IN PROGRESS**
- Story 2.1 (#11): Org/repo verified — glenns-space is a User account, repo is PUBLIC, default branch main ✓
- Story 2.2 (#12): GitFlow branching — create `develop` branch, document conventions in CLAUDE.md — NEXT
- Story 2.3 (#13): Branch protection rules for `main` and `develop`
- Story 2.4 (#14): GitHub Actions CI pipeline
- Story 2.5 (#15): Secrets management baseline

## Notes
- glenns-space is a GitHub User account (not an Org) — `gh org list` returns empty, this is expected
- Permission mode: default (approval prompts enabled)