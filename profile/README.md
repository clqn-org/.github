<p align="center">
  <a href="https://clqn.org/">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="../assets/banner.svg">
      <img src="https://raw.githubusercontent.com/clqn-org/clqn/main/docs/assets/header.gif" width="900" alt="clqn">
    </picture>
  </a>
</p>

<p align="center">
  Open-source terminal collaboration for teams and their AI coding agents.
</p>

<p align="center">
  <a href="https://clqn.org/">clqn.org</a> ·
  <a href="https://www.npmjs.com/package/clqn-cli">npm</a> ·
  <a href="https://clqn.org/docs/">Getting started</a> ·
  <a href="https://github.com/clqn-org/clqn/releases">Releases</a> ·
  <a href="https://github.com/clqn-org/clqn/discussions/categories/q-a">Get help</a>
</p>

A shared terminal chat lets your team split work through an orchestrator running on a teammate's machine. Approved workers run on their owners' machines under member-defined limits, with a separate Git worktree for each linked task.

```sh
# Requires Node.js 22.12+
npm install -g clqn-cli

# Homebrew alternative
brew install clqn-org/tap/clqn
```

Install Git, the GitHub CLI, and Claude Code or Codex CLI, then run `clqn` in a GitHub clone. See the [setup guide](https://clqn.org/docs/) for sign-in, repository access, and starting a session.

<a href="https://github.com/clqn-org/clqn/blob/main/docs/assets/demo.gif">
  <img src="https://raw.githubusercontent.com/clqn-org/clqn/main/docs/assets/demo.gif" width="780" alt="Terminal demo showing a clan session, task approval, and pull request review">
</a>

- [clqn](https://github.com/clqn-org/clqn) — CLI, API, local MCP adapter, and technical docs
- [website](https://github.com/clqn-org/website) — source and documentation renderer for clqn.org
- [homebrew-tap](https://github.com/clqn-org/homebrew-tap) — official Homebrew distribution

Read the [contribution guide](https://github.com/clqn-org/clqn/blob/main/CONTRIBUTING.md) to work on the product, or see the [organization guidelines](../CONTRIBUTING.md) to contribute across repositories.
