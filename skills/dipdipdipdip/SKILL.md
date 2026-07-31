---
name: dipdipdipdip
description: Turn a pull request into a review request written as 19th-century epistolary correspondence, in the style of the Family Guy quill-and-inkwell gag ("Dearest Augustine... Dip-dip-dip-dip-dip."). Use when the user gives a full GitHub PR URL and wants a review-request message to send a colleague — triggers include "dipdipdipdip", "dip dip dip", "peter griffin this PR", "quill letter for this PR", "ask X to review this in Peter voice". Requires a full github.com pull request link; GitHub-only, via the gh CLI. Produces ONE copy-pasteable message; it does not review the PR or post anything.
---

# dipdipdipdip — the quill-and-inkwell review request

Take a pull request and emit **one** copy-pasteable message the user can send a colleague to ask
for a review, written as a period letter with the dipping beat between clauses.

You are writing the letter. You are **not** reviewing the PR, not commenting on it, not approving
it, and not posting anything to GitHub. Output is the message and nothing else.

## The source of the bit

The joke is Peter Griffin writing with a quill, dipping the pen five times for every clause he
manages to write:

> "Dearest Augustine, I do hope this latest damp has not aggravated your grey lung."
> *Dip-dip-dip-dip-dip.*
> "Matters stateside have taken a tragic turn as this year's gourd crop has fallen prey to a
> rather unexpected infestation of salt marsh cutworms."
> *Dip-dip-dip-dip-dip.*
> — Lois: "Peter, it's 4:00 in the morning, come to bed!"
> "Marital concerns continue to bedevil me."

Why it works, and what you must reproduce: **the letter is played completely straight.** Peter
never winks. The comedy is the collision of stiff archaic register with utterly mundane content
(a gourd crop, cutworms), plus the dipping wildly outpacing the writing. The moment the letter
acknowledges that it is a joke, the joke dies.

## Step 1 — Resolve the PR

**Require a full GitHub PR URL**, e.g. `https://github.com/owner/repo/pull/123`.

If the user gives a bare number, an `owner/repo#123`, or nothing at all, **ask for the full link**
rather than guessing. Bare references resolve against the current working directory, so they
silently fail — or worse, resolve against the wrong repo — whenever the skill is invoked from
anywhere but that repo's checkout. A full URL works from any directory, including outside a git
repo entirely.

```bash
gh pr view <URL> --json title,body,author,url,number,headRefName,baseRefName,additions,deletions,changedFiles,files
```

- **Not a `github.com` URL** (GitLab, Bitbucket, Gerrit, Azure DevOps) → stop and say so plainly.
  This skill is built on `gh` and has no path to those hosts. Do not fake it from the URL slug.
- **GitHub Enterprise Server** → works only if `gh` is authenticated to that host. If the call
  fails on auth, say that rather than retrying.
- If the body is thin or empty, get the substance yourself before writing:
  `gh pr diff <URL> --name-only` and, if still unclear, `gh pr diff <URL> | head -300`.

Never write the letter from the title alone. A letter that describes nothing concrete is not the
joke — the joke needs its salt marsh cutworms.

## Step 2 — Work out what the PR actually does

Before composing, settle in your own head, in plain modern English:

1. What was broken or missing (the ailment).
2. What the change does about it (the remedy).
3. One genuinely specific detail — a race condition, a retry policy, a renamed column, a
   dependency drop, a test count. This becomes the cutworms.
4. The size — but an **honest** size, per the next section.

If you cannot state all four, read more of the diff. Do not paper over a gap with flourish.

### Getting an honest file count

Two traps here, both verified against real PRs:

**`gh pr view --json files` silently truncates at 100 files.** It does not error, warn, or paginate
— it returns the first 100 entries alphabetically and the rest vanish. On a 159-file PR this hid
every `tests/` file, i.e. the entire substance of the change. **Never** use it for counting or for
finding the important files. Use the paginated API instead.

**Raw `changedFiles` is often true but badly misleading.** Lockfiles, generated clients, vendored
deps, and mirrored templates inflate it. On one 159-file PR, 137 of those files were one-line
sweeps; the actual work lived in 22.

Get both numbers:

```bash
# raw
gh pr view <URL> --json changedFiles --jq .changedFiles

# substantive: excludes lockfiles/vendored/generated, and trivial 1-2 line churn
gh api repos/<owner>/<repo>/pulls/<num>/files --paginate --jq '.[]
  | select(.filename | test("(package-lock\\.json|yarn\\.lock|pnpm-lock\\.yaml|poetry\\.lock|Cargo\\.lock|go\\.sum|composer\\.lock|Gemfile\\.lock)$") | not)
  | select(.filename | test("(^|/)(vendor|node_modules|dist|build|__snapshots__)/") | not)
  | select(.filename | test("\\.(min\\.js|min\\.css|snap)$") | not)
  | select((.additions + .deletions) > 5)
  | .filename' | wc -l

# and the files that actually carry the change — this is where your ballast comes from
gh api repos/<owner>/<repo>/pulls/<num>/files --paginate \
  --jq '.[] | "\(.additions + .deletions)\t\(.filename)"' | sort -rn | head -10
```

