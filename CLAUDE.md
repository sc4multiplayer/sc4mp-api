# CLAUDE.md

This is the SC4MP API of the SimCity 4 Multiplayer Project: a web API and server scanner (Flask, Python 3.8) that lists servers for the launcher, the website and the invite links. See API.md for the endpoints and how to run it.

## This repository

- The code is in `sc4mpapi.py`. Keep the existing endpoints and their responses backward compatible, since released launchers and the website use them.
- `core/` is a copy of the shared code from sc4mp-client and sc4mp-server. It may be older than theirs; don't change it here on its own, and say in the PR if a change needs a newer core.

## Rules for every SC4MP repository

These come from the project's owner (kegsmr). Follow them in every change, comment and pull request.

- **Gather context before starting any work.** Read as much as the task needs before changing anything: the code involved and the code
  that calls it, this file, README.md, CONTRIBUTING.md and other documentation, the issue or PR and its discussion, related issues and PRs,
  the git history of the lines you're changing (git log, git blame), and the tests. Changes that span repositories (eg. the launcher,
  the server and the DLL) need the other repositories read too. If something still isn't clear, ask instead of guessing.
- **Never merge or close pull requests**, and don't close issues either. The owner does that.
- **Never change version numbers**, and don't suggest any: not in code, PR titles, branch names, release notes or anywhere else. The owner decides them.
- **Keep changes small and focused.** Change only what the task needs, and follow the code and file structure that's already there.
- **Keep it simple.** Pick the simplest solution that works. Don't add options, layers or features nobody asked for.
- **Keep bug fixes minimal.** Fix the cause with the smallest change. Don't refactor or tidy up around it.
- **Check how the old code handled it first.** Before changing behavior, look at the git history and how it worked before,
  and keep what worked.
- **Share code, don't copy it.** If the same logic is needed in a second place, move it to one place and call it from both.
  Look for an existing helper before writing a new one.
- **Follow the existing conventions** for names, file structure, messages and patterns. New code should look like the code around it.
- **Keep logs and comments short.** One short line is better than a paragraph. Don't log what nobody will read.
- **Test visible changes on Windows** (the platform most players use) and show them with screenshots.
  If you can't run it on Windows, say so in the PR.
- **Style:** tabs for indentation. No inline ifs or ternaries (`a if b else c`, `x ? y : z`): write a plain if/else.
- **Comments and docstrings** are in plain, simple language with no jargon. They say *why* the code is there, not *what* it does, so anyone can review it. Split long comments into short lines.
- **Python is 3.8**, the last version that runs on Windows 7. Don't use newer syntax or modules. Don't add an external module without the owner's approval; one that's optional must fail gracefully when it isn't installed (see CONTRIBUTING.md in sc4mp-client).
- **Issues and pull requests:** work starts from an issue. Name the branch and the PR title `<issue number>-<short-slug>` (eg. `451-refresh-in-game`), put "Closes #<issue>" in the PR description, and assign the PR to kegsmr.
- **Bug fixes go to main.** A long-running feature branch gets main merged into it; don't open separate bug-fix PRs against a feature branch.
- **Show that it works:** say how the change was tested, with test output, and screenshots for anything visible.
- **Never put passwords, tokens or other secrets** in code, logs, comments or PRs.
