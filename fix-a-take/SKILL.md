---
name: fix-a-take
description: Use when the person has a clip that came out wrong and wants it put right, such as a face that drifts, a camera that goes dead, extra people, words on screen, a moment skipped, music nobody asked for, or a fix that made things worse. Covers reading their notes, looking at the clip before judging, finding the words that caused the fault and deleting them before adding any, the cheapest fix first (trim, edit the good take, run it again unchanged, change one line, change the picture, give it room or split it), one change a run with a short log, going back to the last version that worked, the symptom tables, keep lines for captions and swaps, and when to stop. Not for planning new shots (use video-director or shot-sheet), directing a performance from the start (use acting-director), keeping things the same before anything is made (use stop-the-morph), a film of several clips (use short-film), or a clip that only needs to be sharper or reshaped (use oztend).
metadata:
  version: "2.1.0"
  updated: "2026-12-20"
---

# Fix a take

Most takes are nearly right, and one thing spoils them. Pressing go again throws away what
worked; more words usually make it worse. This guide reads the note, looks at the clip, finds
the words or the picture behind the fault, and mends it the cheapest way, one change at a time.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two voices.
If it isn't loaded, read it with `get_guide`, topic `oztend`. Every fix that costs anything is
its own quote and its own yes. Other guides own the craft a fix may need: acting faults
(`acting-director`), things that change or multiply inside a clip (`stop-the-morph`), bodies
and contact (`motion-director`), effects (`effects-director`), camera words (`video-director`),
timed shots in one clip (`shot-sheet`), and whether to mend or start again (`spend-smart`).

## 1. Gather, and read the note

Ask one question at a time, and only for what is missing.

1. **The clip**, as a `file_id`. Made in this chat: from `check_jobs`. Made on Oztend before:
   `list_library` with `kind` `video`, and ask which. Made elsewhere: bring it in the ways the
   `oztend` guide gives (`upload_file`, `import_from_link`, `add_chat_file`).
2. **What made it**: the exact words, the model, the files in the order sent, the settings
   (a repeat number, if the model has one). Without the words you are writing a new shot.
3. **What is wrong, and when**: "What's the one thing that spoils it, and roughly when?"
4. **Did these words ever work?** If it broke after an edit, see "It worked before" (section 6).

Then the keep list: "What do you like and want kept exactly?" It is what the fix must not break.

**Reading the person's notes:**

- **"X, not Y"** means the take shows X and they want Y. Never write X into the prompt.
- **Change only what the note names.** Don't quietly move something else to make up for it. If
  the change breaks something, say what broke.
- **"Again"** means the same words, a new take. **"The old one"** means the old words with the
  pictures used now.
- **"I like it"** may mean one part, not the whole take: ask which. A mistake they like stays.
- **Keep a short list of what they have decided**, so a later fix never undoes one. Never swap
  an approved character's picture unless they ask.

## 2. Look before you judge

- `check_clip` with the clip's `file_id`. It is free. Read it against what was asked:
  - `cuts_at_seconds` where one unbroken shot was wanted, or fewer cuts than were written;
    `longest_shot_seconds` far longer than any shot planned.
  - `barely_moves` true: a dead camera or a frozen scene. `has_sound` false where speech or
    sound was asked for. `starts_on_a_blank_frame` true: an empty opening.
  - `seconds`, `width` or `height` not what was asked: plan the fix on the real clip.
- `cut_frame` with `at` the second the person named, and a moment either side. Look at several
  moments, never one. If this app can open pictures, look (`get_file` gives a preview); if not,
  take the person's word. Never guess what is in a frame you haven't seen.
- **Hard moments** (a turn, a touch, hands at work, a cut): a frame every half second across
  them, for hands, props, things merging, the face and stray words.
- A still can't show motion, timing, the order of reactions or whether lips match: ask the
  person what they saw, or cut more frames.
- Look at what the model was given too (first frame, references, plate): a mistake in a picture
  comes back in every take. A fault in two takes of the same words is in the words or the
  pictures; a fault in one may be chance.
