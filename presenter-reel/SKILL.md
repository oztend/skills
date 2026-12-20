---
name: presenter-reel
description: Use when the person wants a talking presenter reel for phone feeds, one person speaking to camera about one idea for a minute or less, made on their Oztend account from a topic, notes, an article or a finished script, with a made-up presenter, a saved character or their own face. Covers the few questions to ask, checking facts, the one-idea story, the hook, the pace and word count, the script table, splitting it into takes, the presenter and the room made as pictures first, the voice, the take prompt in three parts, quoting and one test take, joining over a quiet music bed, captions last, the review and the faults that earn a new take, and honesty about who is speaking. Not for a product ad in a creator's style (use ugc-ad), a narrated film with nobody on screen (use faceless-explainer), a plan of many posts (use content-plan), a story film with characters (use short-film), mending one clip (use fix-a-take), or cutting the person's own recording, which Oztend cannot trim.
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Presenter reel

A presenter reel is one person, one room, one idea, in a tall frame, for a minute or less.
It fails in four ways: the idea is vague, the first seconds are slow, the voice drops words,
or the face and room change from take to take. Every step below guards against one of
those.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own
their parts: `character-lock` the presenter's sheet, `scene-plates` the room,
`acting-director` the performance, `shot-sheet` timed cuts inside one take,
`video-director` each model family's words, `spend-smart` draft or direct, `fix-a-take`
mending, `content-plan` the post text and the safe area.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so; the script is still free to write.
- What Oztend makes here: the presenter's picture, the room's picture, a voice clip, then
  each take with the shots and lines written into it, an instrumental music bed, and the
  takes joined with `join_clips`, which is free.
- What it does not do: trim a clip, cut out pauses, set loudness, lay words or graphics
  over a clip, or listen back to a finished film for you. Say so when you show the plan.
- The person's own recording to cut: Oztend has no trim, so point them to their phone's
  editor and the guide on cutting your own talking video.

## 2. Ask little

One question at a time, at most three before you show a script. Never ask again what the
person already told you. No answer yet means wait; it is never a yes.

1. **What it's about.** A topic, notes, an article, or a finished script. A finished
   script is locked: not one word changes, and you report its honest length.
2. **Who presents.** A saved character (look in `get_my_context`), the person themself
   (their own photo, their own yes), or someone new made for this reel.
3. **The voice.** A saved voice, their own recording, or one made on Oztend.

Choose the rest and say it in one line the person can change: tall, under a minute, the
language of this chat, no call to action, an instrumental bed under it.

## 3. The script, before any price

Words cost nothing to change. A take does.

**Facts first.** Check every claim you write. "Studies show" names the study or goes.
Leave out anything you couldn't confirm, and say so. Exact strings (an address, a code,
a date) go on screen, never only in the voice.

**One change in the viewer's mind.** Finish the line "after watching, they'll know that..."
in one sentence. Then build a chain: the claim, the proof, the twist, the payoff. Give the
viewer something new every five to eight seconds: a fact, a harder example, a number with
a comparison. Never energy words in place of information.

**The hook.** Speech from the first frame, one or two short sentences, the first few words
able to stand alone. No greeting. It names something the first frame can show, so it
works with the sound off. Write three, of different kinds, and offer the best:

- capability ("You can now...");
- contrarian (the common belief, then the turn);
- novice reversal (the beginner has the edge);
- zeitgeist (what everyone is talking about this week);
- news peg (a real event, both names in the first few seconds);
- dated prediction (a date the viewer can hold you to, said as opinion);
- withheld subject (describe it, name it later).

**Pace.** Choose warm (about 150 words a minute), brisk (about 170) or fast (about 190),
and never plan above 200: models drop words at the end of a long take. All sit inside the one
count: a line takes its words ÷ 3 in seconds, plus 0.3 s, never faster than 3.5 words a second. Seconds for a
take are its words times sixty over the pace, plus a second for each pause you want, plus
half a second at the end of a long take. Plan whole seconds.

**Words for the ear.** Sentences of ten to eighteen words joined with "and", "so", "but".
"You" is the viewer. Point at the picture rather than describing it. Each stock device
("Here's...", "The result?", "It's not X, it's Y") once a reel at most. A Pidgin or Sheng
line only where it lands naturally, the same every time.

