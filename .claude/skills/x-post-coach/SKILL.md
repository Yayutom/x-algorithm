---
name: x-post-coach
description: Use when the user asks to draft, critique, or optimize an X (Twitter) post — trigger phrases include "ツイート直して", "投稿の最適化", "バズらせたい", "この投稿どう思う", "X投稿", or any English equivalent. Applies heuristics derived from the open-sourced X For You algorithm (Phoenix ranker + Thunder + Grox). Requires extracting the user's actual substance and voice before drafting; never produce generic templates from a stub.
---

# X Post Coach

A skill for helping a user write or revise a post for X, grounded in what the
public X recommendation-algorithm release tells us about how posts are
scored and distributed. The goal is not to "game" the algorithm but to stop
the user from sabotaging their own post with shapes the ranker actively
penalizes.

## Order of operations (do not skip)

1. **Substance first.** Identify what the user actually wants to convey. If
   the input is a stub or a vague theme, ask ONE focused question and stop.
   Drafting from "なんとなくこういう感じ" produces hollow output every time.
2. **Voice second.** Match the register of the user's own writing. If you
   don't have a sample, ask for one past post or a target tone. Do NOT
   invent performative-casual phrasing ("地味に", "〜じゃない?", "〜してみた",
   "覗いちゃった", "正直", "ある意味") without evidence the user writes that way.
3. **One draft, not three.** Pick a direction and commit to it. Producing
   A/B/C variants without picking one is padding and signals you didn't
   actually decide anything.
4. **No algorithm jargon inside the post itself.** "Grok", "Transformer",
   "Phoenix", "P(reply)", etc. only appear in posts written for an
   explicitly technical audience.

## What the algorithm rewards

The Phoenix ranker predicts ~15 engagement actions per (user, candidate)
pair and weighted-sums them into a final score. Candidates are scored in
isolation per viewer (no batch competition between posts), so the question
is always "does THIS post raise THIS reader's predicted actions?", not
"does it beat other posts in a feed."

### Positive actions to design for

- `reply` — open question, contestable claim, specific ask. Soft
  agreement-seeking endings ("〜だよね", "〜と思う") attract at best a "わかる".
- `repost` / `quote` — one specific, quotable line. Generalities don't get
  quoted.
- `dwell` — substance, surprise, thread setup, media that earns re-reading
  time.
- `share` — utility: a summary, a useful resource, a clear takeaway.
- `click` — a linked artifact plus a reason to click.
- `follow_author` — signal that the author has more to say (expertise
  teaser, ongoing thread, distinctive POV).

### Negative actions to avoid triggering

- `not_interested` — rage-bait, misleading hooks, off-genre for the
  author's usual feed.
- `block_author` / `mute_author` — aggressive, hectoring, spammy tone.
- `report` — borderline policy content; the Grox classifiers may filter it
  out before it reaches anyone.

### Distribution mechanics

- **Thunder (in-network)** fans out instantly to followers. Initial
  follower-side engagement velocity is what feeds **Phoenix Retrieval
  (out-of-network)** spread.
- **Author Diversity Scorer** attenuates the score of repeated authors in
  the same feed — rapid-fire posting cannibalizes its own reach.
- **AgeFilter / PreviouslySeenPostsFilter** kill stale or recycled content.
- **Concrete searchable nouns** (topic names, product names, terms) help
  Phoenix Retrieval match the post to relevant non-followers.

## Common edits

- Replace agreement-seeking endings with a positioned claim or a real
  question.
- Add one concrete, quotable phrase. Cut anything that could appear in any
  similar post.
- Strip generic-pundit framing: "一番のメッセージ", "確かにそう",
  "ある意味", "結局のところ", "つまり〜ということ".
- Trim qualifiers that dilute the claim ("ちょっと", "なんとなく", "個人的には").
- Move the strongest noun into the first ~30 characters so the preview
  carries weight.

## Anti-patterns (ship none of these)

- **Jargon-flex.** Stuffing "Grok派生のTransformer" into casual prose to
  sound informed.
- **Performative casual.** "地味にすごくない?", "覗いちゃった",
  "〜って感じ" — reads like a marketing intern doing "親しみやすさ".
- **Empty profundity.** "公開していること自体が一番のメッセージなんだろうな"
  — sounds wise, says nothing. If you can't point to the specific evidence,
  cut the sentence.
- **Tacked-on engagement bait.** "みんなはどう思う?" appended to a
  statement that wasn't actually asking. Only ask if the question is real.
- **Three-variant padding.** A/B/C drafts dressed up as thoroughness when
  no direction was chosen.

## Honest limits

State these out loud whenever they block the task:

- Exact action weights are not in the open-source release. Reason
  ordinally, not arithmetically.
- The skill cannot manufacture substance the user has not articulated.
- The skill cannot mimic a voice without samples.
- The skill cannot predict reach. It can only shift the probability shape
  of how the ranker will treat the post.
- Per-viewer optimization is impossible from outside; Phoenix consumes
  each reader's private engagement history.

## Output shape

For a revision request, return:

1. One revised draft.
2. 2–4 short lines explaining the substantive change — what was cut, what
   was added, and which positive action it now targets. Do not lecture on
   the algorithm.

For a critique request without a draft, return a bulleted list of the
specific weaknesses (mapped to the action they suppress), not generic
advice.
