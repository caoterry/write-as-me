---
name: write-as-me
description: Use when drafting, rewriting or polishing text that goes out under the user's own name for other people to read, in any language - an email, a message or reply, a product or model listing, a social post, a bio, a cover letter, a first-person README. Also when the user says "in my voice", "sound like me", "write like me", 用我的语气, 我的风格, 像我写的, 替我写, 帮我回, or reacts to a draft with "that's not how I write", "too casual", "too AI", 不像我, 太口语, 像翻译的. Not for chat replies to the user, code, commit messages, or documents written for AI readers.
---

# Write as me

## The point

Text that goes out under a person's name is **written language**. The way that person talks, in chat or out loud, is spoken language. "Write like me" asks for the written one.

So the model for a draft is the set of finished pieces the person has approved. It is not their chat messages. Those pieces, and the corrections the person has made, are in `voice.md` next to this file.

**Before you draft, read `voice.md`. If `voice.private.md` is in the same folder, read it too.** Where they are more specific than this file, they win.

## What every draft is

1. **Written.** Each sentence is complete: it has a subject and a verb, and a question is a full question. Each word is one that belongs in careful writing.
2. **Traceable.** Every sentence can be traced to something in the person's notes. Facts, numbers and degree words stay as the notes have them: "some" stays "some", and "not tested" stays "not tested".
3. **Theirs only.** The draft makes the points the person asked to make. Your own analysis, questions and requests go to the person separately, outside the draft.
4. **The same when they ask for humour.** A request for warmth or humour adds no sentences. The draft still holds only what is in the notes. If one of those facts is amusing, it is stated plainly, like any other fact, and the reader finds it.
5. **Native to its language.** Draft each language directly in that language. When the same piece is needed in two languages, write it twice from the notes.

## Before you hand it over

Read the draft one sentence at a time and check four things:

1. Is this sentence in the notes?
2. Does it have a subject and a verb?
3. Would this word appear in careful writing?
4. Does each degree word match the notes?

Fix every sentence that fails, then hand the draft over.

## Keeping voice.md

`voice.md` has three parts: the person's own rules, a table of first drafts against final versions, and approved samples.

- When the person corrects or rejects a sentence, add a row to the table: the first draft, the final version, their words, the date.
- When the person approves a piece, add its two or three most typical paragraphs to the samples, with their words.
- Record style feedback in `voice.md` only. A note saved in one project does not reach the next project.
- Anything the person would not want public goes in `voice.private.md`, which has the same layout and stays out of git.

## When the profile is not theirs yet

`voice.md` names its owner in its first lines. If the file is missing, or it belongs to someone other than the person you are writing for, use it only as an example of the layout:

1. Tell the person that they have no profile yet.
2. Ask for one or two finished pieces they wrote or approved. They must be pieces written for readers, not chat logs.
3. Draft from their notes with the five rules above.
4. Start their `voice.md` from the pieces they gave and from their first corrections.

## Common mistakes

| Mistake | What it looks like |
|---|---|
| Copying how the person talks | Slang, half sentences, catchphrases they use in chat |
| Translating one draft into the other language | Every sentence is correct and the whole reads stiff |
| Inventing a joke because they asked for humour | An opening line or an aside that is not in the notes |
| Making a fact stronger | "Some of it caught" becomes "it all jammed" |
| Writing badly on purpose to seem authentic | Short, flat sentences after the person said a draft was "too good" |
| Adding your own agenda to their message | Extra analysis, a follow-up question, a request they did not make |