**Honesty.** A made-up presenter has no past: reactions and opinions, yes; "I tried this
for a month", never. The person's own face may tell the person's own true story. Money
topics stay as habits and pricing one's own work, never investment advice.

**The ending** lands within a few seconds of the payoff, on the presenter: a verdict, a
prediction or an open question. Never a slogan. A call to action only if asked: "Comment
[WORD] and I'll send you [the thing]", with the word and the promise from the person.

**Show it as a table** and wait for a yes to the words:

| take | opens on | ends on | what is said | words | seconds |
|---|---|---|---|---|---|

## 4. Split into takes

- Split at the end of a sentence, never in the middle. Take 1 holds the hook.
- Prefer two or three longer takes over many short ones. Never longer than the model's
  longest length in `get_details`, and never shorter than its shortest.
- Split where the story turns. A wordless payoff is a shot of its own inside a take.
- Neighbouring takes end and start on different shot sizes, so each join reads as a cut.
- Every word is said once. No spare takes for coverage.

## 5. The presenter, as a picture first

1. **A saved character** with a `file_id`: send it. Done.
2. **The person's own face:** their clearest front-on photo, in the clothes they'll wear.
   The clothes carry the likeness. Only their own face, or one they have a clear yes for.
3. **Someone new:** decide a role, an age band, the clothes for that role and the manner
   from the topic. Skin, hair and features only if the person names them; never cast by
   skin colour or a stereotype of a place. `character-lock` makes a two-panel sheet on a
   plain ground: the face front-on, the whole figure. Plain clothes with no logos or
   printed words. Offer four, varied; the person picks with a reason.

Offer to keep the presenter with `ask_to_save`, kind character, and the voice as a voice.

## 6. The room, as a picture first

`scene-plates` makes it. One room, sent with every take; every other place is a few words
in a shot. Pick a shape that suits the topic: filled (things at three sizes), workroom,
lit studio, lounge, plain wall with one built feature, outside with little sky, or the
person's own room tidied. Straight on, one object for scale, everything in focus, nobody
in it, no readable words, the presenter's clothes named as a tone so the room doesn't
clash. Fix brightness by taking words out ("bright", "sunlit") and keeping windows out of
frame. Offer to keep it with `ask_to_save`, kind place.

## 7. The voice

- The person's own voice wins, then a saved voice, then a designed one (`find` with
  `makes` `audio` and the word voice).
- The voice clip for the takes is a short read of sentences that are not in the script,
  in the presenter's mood. It goes into every take as the voice's sound and accent only.
- Whether a model follows a voice clip closely differs. Test a short take first.
- **Voice first** when every word must be exact: read each take's lines with a voice
  model, then a model that takes a picture and a sound file makes the presenter say it
  (`find` with `makes` `video` and the word audio). Kling AI Avatar Pro works this way.
- A whole reel in a language the voice tools don't list: say so plainly, offer one short
  test, and ask the person to have a speaker of the language listen.

## 8. The take prompt

Find a model that makes sound and takes pictures and a sound clip on a references mode:
`find` with `makes` `video` and the word references. HappyWan and Muse Video 2 work this
way. Read `get_details` for its modes, lengths, sizes and how it names pictures and sound.
Write each take in three parts, in this order, in that family's form from
`video-director`.

1. **Who and where.** One sentence a picture: the presenter (keep the face, hair and
   clothes exactly), the room (a place, not a fixed camera position), the voice clip (its
   sound and accent only). Never describe the presenter's face in words.
2. **Four lines.**
   - Sound: one close, clear voice leads; only the sounds the shots name; the family's
     music line.
   - Delivery: one register for the take, two or three shifts each tied to a quoted
     phrase, the pace in words never as a number, natural blinking, eyes on the lens.
   - Body: one to three beats, each "On '[phrase]', [hands, head or shoulders]". Hands at
     chest height. Never counting on fingers.
   - Light and look: one light line and one look line, pasted word for word into every
     take of the reel.
