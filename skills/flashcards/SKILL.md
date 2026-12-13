---
name: flashcards
description: Add spaced-repetition flashcards to any markdown document.
version: 0.3.0
author: amac
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [flashcards, spaced-repetition, obsidian, learning]
    related_skills: [obsidian]
---

# Flashcards

Write spaced-repetition flashcards into any markdown document. Cards use the obsidian-spaced-repetition plugin format: single-line `Question::Answer` entries. The plugin reviews them over time.

## When to Use

- The user asks for flashcards, review cards, or study questions for a document or a folder of documents.
- Works on any markdown file. No vault, git layout, or note template is assumed.

## Card format

Cards live under a `## Flashcards` heading, one card per line:

```
## Flashcards
#flashcards

Question?::Answer
```

- Single-line `Question::Answer`. No multi-line cards.
- Reversed cards (`Question:::Answer`) only when the user asks.
- Every question has exactly one correct answer. Reject prompts with several valid answers, like "name the benefits of X".
- The learner must produce the answer. No yes/no, recognition, or "which of these" prompts. Recall tests beat recognition tests for retention.
- Build context into the question text when it helps: a sentence around the missing fact. The plugin has no cloze format, so the context lives in the question.
- The plugin appends an `<!--SR:...-->` line after each review. Never write or edit these lines.
- Tag: use `#flashcards` by default. If the document has an `area:` field in its frontmatter, or the user names a deck, use `#flashcards/<area>`. Add topic subtags for finer navigation and training in the spaced-repetition app: `#flashcards/<area>/<topic>`, e.g. `#flashcards/system-design/databases`. In a folder of related documents, reuse a tag that is already there: `grep -rh '^#flashcards' <folder> | sort -u`. Add a new tag or subtag only when none fits.
- Never put review intervals or scheduling hints in cards. The plugin schedules reviews.

## Procedure

1. Resolve targets. Use the paths the user names. For a folder, find documents with no `## Flashcards` section or no cards. The scan must ignore fenced code blocks, because code like `String::new()` contains `::`:

   ```sh
   for f in <folder>/*.md; do awk '/^```/{f=!f; next} !f && /::/' "$f" | grep -q . || echo "$f"; done
   ```

2. Read each document in full. Skip stubs with no real content and list them as skipped.
3. If the section is missing, add `## Flashcards` at the end of the document.
4. Replace a bare `#flashcards` placeholder or a template comment with the resolved tag.
5. Write cards by the density rules below. Append only. Never delete or rewrite existing cards.
6. Report per document: cards added, or `skipped: reason`, plus the total count.

Process a folder in batches of five. Offer the next batch after each one.

## Density

- No card limit. Scale cards to the document's distinct core ideas, not to a fixed number.
- One card per core idea. Merge facts that are always recalled together. One card per bullet makes trivia.
- One fact per answer. If an answer needs "and" or a list, split the card. Never card a whole list or a set of steps as one item.
- Every core idea in the document must be testable by at least one card. Minor details and examples need not be.
- Prefer cards that test understanding: "why", "which to choose when", "what breaks if". Questions must be answerable without seeing the document. Answers stay short.
- Card only content the document explains. Flag assertions the document never explains in the report instead of making cards from them.
- Source every card from the document's own text. Never add facts that are not in the document. If the document is wrong or thin, say so in the report.

## Fixing failing cards

Off by default. Enter this mode only when the user reports cards that keep failing.

- The fix is to change the card, not to review it more. Re-reviewing an unchanged card fails again.
- Propose the change, then apply it only when the user approves. This is the one case where existing cards may be edited.
- Split a card that tests two ideas into two cards.
- Narrow a question that has several right answers down to one.
- Add context to an ambiguous question.
- If a rewritten card fails again, say so and leave it. Do not rewrite in circles.

## Hard limits

- Edit only the `## Flashcards` section. Never touch other sections or frontmatter.
- Do not bump an `updated` field. Do not commit anything.

## Pitfalls

- Cards that need the document to answer test recognition, not recall.
- A question with several valid answers becomes a leech: the learner keeps failing a card that cannot be answered cleanly.
- Hand-written `<!--SR:...-->` lines corrupt the review history.
- New cards that duplicate existing ones waste review time.

## Verification

- Every new card is a single-line `Question::Answer` under the section tag.
- Every question has one correct answer and requires production, not recognition.
- No answer in a new card spans two facts.
- No existing card, SR comment, or other section changed, except approved leech fixes.
- Every card fact appears in the document text.
- The report lists every document processed and its card count.
