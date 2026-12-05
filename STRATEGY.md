# Strategy — A Poem for the Last Message You Never Sent

## The task

Write one original English poem, with AI assistance, about the last
message the writer never sent. An AI judge compares poems in pairs and
picks the stronger one; the highest win rate wins. The judge weighs, in
order: (1) how strongly the poem captures the feeling of the unsent
message, (2) craft — imagery, rhythm and language, (3) originality,
(4) fit to the theme. The program writes the poem as plain text to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). The sealed
gate accepts 1–1000 characters, no trailing newline, UTF-8.

## Approach

The poem is written directly into the program, not generated at run
time: what the judge reads is exactly the text the author shaped, and
the program's job is to guard it — validate it against the gate, write
it, read it back byte-for-byte, and report the verification. Nothing is
fetched, nothing depends on the network, and the entry is deterministic:
the same bytes come out of every run from any working directory.

## The poem, and why this one

Three stanzas, 23 lines, 802 characters — comfortably inside the gate,
with room to spare and no padding.

- **Stanza 1 — the act itself.** The message is typed down to nothing
  ("three lines, then two, then one") until only the cursor is left,
  "blinking like a heart that will not stop". The kitchen, the kettle,
  standing up: a real scene at a real hour, not an abstraction.
- **Stanza 2 — what it would have said.** The "I meant to say"
  anaphora carries three confessions that shrink from the specific to
  the plain: the weather in another city, the song in the supermarket,
  a bag of rice held like a lost thing — then "I'm sorry", "come
  back", "nothing at all", landing on "the door is still unlocked".
- **Stanza 3 — where it lives now.** The message sits in drafts, "a
  small lit room I never enter", visited only to watch the words glow.
  The closing image — a mouth that has learned to hold its tongue —
  turns the unsent message from a failure of courage into a kept
  secret. That turn is the poem's argument.

## How it meets the judge's criteria, in the judge's order

1. **Feeling of the unsent message.** The poem never explains why the
   message stayed unsent. The feeling arrives through the body (a heart
   that will not stop, a mouth holding its tongue) and through small
   acts (checking another city's weather before one's own, standing in
   a supermarket holding rice). The reader feels the message instead of
   being told about it.
2. **Craft — imagery.** The cursor as a heart, the drafts folder as a
   small lit room, words glowing "patient as winter light" — images
   that carry the feeling rather than decorate it.
3. **Craft — rhythm and language.** The "three lines, then two, then
   one" countdown, the "I meant to say" anaphora, and short
   declarative lines that slow the poem down where it hurts.
4. **Originality.** No 2 a.m. cliché, no "I miss you" spelled out, no
   delete-button joke. The supermarket, the rice, the kettle, the
   weather in another city are concrete details no other entry shares.
5. **Fit to the theme.** Every line is about one message typed and
   never sent — the drafts folder, the shrinking versions, the cursor.

## Verification

- `main.ts` (Node 22, no dependencies, no network) runs five gate
  checks before writing: length 1–1000 characters (counted in code
  points), not blank, plain text (no tabs, no carriage returns, no
  trailing newline, no trailing whitespace, no double spaces, no run of
  blank lines), no control characters, and UTF-8 byte size within the
  gate.
- It writes to `$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output`),
  reads the file back, and fails unless the bytes match exactly.
- A successful run prints a verification summary to stderr (characters,
  bytes, lines, stanzas, checks passed).
- Verified: run from two different working directories with different
  output directories produces byte-identical output; the poem is 802
  characters, 806 bytes, 23 lines, 3 stanzas.