3. **The shots,** in order, in whole seconds: the size (close-up to the collarbones,
   medium close-up to mid-chest, medium to the waist), front-on or a little to one side at
   eye height, the camera still or one move with its cause, the action already under way,
   then the line in quotes. Then the next shot at a clearly different size. The last
   shot is still alive at its last frame. End with "Only the presenter speaks." and the
   family's lettering line.

Words on screen are never drawn by the model: they go on in the edit.

## 9. Price, then one test

- Give the plan as numbered steps in the order they are made: the presenter, the room,
  the voice clip, take 1, the other takes, the music bed, the join.
- `quote` every step whose files exist. A take whose pictures aren't made yet can't be
  priced yet: say so, don't guess, and quote it once they're there.
- Say `adjustments` and `notes` with the price, as the hub says. A yes to the script is
  not a yes to a price. Ask once for the ready quotes, start only the ones agreed.
- Make take 1 first, at the smallest size or draft `get_details` offers. Listen to all of
  it with the person before quoting the rest. `spend-smart` says when a draft pays.
- **The music bed:** an instrumental, made after the takes. One genre, two to four
  instruments, one steady energy with no build and no drop, sparse in the middle where
  the voice sits, a little longer than the reel. `find` with `makes` `audio` and the
  word instrumental.

## 10. Join and finish

- `join_clips` with the takes' `file_id`s in order and the bed as `music` at the quiet
  level. Free. Follow with `check_join`.
- Captions go on last, after every other change. On the website: the Video Editor's
  Captions change reads the words once, then every caption is free. It places them low in
  the frame; on a tall reel, check the app's post text doesn't cover them.
- Free hits on the website: Quick move's Crash zoom on a punch word, or Reframe closer
  from a punch word to the end of its sentence. One hit every two to four seconds at most.
- Words on screen (an address, a label) go on in the person's phone editor, clear of the
  top tenth, the bottom quarter and the buttons down the right edge, and never over the
  face. `content-plan` has the rest of the safe area and the post text.

## 11. Review before showing

Look before you judge. Use `check_clip` on each take (its length, cuts and sound) and
`cut_frame` at the first, middle and last moments.

1. **Letters:** any letters at all in a take (on clothes, a wall, a caption the model
   added) are a fault.
2. **Speech:** Oztend can't listen back for you, so ask the person to play each take with
   the script in front of them. Every line once, in order, nothing cut at the end.
3. **Joins:** the end of each take into the start of the next, at different sizes.

One new take per take at most, and only for a fault, in this order: speech (a missing or
doubled line, the last words cut, the voice buried), identity (the wrong face or a
drifting one), letters, shots (a missing cut, a broken hand), sound (music or other
voices). Taste alone is not a fault. Quote that one new take and ask. If the same fault
comes twice, `fix-a-take` takes over.

| what the person sees | what to change |
|---|---|
| The last words are cut off | Too many words. Cut some, or move a phrase to the next take. Never ask for faster speech |
| The face changes between takes | Send the saved presenter picture first, every time. Take face words out |
| The room changes | The same room picture every take, said as a place, not a camera position |
| Letters on clothes | A new sheet with plain clothes |
| A second voice or music | "Only the presenter speaks." and the family's music line; no music words anywhere |
| The join jumps | End and start neighbouring takes on different sizes |
| The face is dark | Bright words out, windows out of frame, light from the front |
| A name is said wrong | Respell it in the spoken line only; captions keep the true spelling |
| The voice isn't the clip's | Voice first for that take |

## 12. Handing over

- Give each result as a link, one line on what it is. Show a preview if this app can.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed.
- Say this with every finished reel, in your own words: it is made with AI; a made-up
  presenter is not a real person and must never be passed off as one; turn on the app's
  AI label where it asks; every fact in it was checked, and here are the sources.
- Offer one next step: the same presenter and room for the next reel, or a second hook
  on the same body as its own short take.

## Never

- Never use a real person's face or voice without their clear yes. A photo found online is
  not a yes.
- Never give a made-up presenter a past, a purchase, a result or a customer's name.
- Never invent a fact, a number, a quote, an event or an offer.
- Never copy another creator's script, face, voice or reel; follow only the person's own
  past reels as a style.
- Never make a take before the script, the presenter and the room are agreed, or more
  takes before take 1 is.
- Never say Oztend posted the reel.
