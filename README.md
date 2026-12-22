# gh-issue-diff

See what changed in a GitHub issue or pull request description since a given date, comment or event. `gh-issue-diff` is a [GitHub CLI](https://cli.github.com/) extension that compares versions from the description's edit history and shows the diff in your terminal. It uses the pager you've configured for git, or [delta](https://github.com/dandavison/delta) if you haven't configured one and delta is installed.

```sh
gh extension install techanvil/gh-issue-diff
gh issue-diff owner/repo#42 --since 3d
```

The starting point can be a date, a relative duration, or a **link to a comment or event** in the issue's timeline. With a link, the time of that item is used, which answers "what changed in the description since this comment was posted?" or "...since this was assigned to me?"

![gh-issue-diff showing the edits made to an issue's description since a comment was posted, with the changed words highlighted](docs/screenshot.png)

## Requirements

- Node.js 20+ (no npm dependencies)
- The [GitHub CLI](https://cli.github.com/), logged in (`gh auth login`). It handles authentication, so private repos and GitHub Enterprise work too.
- git, which generates the diff (`git diff --no-index`)
- Optional: [delta](https://github.com/dandavison/delta), which highlights the changed words within each line, as in the screenshot. It's used automatically unless you've configured a different pager, in git or for this tool (see [Pager](#pager)). Without delta, you get a standard coloured diff.

## Install

As a GitHub CLI extension:

```sh
gh extension install techanvil/gh-issue-diff
```

Then run it as `gh issue-diff`. Update it with `gh extension upgrade issue-diff`.

Or as a standalone `gh-issue-diff` command, from a clone:

```sh
git clone https://github.com/techanvil/gh-issue-diff.git
cd gh-issue-diff
npm install -g .      # or: ln -s "$PWD/gh-issue-diff.mjs" ~/.local/bin/gh-issue-diff
```

## Usage

The examples use the standalone command. With the extension, type `gh issue-diff` instead of `gh-issue-diff`.

```sh
# Since a date / time (naive times are local; append Z for UTC)
gh-issue-diff https://github.com/owner/repo/issues/42 --since 2024-05-01
gh-issue-diff owner/repo#42 --since 2024-05-01T14:30

# Since a relative time
gh-issue-diff owner/repo#42 --since 3d        # also 30m, 12h, 2w, today, yesterday

# Since a comment: paste the comment's link (from its "Copy link" menu)
gh-issue-diff https://github.com/owner/repo/issues/42#issuecomment-123456

# Since an event (assigned, labeled, closed...): copy the link from its timestamp
gh-issue-diff https://github.com/owner/repo/issues/42#event-123456

# ...or pass the link to --since / --until
gh-issue-diff owner/repo#42 --since https://github.com/owner/repo/issues/42#issuecomment-123456
gh-issue-diff 42 --since '#issuecomment-123456'   # issue in the current directory's repo

# A window between two points
gh-issue-diff owner/repo#42 --since 2024-05-01 --until 2024-06-01

# Pass options through to the pager (here, delta)
gh-issue-diff owner/repo#42 --since 1w -- --side-by-side

# Use a different pager
gh-issue-diff owner/repo#42 --since 1w --pager 'less -R'
```

Pull requests work the same way. These links are accepted:

| Link | Time used |
| --- | --- |
| `#issuecomment-…` | When the comment was posted |
| `#event-…` | When the event happened (assigned, labeled, closed, renamed, …) |
| `#ref-issue-…`, `#ref-pullrequest-…` | When the other issue or PR referenced this one |
| `#ref-commit-…` | When the commit referenced this one |
| `#discussion_r…` | When the review comment was posted |
| `#pullrequestreview-…` | When the review was submitted |
| `#issue-…` | When the issue or PR was created |

### Options

| Option | Description |
| --- | --- |
| `-s, --since WHEN` | Date, duration or comment/event link to diff from |
| `-u, --until WHEN` | Date or comment/event link to diff to (default: the current body) |
| `-U, --context N` | Lines of context around changes (default 3) |
| `--full` | Show the whole body with the changes marked |
| `--pager COMMAND` | Command to show the diff with (see [Pager](#pager)) |
| `--unified` | Print a plain unified diff, without a header or pager (the default when output isn't a terminal) |
| `-- …` | Everything after `--` is passed to the pager |

In a terminal, the output starts with a header: the issue title, the time range, and every edit made in that range (who and when). The diff follows. `NO_COLOR` turns off the tool's own colours.

### Pager

In a terminal, the output is piped through the first of these that applies:

1. The `--pager` option
2. The `GH_ISSUE_DIFF_PAGER` environment variable
3. The pager git is configured to use for `git diff`: the `GIT_PAGER` environment variable, or the `pager.diff` or `core.pager` git setting
4. delta, if it's installed
5. The `PAGER` environment variable
6. `less`, if it's installed

Otherwise the output is printed directly. When delta is used, your delta configuration (theme, features, pager) applies.

To choose a pager just for this tool, set the variable in your shell's startup file:

```sh
export GH_ISSUE_DIFF_PAGER='diff-so-fancy | less -R'
```

The value is run by `sh`, so it can include options and pipes. An empty value (or `--pager ''`) turns paging off.

## How it works

GitHub keeps every revision of an issue body (the "edited ▾" menu on the issue). The tool reads those revisions through the GraphQL `userContentEdits` API. It finds the revision in effect at the `--since` time and compares it with the current body, or with the revision in effect at `--until`. If the issue was created after `--since`, the whole body shows as added. If a revision was deleted from the history, the tool warns and falls back to the closest older revision.

## FAQ

### Why not use GitHub's "edited" menu?

The "edited" menu on an issue or pull request shows one revision at a time, each compared with the one before it. If a description has been edited several times since you last read it, you have to step through every edit. `gh-issue-diff` combines them into a single diff, starting from a date or from a comment you remember reading.

### Can I compare two versions of an issue description?

Yes. Use `--since` and `--until` with dates, or with links to comments or events, to see the changes between two points in the edit history.

### Does it show edits to comments?

No, only edits to the issue or pull request description. Comments can be used as the starting or ending point.

## License

[MIT](LICENSE)