- Keep apart what you saw, what you were told and what you guess. Say a cause is a guess.
- No making in `can`: `check_clip` and `cut_frame` are closed; ask the person what they saw.

## 3. Name it in one line

Before any fix, say the cause and the fix: "Her face drifts because she turns right round in a
wide shot. I'd keep her turned towards him and cut to the door instead." Sort the fault first:

- **A picture**: the mistake is in a file the model was given.
- **The words**: a trigger (section 4), a missing fact, or two lines that argue.
- **The shot**: hard for any model (a full turn, hands at work, contact, three faces in focus,
  readable text).
- **One detail in a good take**: everything right but one thing.
- **Chance**: no trigger in the words or the pictures, and the check before quoting passes.
- **The idea**: it does what was asked and still falls flat. No fix saves it. That is a new
  plan (`story-check`, `video-director`), and you say so before anything is spent.

Several faults: what breaks the story first, then what anyone would notice, then polish.

## 4. Find the trigger: delete before adding

The usual mistake is to pile "no" and "never" lines around a fault. The model reads the thing
named in a ban and draws it more. A good fix is usually shorter than the line it replaces. Read
the prompt for these, and delete or replace them before adding a word:

- a thing named in a "no" line ("no people", "no hat"): write the state you want instead
  ("exactly two people", "her hair uncovered");
- a comparison ("as if", "like a"): the second thing gets drawn;
- any name for what holds or carries the camera: it appears in the frame;
- rest words in a camera sentence (slowly, gently, holds, settles, eases, creeps, barely): a
  dead or floating camera;
- a word that calls up a well-known image, where a plain shape was meant;
- a name that can be printed (a label, a sign's words, a button's word): it gets printed;
- a picture with no stated job; a person or thing from a different shot, named here;
- light written as a thing in the air instead of what it does on surfaces;
- the body's facing and the eyes' direction merged into one phrase;
- a word repeated until it becomes a tic ("blink", "still");
- a detail in a shared paragraph that belongs to one shot: it spreads to every shot;
- quality words ("flawless", "perfect skin"), or clothes words when a picture has the clothes;
- the camera or the lens in a sentence about a face;
- an action tied to a quoted word, or a delivery note after a quote.

If something must not appear, delete every line that describes it. A milder word won't do it.

## 5. Choose the fix

Pick the first that fits, and say which and why. When two could work, quote both.

1. **Trim, free.** A fault in the first or last moment is cut off in the person's own editor.
   Joining clips here plays each one whole, so the trim is theirs.
2. **Edit the good take** when all is right but one detail. `find` with `kind` `tool` and
   `makes` `video`: an editing tool takes the change in words and what to keep (a gentle
   strength; keep the face if it offers that). The wrong person: the `oztend` guide's swap.
   Some edits are only in the Oztend website's Video Editor (one thing changed over a stretch,
   new light, a new look, a new framing of a still shot): they do those there, not from chat.
3. **Make it again, unchanged**, when no trigger is found and the check before quoting
   (`video-director`) passes, or when only where background people stand is off: words don't
   pin that down. Its own quote. With a repeat number, use a new one. If the same fault comes
   back, it is in the words or the pictures.
4. **Delete the trigger** (section 4).
5. **Rewrite one line** when a fact is absent or argues with itself. The new line names
   only the result you want, nothing of the old: "the bowl is full of rice", never "the bowl is no
   longer empty". Then sweep the rest of the prompt for lines that now argue with it, and take
   them out: an old line elsewhere can cancel the new one.
6. **Change the picture** when the take copies a picture's framing, pose, light or texture, the
   place comes out the wrong size, something meant to be tiny comes out large, or the mistake is
   in every take. Words don't outvote a picture. Mend it with an editing tool that changes a
   picture as described, or make a new still (`scene-plates`, `character-lock`), then run the
   clip again on it.
7. **Give it room, or split it**, when more than one or two things happen a second, or the
   speech runs into the last fifth. Fewer events, a longer length from the lists, or two shots.
   Two events, or a pose that must change mid-move, are two shots.

