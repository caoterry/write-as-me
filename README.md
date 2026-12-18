# write-as-me

A Claude Code skill for text that goes out under your own name, such as emails, replies, listings and posts. It keeps Claude writing in written language, in the voice you have approved, and only from the notes you gave it.

[中文说明](README.zh.md)

## Why I made it

I had asked Claude to write closer to my own style. Claude did that by copying how I talk. At the time I was reading the English drafts, and they looked right to me.

On 18 December 2026 I was preparing a MakerWorld listing for a purge bucket, and I read the Chinese draft. It said things like “我入了一台” (roughly "I snagged one") and “往颈里瞄一眼” ("take a peek down the neck"). My reaction was: is this how I normally talk? That was when I realised that spoken style and written style are two different things. I had asked for my style, and what I wanted was the way I write, not the way I talk.

The correction was first saved as a note in one project. A session in another project did not have it, and I had to explain it again. So Claude and I turned it into a skill that every project can use.

## The problems we ran into

| What went wrong | Example |
|---|---|
| Claude copied how I talk. | The listing said “我入了一台”. The final version is “这台 P2S 是 2026 年感恩节打折时买的。” ("I bought this P2S in the Thanksgiving 2026 sale.") |
| Claude wrote half sentences to keep things short. | "Happy with it?" became "Are you happy with it?" |
| I asked for a little humour, and Claude invented a joke for me. | The English draft once opened with "My P2S poops. A lot." My printer does not. |
| Claude made a fact stronger. | The first draft said all of the waste caught on a ledge. Only some of it did. |
| Claude translated the English draft into Chinese sentence by sentence. | Every sentence was correct, and the page read badly. |
| Claude added its own points to my message. | I wanted to say two things. The draft also had an analysis, a follow-up question and a request. |
| The style notes lived in one project. | A session in the next project still wrote the old way. |

## How it works

It is one skill with two layers:

- `SKILL.md` is the method, and it is the same for everyone. It has five rules for a draft, four checks to run before handing a draft over, and the way to keep a profile.
- `voice.md` is the profile. It holds the person's own rules, a table of first drafts against the versions they approved, and samples they approved. The one in this repository is mine. I left it in as a real example.
- `voice.private.md` is optional. It has the same layout as `voice.md` and stays out of git. The skill reads it when it is there.

The method rarely needs to change. Every later correction goes into the profile, so there is only one thing to maintain.

## Use it yourself

1. Copy the `skills/write-as-me` folder into `~/.claude/skills/`.
2. Replace `voice.md` with your own. One or two finished pieces that you wrote or approved are enough to start. Use pieces written for readers, not chat logs.
3. Each time you correct a draft, have Claude add a row to the table.

If you do not replace `voice.md`, the skill tells Claude that the profile belongs to someone else, and Claude uses it only as an example of the layout.

## Does it work?

Claude ran a small test on 18 December 2026, on the Opus model. The notes were made up, and the prompt asked for "a human voice and a little humour".

| | Without the skill (3 runs) | With the skill (3 runs) |
|---|---|---|
| Runs with a sentence that was not in the notes | 3 | 0 |
| Runs with a sentence that had no subject | 2 | 0 |
| Runs with a joke added to the English reply | 1 | 0 |

Without the skill, every run made something up. One of them had me say “我不想在房东的地盘上留纪念” ("I did not want to leave a souvenir on my landlord's turf"). The notes only said that the flat is rented and that I did not want to drill holes.

A second prompt, a short message to a teacher, found a problem in the skill itself. One rule said that humour "comes from a fact in the notes", and Claude read that as permission to build a joke out of the facts. The rule was reworded, and the next three runs had no made-up sentences.

The prompts, the checks and all the numbers are in [tests/README.md](tests/README.md).

## Limits

- My profile rests on a few pieces that I approved on or around 18 December 2026.
- The test uses one set of notes and one model.
- In the test the skill is loaded by hand. Whether a new session loads it by itself at the right moment has not been tested.

## Credits

Claude wrote the skill and ran the tests. The corrections came from me. The licence is MIT.