**The rule:** if the two counts diverge by more than roughly 2×, cite the substantive count, not the
raw one. "Two-and-twenty papers bear my hand" is honest about a 159-file PR whose other 137 files
are a one-line sweep; "one hundred and fifty-nine" is technically true and gives your colleague
entirely the wrong idea of what they are agreeing to review. If you cite the substantive figure and
the raw number is dramatically larger, one clause may acknowledge it ("beside a sweep of like
kind through the rest").

Pull your named ballast from that top-churn list, never from the alphabetical head of the diff.

## Step 3 — Compose the letter

### Register

- Open with `Dearest <Name>,` — use the reviewer's name if the user named one, otherwise the PR's
  requested reviewer, otherwise `Dearest Colleague,`.
- **The pleasantry must be new every single time.** The original is *"I do hope this latest damp
  has not aggravated your grey lung."* Do not reuse that line, and do not reuse a line you wrote
  on a previous run. Write a fresh one each time.

  What makes it work is not the words but the **specificity**: it names a concrete, faintly
  alarming Victorian complaint as though it were routine. `grey lung` is a *thing*. Match that
  bar — invent the ailment, the hazard, or the household misfortune, and state it flatly:

  > I trust the smoke off the tanneries has not returned your brother to his fits.
  > I hope the bad air off the flats has spared your household this season.
  > I trust the winter has not brought back the trembling in your hands.
  > I do hope your mother has recovered from the business with the oysters.

  **Vague euphemism is the failure.** "your affliction of the chest", "your troublesome cough",
  "your recent indisposition" — these are what a generic period letter says. They name nothing,
  so they are not funny. If your pleasantry could appear in any letter ever written, discard it
  and name something specific enough to be alarming.
- Translate the engineering into 1800s vocabulary. The mappings below are starting points, not a
  closed list — the method matters more than any entry.

  **Everywhere:** servers are *the works* / *the engine house*; CI is *the assayer* / *the
  inspectors*; tests are *trials*; a flaky test is *a witness of uncertain character*; a dependency
  is *a supplier*; a deprecation is *a trade fallen out of custom*.

  **Backend & data:** a database is *the ledger* / *the counting-house*; a race condition is *two
  clerks entering the selfsame receipt at the selfsame moment*; a retry with backoff is
  *withdrawing and knocking again presently*; a migration is *the removal of the ledgers to new
  premises*; a cache is *the near shelf*; a queue is *the waiting-room*.

  **Infrastructure & deploy:** a cluster is *the estate*; provisioning is *the raising of new
  outbuildings*; a rollback is *the restoration of the former arrangement*; a secret is *the sealed
  letter*; an outage is *the works standing idle*; autoscaling is *the hiring of day labour*.

  **Frontend & mobile:** the UI is *the shopfront*; a layout bug is *the window display fallen
  askew*; a render is *the setting of the type*; a release build is *the pressing of the plates*.

  **Docs, ML, and analytics:** documentation is *the almanac* / *the manual of instruction*; a model
  is *the apprentice*; training is *his schooling*; inference is *the judgement he renders*; drift
  is *bad habits acquired in the field*; a dashboard is *the instrument panel* / *the gauges*.

  **When nothing fits**, do not fall back on vagueness. Find the trade of the period that shares the
  *shape* of the problem — a printing house, a shipping office, a surveyor, an apothecary, a
  parish register — and borrow its nouns. The translation must be concrete even when invented.
  Vagueness is the only real failure here; an odd-but-specific metaphor still lands.
- **Required: real technical ballast.** The body must carry **at least two literal, checkable
  specifics**, untranslated, sitting inside the period prose:

  - a file, module, function, table, or flag by its actual name (`webhook_handler.py`,
    `resolve_order`, `ENABLE_STRICT_MODE`, `users_audit`),
  - and a real number — files changed, tests passing, version, row count.

  Numbers may be spelled out in period style ("three thousand two hundred and ninety-one") but must
  be the true figure. Names are never translated, never italicised into metaphor, never softened.

  The contrast between `webhook_handler.py` and "I have at last set upon the wretched intermittency"
  is the joke, not a flaw in it. A letter that is pure metaphor is a costume with no body in it —
  the colleague learns nothing and cannot tell whether you read your own diff. This is also what
  makes the message actually useful as a review request rather than only a gag.
- No emoji. No modern idiom. No exclamation of enthusiasm. No self-aware aside.

### The dipping

- After each substantive sentence, a beat on its own line: `Dip-dip-dip-dip-dip.`
- **Exactly five dips.** Not four, not seven. The rhythm is the bit.
- The pleasantry gets one. Each body clause gets one. The final substantive line gets one.
- The sign-off does **not** get one — the letter is finished, the pen is down.

### Shape — short. Shorter than you think.

**Exactly three dip beats. Hard cap.** The original is three beats and it is perfect. Every extra
sentence makes it worse, because the joke is that almost nothing gets written between the dips.

1. The pleasantry — freshly written, per the rule above.
2. The body — the calamity, its remedy, and the technical ballast. **One or two sentences.**
3. The ask, in register: "I should be most obliged were you to cast an eye over it."

Then `Your servant,` / the author's name / the PR URL on its own line, so the message is
actionable.

**Budget: 60–90 words before the sign-off.** Count them. Under 60 and you have dropped the
technical detail; over 90 and you are writing a letter instead of the bit. If you are over, cut
metaphor and keep facts — the flourish is what's expendable, not the ballast.

This means you will throw away most of what you learned in Step 2. That is correct. You read the
diff so that the detail you keep is the *right* detail, not so you can fit it all in.

### Multi-change PRs

A PR bundling several changes still gets one body beat. Lead with the change a reviewer most needs
to know about, name it concretely, and let a trailing clause acknowledge the rest exists ("and two
further matters beside"). Do not enumerate — three changes given three beats each is exactly the
sprawl this cap exists to prevent.

### The Lois move

The interruption absorbed into the letter ("Marital concerns continue to bedevil me.") is a
*substitute* for the body sentence, never an addition — use it when the PR's real context offers a
better flat, resigned line than the change itself does. Still three beats.

## Step 4 — Output

Emit the letter in a fenced block so it can be copied cleanly. Nothing before it but a single short
line of context, nothing after it except — if and only if something was genuinely uncertain — one
plain-English note (e.g. "I couldn't tell from the diff whether the backfill is reversible; the
letter stays vague on that").

Do not explain the joke. Do not offer variations unless asked.

## Worked example

For a PR fixing duplicate payment webhook processing with a row lock and exponential-backoff retry,
9 tests, 4 files:

```
Dearest Beatrice,

I trust the smoke off the tanneries has not returned your brother to his fits.
Dip-dip-dip-dip-dip.

Our payments ledger has fallen prey to a rather unexpected duplication, two clerks having entered
the selfsame receipt at the selfsame moment. I have set a lock upon the row in webhook_handler.py,
with re-attempts at doubling delay; four files bear my hand and all nine trials acquit themselves.
Dip-dip-dip-dip-dip.

I should be most obliged were you to cast an eye over it before the week is out.
Dip-dip-dip-dip-dip.

Your servant,
Hassam

https://github.com/acme/payments/pull/412
```

78 words. Note the balance: `webhook_handler.py`, four files, and nine trials are literal and
checkable; everything around them is in costume. Neither half works alone.

## Failure modes

- **Generic letter.** "I have made some improvements to the system" is not the bit. If the letter
  would fit any PR, you did not read the diff.
- **All costume, no body.** Pure metaphor with no file name and no real number. The colleague
  should finish the message knowing what actually changed.
- **Invented numbers.** Every figure must come from `gh`. Getting the test count wrong to improve
  the cadence is the one liberty you may never take.
- **True but misleading numbers.** Citing raw `changedFiles` on a PR padded with lockfiles or
  one-line sweeps. Honest ≠ literal; use the substantive count.
- **Counting with `--json files`.** It truncates at 100 without saying so. Use the paginated API.
- **Guessing the PR.** No full URL means ask, not infer. A letter written about the wrong PR is
  worse than no letter.
- **A recycled or vague pleasantry.** Never reuse "grey lung" or any opener from a previous run,
  and never fall back on "your recent indisposition"-style filler. Name something specific.
- **Breaking character.** No "lol", no "(i.e. a race condition)", no explaining the metaphor. The
  reader works it out; that is the pleasure.
- **Wrong dip count**, or dips after the sign-off.
- **Too long.** Three beats, under 70 words. This is the failure mode that ruins it most often —
  the material is interesting and the register is fun to write, so the letter grows. Cut it.
- **Losing the ask.** However archaic it gets, the colleague must understand they are being asked
  to review a specific PR, and the URL must be there.
- **Acting on the PR.** Never post, comment, approve, or push. This skill writes a message for a
  human to send.
