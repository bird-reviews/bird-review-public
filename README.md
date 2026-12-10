# bird.reviews


<p align="center">
  <img
    src="https://github.com/bird-reviews/bird-review-public/blob/main/ezgif-115bfe3415b31fd0.gif?raw=true"
    alt="bird.reviews – AI-powered code review demo"
    width="750"
  />
</p>

Open-source AI code review for pull requests. bird.reviews reads the diff, asks Claude for problems worth fixing, and posts one review with inline comments, only on lines GitHub will accept.

> Website: [bird.reviews](https://bird.reviews). Install with `pip install bird-reviews` (not published yet); the command is `bird`.

## What it does

- Reviews only changed code, with line numbers taken from the diff, so every comment lands on a real line.
- Skips lock files, build output, minified, generated and binary files.
- Posts one review per run: a summary plus at most 20 inline comments, ranked by severity.
- Remembers the last reviewed commit, so the next push reviews only the new commits.
- Never approves, never requests changes, never runs code from the pull request.
- Reads `.bird.yml` from the base branch, so a PR cannot change its own review rules.

## Quick start

Requires Python 3.12 or newer and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
export ANTHROPIC_API_KEY=sk-ant-...
```

### 1. Review your local branch (nothing goes to GitHub)

Run inside any git repository:

```bash
uv run --project /path/to/bird-reviews bird local                # this branch vs main
uv run --project /path/to/bird-reviews bird local --base develop # vs another branch
uv run --project /path/to/bird-reviews bird local --uncommitted  # uncommitted changes
uv run --project /path/to/bird-reviews bird local --json         # machine-readable output
```

### 2. Review a GitHub pull request without posting

Create a fine-grained personal access token with **Pull requests: read and write** and **Contents: read** on a test repository, then:

```bash
export GITHUB_TOKEN=github_pat_...
uv run bird review --repo you/test-repo --pr 1 --dry-run
```

### 3. Post the review

```bash
uv run bird review --repo you/test-repo --pr 1
```

Running it again on the same commit does nothing; after a new push it reviews only the new commits.

## Settings

Copy [`.bird.yml.example`](.bird.yml.example) to `.bird.yml` in the repository being reviewed.

| Setting | Default | Meaning |
| --- | --- | --- |
| `model` | `claude-sonnet-5-5` | Model used for reviews |
| `max_comments` | `20` | Most inline comments per review (1 to 50) |
| `max_input_tokens` | `60000` | Token budget; files that don't fit are listed as skipped |
| `ignore` | `[]` | Extra paths to skip, gitignore-style |
| `instructions` | `""` | Your team's own review rules |
| `language` | `English` | Language of comments and summary |
| `review_drafts` | `false` | Review draft PRs |
| `review_bot_prs` | `false` | Review PRs opened by bots |

Environment variables: `ANTHROPIC_API_KEY` (required), `GITHUB_TOKEN` or `GH_TOKEN` (for `review`), and `REVIEW_MODEL` to override the model.

## How it works

1. Fetch the PR's changed files (100 per page, up to GitHub's limit of 3,000).
2. Parse each file's patch into the set of lines GitHub accepts comments on.
3. Skip files that aren't worth reviewing and keep the rest within the token budget.
4. Send the numbered diff to Claude, forcing a structured answer through a tool call.
5. Drop comments on lines outside the diff, merge duplicates, rank by severity, keep the top 20.
6. Check the PR is still open and unchanged, then post one review pinned to the reviewed commit.
   If GitHub rejects an inline comment, post the review again with the comments in its summary.

## Development

```bash
uv sync
uv run pytest          # tests
uv run ruff check .    # lint
uv run ruff format .   # format
uv run pyright         # type check
```

Code layout:

```text
src/birdreviews/
├── core/      diff parsing, file filters, prompt, comment selection, formatting (no I/O)
├── llm/       model providers (Anthropic)
├── github/    GitHub REST client
├── review.py  runs a review end to end
└── cli.py     the bird command
```

## Roadmap

- GitHub Action wrapper (composite Action running this CLI)
- OpenAI-compatible provider (OpenAI, OpenRouter, Ollama)
- Self-hosted GitHub App with replies in comment threads

## License

Apache-2.0