**A paid re-run only for a fault on the fail list**: the wrong person or clothes, garbled words
or a logo, broken hands or bodies, a broken background, a missing beat. "It could be better" is
not a fault; say so before quoting. A shot made again alone gets about twice the time it fills.

**A line is ignored**: find the line that argues with it ("she stands still" and "she walks to
the door": one loses) and make them agree. Move it up, in its own short sentence. Point only at
what the model received. If `get_details` shows a setting that rewrites the words, tell the
person, turn it off and quote again. Use a what-to-avoid field only if one is listed, and only
for the exact fault.

## 6. One change a run, and a log

- **One change a run.** Change two things and you won't know which worked, or which broke
  something. Lines that must agree count as one change. Separate faults with separate triggers
  can be mended together; a new idea for one stubborn fault goes alone. With a repeat number,
  keep the same one while testing a change, so any difference comes from the change.
- **Keep the working text word for word.** Each fix is a narrow edit on the last version that
  worked. Leave every other sentence alone.
- **The log**: one line a version, kept in the chat and shown to the person:
  > v3. Changed: the camera line, now one move with a cause. Kept: all else. Result: the
  > camera lives; her hands are cut off at the foot of the frame. Next: open a step wider.
- **It worked before?** Remove what was added since the last version without the fault, before
  adding a word. If stacked fixes made it worse, go back to that version and apply only what the
  person asked.
- **A prompt that keeps growing**: cut repeats first, then layout said twice, then words for
  what a picture already shows. Never cut a count or anything the person fixed.

## 7. What you see, and the smallest fix

Acting faults (eyes, lips, voices, listeners, a line said twice or a note read aloud) are in
`acting-director`'s table. Free guides at oztend.com/academy go further: Why your character
came out wrong, and Make it not look AI-made (the tells in pictures and clips). For the rest:

| People and things | Likely trigger | Smallest fix |
|---|---|---|
| A face drifts or becomes someone else | The picture not named in that shot; a wide shot; a full turn; many clips chained from last frames | Name the picture (@Image1) wherever they appear; go closer; cut instead of a full turn; after two chained clips, open on their own picture again |
| Clothes change | Clothes words fighting the picture; the outfit picture not sent | Delete every clothes word; send the outfit picture |
| Two people merge or swap | Look-alike pictures; shared describing words; no sides | One fixed name each; who is frame-left, who frame-right; pictures that differ; or two shots |
| Extra people or copies | A "no people" line; an open background; no count | Delete the ban; "Exactly two people on the street: Bisi and Dayo."; a tighter frame |
| Someone vanishes, or fewer people than asked | Not named in that shot, or buried in another's sentence; a camera far off or high, or a frame too tight for the count | Each person present in their own sentence, with place and pose; closer and lower, or wide enough for all of them |
| It is the wrong size, or goes the wrong way | No size or path written | A size against something in the frame; the path step by step: which side it enters, what it passes, where it leaves |
| A tiny or far-off thing comes out large | It has both a picture and a description | Remove both |
| A sheet's standing pose is copied | A full-length sheet with no stated job | Say the picture gives the look only; write the pose |
| Words or scribbles on things | A sign, page or screen in shot; a printable name; an action tied to a quoted word | Describe the surface ("a plain painted board"); turn pages away; real words go on in an editor |
| Floating, sliding feet, things passing through each other | No weight or contact written | Write the contact and what it causes (`motion-director`) |
| Hands wrong, a prop changing hands | No count, owner or hand | "One cup, in her right hand"; or frame above the hands |
| Effects look fake: smoke and hair blow two ways | Effects written large; no cause; two winds | Cause, then contact, then a small effect; one wind (`effects-director`) |
| A solid thing turns to liquid or smoke | Liquid words near it | Say it is solid and dry; move the liquid words away |
| Things change shape, count or state in the clip | No list of what is there | `stop-the-morph` |
| The right take, the wrong person | Not a fault of the take | Keep it; the swap (`oztend`) |
| Lighter skin, narrower features, cartoon eyes, tears | Beauty words; "large eyes"; sad or glassy words | Delete them; a calm, settled face; point at the close-up picture again |
| The wrong age, or a real person came out drawn | Age as a word ("young"); no medium said | Age as a number; say it is a photograph |
| A scarf, a cape or a bag nobody asked for | Nothing counts the pieces | Name each piece the outfit has, and nothing else |
| Satin where silk was meant; steel like a toy | Shine words; new metal | Matte cloth; worn, dulled metal |

| Camera | Likely trigger | Smallest fix |
|---|---|---|
| Nothing moves (`barely_moves`) | Adjectives or rest words; no move | One move with a cause and a moment: "as she stands, the camera rises with her to her eye line" |
| A weightless glide | Glide or creep words; a long fast move with nothing to pass | Delete them; give the move points it passes, by time (`shot-sheet`) |
| It wanders, or makes the wrong move | Two moves; none pinned | One move in its own sentence; or a locked frame, said as what is seen: "the picture's borders never shift; only she moves" |
| Gear appears in the frame | Gear named | Delete it; describe the path |
| Front-on and centred | Centre or symmetry words; no head place | Where the head sits ("her head left of the middle") and which shoulder is nearest us |
| "Almost front-on" came out front-on | The word moved away from gets drawn | Say what shows: "turned a quarter away, her left ear showing" |
| A turn goes the wrong way | Travel, body and eyes in one phrase | Three separate facts |
| It turns on the spot instead of travelling | A turning word where travel was meant | Say the camera travels sideways beside her, keeping pace |
| A cut nobody asked for, or cuts missing | No one-take line; a first frame that describes another shot | Say it is one unbroken take; the first frame describes shot one; cuts with times (`shot-sheet`) |

| Place, light and look | Likely trigger | Smallest fix |
|---|---|---|
| The place picture's framing is copied | The picture has no stated job | "The picture gives the place's look; each shot finds its own view"; open closer |
| The place looks small | A medium-size place picture; sizes in metres | A wide picture; sizes against people ("a door twice her height") |
| Everyone walks to one spot; the room behind is invented | Nothing shows the side behind the camera | A picture or words for that side (`scene-plates`) |
| Two places glued together | Too many place pictures | One place picture, two at most |
| A lamp or a glowing disc appears | Light named as a thing | The source beyond a frame edge, and what it does: "from beyond the top left corner, light falls across the table" |
| Flat light, or fog nobody asked for | No source; air words or light written as a metaphor | One source and what stays dark; delete the air words |
| Day and night mixed | The words and the picture disagree | Make them agree; another time of day is a new picture |
| A banned colour appears | The ban | Name the colour of that thing |
| Plastic or waxy skin | Quality words; a soft picture | Delete the quality words; a sharper picture showing real skin; leave the face, light and framing alone |
| Pasted into the place | Light, size and contact disagree | Light from the place's own source; a shadow where they touch; size against something there (`compositor`) |
| Dark skin looks grey or flat | Under-lit | Give the face its own warm light from a named side; never describe the skin |
| Colours drift between shots | The look line reworded | The same look line, word for word; or match them in a grade (`colourist`) |
| Too clean: all new, glossy, symmetric | Quality words; nothing used | Wear where hands go; one small flaw; the subject off the middle |

| Time, sound and the cut | Likely trigger | Smallest fix |
|---|---|---|
| Rushed, or a moment skipped | More than one or two events a second; an event too near a cut | Fewer events, more time, or split |
| Things meant together happen in turn | Not joined | Join them with "while" |
| The last action is lost | It starts too near the end | The last important event well before the end |
| A pause mid-move | The shot opens before the move | Open already in the move |
| The people are frozen at the start | Nothing moves in the first frame | A first frame caught mid-action |
| Almost nothing happens | A vague action | One action you can see, with an end point |
| It looks slowed down | Slow words; nothing to set the pace | "At real speed", and an action with some pace |
| Someone walks out of the scene | No end to the walk | Say where they stop |
| Music nobody asked for | No music line; stray music words | "Only the rain and the kettle. No music." Remove other music words |
| A sound you didn't want | It was named in a ban | A closed list of the sounds there are |
| A state resets: dry again, whole again | Not carried into later shots | The state in every later shot's words (`stop-the-morph`) |
| An action repeats across a cut | The next shot restarts it | Open on the end state of the last shot |
| The same mistake in every take; rain or a wound in every clip | It is in a picture | Fix the picture, or go back to the clean one and put the state in words, only where it happens |

## 8. Give back the fix

For each fault, five lines, the worst first:

> What you see: Dayo's face changes as he turns to the door.
> Likely cause (a guess): "Dayo turns round to face the door", a full turn in a wide shot.
> Fix: rewrite one line.
> Old: "Dayo turns round to face the door."
> New: "Dayo's eyes go to the door, then his head; his shoulders stay towards her."

Then the whole prompt with the change in it, never a fragment; the lines swept out; the log
line; and what stays the same. Say a fix raises the odds and isn't a promise.

For an edit of the take, five short parts:

> Goal: a clean shop front.
> Where: the painted name above the door, the whole clip.
> Change: a plain blue board, its paint a little worn.
> Keep exactly: Bisi, her clothes, how she moves, the street, the light, the camera, the
> timing, the sound.
> Blend: the board takes the street's light and the shadow of the awning.

Close with the change again: "Only the sign changes; everything else stays as it is." One edit
a pass. Anything removed says what fills its place. A new camera angle is a new picture, not
an edit. Name everything the person liked in the keep part: what isn't named can move.

- **Words on screen:** "Every caption and word on screen stays exactly as it is; words on the
  replaced thing follow the replacement."
- **A swap:** "The old person never appears in any frame; they are replaced in every appearance,
  through cuts, reflections and shadows; only their movement, pose and timing stay." Two swaps
  never cross or merge.
- **Part of the clip:** timed parts covering all of it: "0-3s: everything stays exactly as it
  is. 3-8s: replace only the sign; the camera, light and colour stay."

## 9. Price it, run it, check it

- Say what you'll change and its price in one breath: "I'll change one line, the camera, and
  test it short: [credits from the quote] credits. Shall I start it?" Wait for a yes.
- Test cheaply where you can: a draft, where `get_details` offers one to finish later (under
  `earlier_results`), or a shorter length or a smaller size from its lists. A fault of timing,
  or one late in the clip, is tested at the real length.
- Check the new take against the fault and against the keep list. Did anything right go wrong?
- If it looks right once but the fault came and went before, one take may be luck. Offer a
  second, as its own quote, and let the person choose.
- When a test is right, the full version is its own quote and yes. A finished draft stays
  close to the test; a new full-size run may differ. Check both.

## 10. When to stop

- **The same fault after an unchanged run**: it is in the words or the pictures. Stop there.
- **Two failed fixes, same fault**: add no more words; change the shot instead. Go closer.
  Hide the hand in a pocket or out of frame. Turn the detail that matters towards the viewer:
  models get the near side right more often. Start people already seated rather than sitting
  down. Cut before a contact and after it.
- **A third failure of that kind**: the fault lies in the plan. Try, in order: split it; rename
  the thing (its word may be the trigger); add a second picture showing exactly what you want;
  a size against a body or a share of the frame for a number; one plain statement of what is
  seen for a pile of bans; change the route (a voice fault to the voice sample, a look fault to
  the still, a hard body position to a rough run-through with `previs-to-prompt`).
- **It went wrong part-way**: `cut_frame` at the last good second and open a new take on that
  frame, with a model that takes a first frame. The person trims the old clip there.
- **Then stop and talk.** Ask whether it is the idea before any more is spent.

## 11. Never

- Never start a fix the person hasn't agreed to at its price.
- Never rewrite the whole prompt to fix one thing, or answer a fault with a pile of bans.
- Never describe a reference picture or a face in words. Send the picture.
- Never guess what is in a clip or a frame you haven't seen, or give a guessed cause as fact.
- Never keep paying for takes of an idea that doesn't work. Say so plainly.
- Never reword a refused job to get past the refusal.
