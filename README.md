# dipdipdipdip

A [Claude Code](https://claude.com/claude-code) skill that turns a GitHub pull request into a
review request written as 19th-century correspondence — the one Peter Griffin is writing when he
dips the quill five times per clause.

> "Dearest Augustine, I do hope this latest damp has not aggravated your grey lung."
> *Dip-dip-dip-dip-dip.*
> "Matters stateside have taken a tragic turn as this year's gourd crop has fallen prey to a
> rather unexpected infestation of salt marsh cutworms."
> *Dip-dip-dip-dip-dip.*
>
> — *Family Guy*, "Family Guy Viewer Mail #2"

You give it a PR link. It reads the PR, works out what actually changed, and writes a short letter
you can paste to a colleague to ask for a review.

## Install

```bash
claude plugin marketplace add HassamSheikh/dipdipdipdip
claude plugin install dipdipdipdip
```

## Use

```
/dipdipdipdip https://github.com/owner/repo/pull/123
```

A full `github.com` PR URL is required — bare numbers resolve against your working directory and
silently hit the wrong repo. The skill writes the message and nothing else: it never posts,
comments, approves, or pushes.

## Example

```
Dearest Colleague,

I trust the business with the well water has left your household unharmed.
Dip-dip-dip-dip-dip.

Our examiners have been sitting an examination with the answers pencilled in the margin —
the fixtures carried their own answer key into the workspace before judgement was rendered.
evals/capture.py now scrubs it, and objective_verifier.py renders a blind judgement besides;
a hundred and two papers bear my hand, and five hundred and seven trials acquit themselves.
Dip-dip-dip-dip-dip.

I should be most obliged were you to cast an eye over it.
Dip-dip-dip-dip-dip.

Your servant,
Hassam

https://github.com/owner/repo/pull/20
```

## What it actually does

The joke only works if the letter is true, so most of the skill is about getting the facts right:

- **Real technical ballast is mandatory.** Every letter must name at least one real file, function,
  or flag and cite at least one real number. Pure metaphor is a costume with no body in it — your
  colleague should finish the message knowing what changed.
- **Honest counts, not literal ones.** `gh pr view --json files` silently truncates at 100 files,
  so the skill uses the paginated API instead. Raw `changedFiles` is also frequently misleading —
  lockfiles, generated clients, and mirrored templates inflate it — so the skill computes a
  substantive count and cites that when the two diverge.
- **Three beats, 60–90 words.** The original gag is three beats. Longer is worse, every time.
- **A fresh opening pleasantry each run.** Never a repeat, never vague filler.

## Requirements

- The [`gh`](https://cli.github.com) CLI, authenticated.
- GitHub only. GitLab, Bitbucket, Gerrit, and Azure DevOps are not supported, and the skill will
  say so rather than inventing a letter from the URL.

## When not to use it

It is a joke format wrapped around a real review request, and it does not fit everything:

- **Security hotfixes and incidents** — burying urgency in archaic prose is actively harmful.
- **Trivial PRs** — a typo fix has nothing to translate; the letter ends up longer than the diff.
- **Very large architectural PRs** — one beat cannot carry a migration a reviewer needs context for.
- **Regulated or audited repos** — a joke letter is a poor permanent artifact in a compliance trail.
- **Reviewers who won't enjoy it** — this rests on the recipient knowing the reference and reading
  dense archaic English comfortably. Read the room; no diff tells you this.

## License

MIT
