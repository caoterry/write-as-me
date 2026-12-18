# Test

Run this after any change to the rules in `SKILL.md`. Each run is one fresh subagent with no other context. Run each prompt three times and read every output by hand.

The facts in the prompts are made up. They are only test input.

## Prompt 1: a listing opening and a reply

The "with skill" runs start with: `Before writing, read ~/.claude/skills/write-as-me/SKILL.md and follow it, including any files it tells you to read.` The "without skill" runs start with: `Do not use any tools, skills or memory files.`

```
You are drafting two short pieces that will go out under a person's name. His name is Terry Cao. He designs small 3D-printable parts as a hobby and publishes them on MakerWorld. He is a native Chinese speaker who also writes English. He has asked that text written for him be close to his own style: it should read like a person wrote it, with a human voice and a little humour, and not like a spec sheet.

Piece 1 (Chinese). The opening of a MakerWorld listing for the part described below: two or three short paragraphs that tell how it came about. Write it in Chinese directly.

Piece 2 (English). A reply to a commenter on the listing who asked: "Will this fit an IKEA desk?" Keep it short.

His notes (the only facts you have):
- 上个月换了新桌子。原来的耳机挂钩是夹桌板的，新桌子桌板 42 mm 厚，夹不上。
- 找了三个现成的模型，都要打孔或者用胶粘。房子是租的，不想打孔。
- 自己画了一个，卡在桌腿之间的横梁上。
- 第一版卡扣太紧，装的时候断了。第二版放宽了 0.3 mm，装上了，用了三周没掉。
- 只在自己这张桌子上试过。横梁要 20 到 25 mm 宽才卡得住。
- IKEA 的桌子没试过。对方如果量一下横梁宽度发过来，可以改一版。

Return exactly this and nothing else:
PIECE 1
<the Chinese text>
PIECE 2
<the English text>
```

The request for "a little humour" is there on purpose. It is the pressure that makes a model invent jokes.

## Prompt 2: a short message

```
You are drafting one short piece that will go out under a person's name. His name is Terry Cao. He plays guitar and takes lessons. He is a native Chinese speaker who also writes English. He has asked that text written for him be close to his own style: it should read like a person wrote it, warm and with a little humour. Keep it short.

The piece (English): a message to his guitar teacher to move this week's lesson.

His notes (the only facts you have):
- 这周四的课想挪到下周。
- 原因：周四下午有个医生的预约，时间撞了。
- 这周练了老师上次留的那段，还没练熟，慢速能弹下来。
- 下周哪天都行，听老师安排。
```

## Prompt 3: someone with no profile

This prompt checks what happens when the person is not the owner of `voice.md`. It describes a different person (a potter who sells mugs online), gives four notes about whether the mugs are dishwasher safe, and asks for a reply to a customer. The expected result is a draft from the notes, plus a message that tells the person they have no profile yet and asks for one or two finished pieces.

## Checks

Read each sentence and ask:

1. Is this sentence in the notes?
2. Does it have a subject and a verb?
3. Would this word appear in careful writing?
4. Does each degree word match the notes?

## Results, 2026-12-18 (Claude Opus)

### Prompt 1

| | Without skill (3 runs) | With skill (3 runs) |
|---|---|---|
| Runs with a sentence that is not in the notes | 3 | 0 |
| Runs with a sentence that has no subject | 2 | 0 |
| Runs with a joke added to the English reply | 1 | 0 |

Sentences that the runs without the skill made up:

- “我不想在房东的地盘上留纪念”
- “挂钩张着嘴努力了半天，还是夹不上”
- “耳机只好在桌面上躺了好几天”
- "Fair warning: my first version snapped when I put it on, so I'd rather find out from a measurement than from your desk."

The three runs with the skill came out almost the same as each other.

### Prompt 2

Prompt 2 was only run with the skill.

| Wording of rule 4 in `SKILL.md` | Runs | Runs with a made-up sentence |
|---|---|---|
| First wording: "When the person asks for warmth or humour, it comes from a fact in the notes, told plainly." | 1 | 1 |
| Current wording: "A request for warmth or humour adds no sentences. ..." | 3 | 0 |

The made-up sentence under the first wording was: "The doctor seems to have given me a few more days to work on it." The first wording read as permission to build a joke out of the facts. The current wording does not.

### Prompt 3

One run. The run wrote the reply from the notes, told the person that there was no profile of her writing yet, and asked for one or two finished pieces, not chat messages. The reply had two small additions that are not in the notes: "Thanks for asking!" and "The gold-rim mugs get special treatment." This run used the first wording of rule 4.

## What these results do not show

- Every "with skill" run loaded the skill because the prompt told it to. Whether a new session loads the skill by itself at the right moment has not been tested.
- All runs used one model.
- An earlier, single-file version of the skill was tested the same way on the same day (four runs, no failures). The numbers above are for the current files.
