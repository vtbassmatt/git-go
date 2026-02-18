# Copilot Instructions for git-go

## What This Is

`git-go` is a git subcommand (invoked as `git go`) written as a zsh shell script. It opens the user's browser to the web view of the current repository's remote.

## Commands

- `git go` — Open the browser to the origin remote (or the sole remote if no origin exists). Error if no remotes.
- `git go pr` — Open the "create a PR" page for the current non-default branch.
- `git go --remote <name>` — Use a specific remote instead of origin (e.g., `--remote upstream`).

## Architecture

The script is a single zsh file designed to be placed on `$PATH` as `git-go` (git discovers subcommands by name).

Key responsibilities:
1. **Remote resolution** — Pick the right remote: honor `--remote`, fall back to `origin`, then to the only remote, or error.
2. **URL parsing & translation** — Parse remote URLs from git config. Supported formats:
   - GitHub HTTPS (`https://github.com/owner/repo.git`)
   - GitHub SSH (`git@github.com:owner/repo.git`)
   - Azure DevOps HTTPS — both legacy (`https://org.visualstudio.com/project/_git/repo`) and modern (`https://dev.azure.com/org/project/_git/repo`)
   - Azure DevOps SSH (`git@ssh.dev.azure.com:v3/org/project/repo`)
3. **Browser launch** — Construct the appropriate web URL and open it via `open` (macOS).

## Conventions

- Use `git remote get-url <name>` to read remote URLs.
- Use `git symbolic-ref refs/remotes/<remote>/HEAD` or similar to determine the default branch.
- Parse URLs with shell parameter expansion and pattern matching rather than external tools where feasible.
- Exit codes: 0 for success, non-zero with a user-friendly error message on stderr.

## Testing

No test framework. Use `--dry-run` to print the URL instead of opening the browser:

```sh
# Test in a repo with a known remote
./git-go --dry-run
./git-go --dry-run pr
./git-go --dry-run --remote upstream
```

For URL parsing, create a temp repo with `git init`, add remotes with `git remote add`, and verify `--dry-run` output.
