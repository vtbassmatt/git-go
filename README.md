# git-go

A git subcommand that opens your repository in the browser. Supports GitHub and Azure DevOps remotes (HTTPS and SSH).

## Install

Copy `git-go` somewhere on your `$PATH`:

```sh
cp git-go /usr/local/bin/
```

Git automatically discovers subcommands by name, so `git go` will just work.

## Usage

```
git go [--remote <name>] [--dry-run] [pr]
```

**Open the repo in your browser:**

```sh
git go
```

**Create a pull request for the current branch:**

```sh
git go pr
```

**Use a specific remote:**

```sh
git go --remote upstream
git go --remote upstream pr
```

**Print the URL without opening the browser:**

```sh
git go --dry-run
```

## Remote resolution

1. If `--remote <name>` is given, use that remote.
2. Otherwise, use `origin` if it exists.
3. If there's no `origin` but exactly one other remote, use that.
4. If there are multiple non-origin remotes, error and ask the user to pick one.

## Supported URL formats

| Host | Format | Example |
|------|--------|---------|
| GitHub | HTTPS | `https://github.com/owner/repo.git` |
| GitHub | SSH | `git@github.com:owner/repo.git` |
| Azure DevOps | HTTPS (modern) | `https://dev.azure.com/org/project/_git/repo` |
| Azure DevOps | HTTPS (legacy) | `https://org.visualstudio.com/project/_git/repo` |
| Azure DevOps | SSH | `git@ssh.dev.azure.com:v3/org/project/repo` |

Azure DevOps credential-prefixed URLs (e.g. `https://org@dev.azure.com/...`) are also handled.

## Requirements

- zsh
- macOS (`open` command)
