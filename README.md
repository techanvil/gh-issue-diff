# gh-issue-diff

Show how a GitHub issue's (or pull request's) body has changed since a given date, rendered by [delta](https://github.com/dandavison/delta).

The starting point can be a date, a relative duration, or a **link to a comment or event** in the issue's timeline. With a link, the time of that item is used, which answers "what changed in the description since this comment was posted?" or "...since this was assigned to me?"

![gh-issue-diff showing the edits made to an issue's description since a comment was posted, with the changed words highlighted](docs/screenshot.png)

## Requirements

- Node.js 20+ (no npm dependencies)
- The [GitHub CLI](https://cli.github.com/), logged in (`gh auth login`). It handles authentication, so private repos and GitHub Enterprise work too.
- [delta](https://github.com/dandavison/delta), which renders the diff
- git, which generates the diff (`git diff --no-index`)

## Install

```sh
npm install -g .      # or: ln -s "$PWD/gh-issue-diff.mjs" ~/.local/bin/gh-issue-diff
```

## Usage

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

# Pass options through to delta
gh-issue-diff owner/repo#42 --since 1w -- --side-by-side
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
| `--unified` | Print a plain unified diff instead of running delta (the default when output isn't a terminal) |
| `-- …` | Everything after `--` is passed to delta |

In a terminal, the output starts with a header: the issue title, the time range, and every edit made in that range (who and when). The diff follows. Everything is piped through delta, so your delta configuration (theme, features, pager) applies. `NO_COLOR` turns off the header's colours.

## How it works

GitHub keeps every revision of an issue body (the "edited ▾" menu on the issue). The tool reads those revisions through the GraphQL `userContentEdits` API. It finds the revision in effect at the `--since` time and compares it with the current body, or with the revision in effect at `--until`. If the issue was created after `--since`, the whole body shows as added. If a revision was deleted from the history, the tool warns and falls back to the closest older revision.
