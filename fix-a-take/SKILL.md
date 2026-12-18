---
name: fix-a-take
description: Use when the person has a clip that came out wrong and wants it put right, such as a face that drifts, fake-looking physics, the wrong camera move, extra people, words on screen, lips out of sync, bad timing or a line the model ignored. Covers looking at the clip, naming why it failed in one line, the cheapest fix first (one changed line tested small, then an edit of the good take, a new take last) and giving back the fixed prompt. Not for planning new shots (use video-director), directing a performance from the start (use acting-director), a film of several clips (use short-film), or a clip that only needs to be sharper or reshaped (use oztend).
metadata:
  version: "1.0.0"
  updated: "2026-12-18"
---

# Fix a take

Most takes are nearly right. The face holds, the light is lovely, and one thing spoils it.
Pressing go again throws away what worked and rolls the dice on all of it. This guide
finds the one thing, says why it happened, and fixes it the cheapest way that works: a
changed line before a remake, an edit of the good take before a new one, and a new take
of that one shot only at the end.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Every fix that
costs anything is its own quote and its own yes. The `video-director` guide says how a
shot is written; this guide mends one.

## 1. Gather three things

Ask one question at a time, and only for what is missing.

1. **The clip.** You need its `file_id`.
   - Made in this chat: it is in the results `check_jobs` gave.
   - Made on Oztend before: `list_library` with `kind` `video`, and ask which one.
   - Made somewhere else: bring it in the ways the `oztend` guide gives (`upload_file`,
     `import_from_link`, `add_chat_file`).
2. **What made it.** The words, the model and the files sent with it. If it was made in
   this chat, you have them. If not, ask the person to paste the words and say which
   model. Without the words you can still fix it, but you are writing a new shot.
3. **What is wrong**, in their words, and about when in the clip. Ask: "What's the one
   thing that spoils it, and roughly when does it happen?" If there are several, ask
   which matters most. Fix one thing at a time.

Then ask, or offer, the keep list: "What do you like and want kept exactly?" The keep
list matters as much as the fault. It is what the fix must not break.

## 2. Look before you judge

- Call `check_clip` with the clip's `file_id`. It is free. Read its answer against what
  was asked:
  - `cuts_at_seconds` where one shot was wanted: the model cut on its own.
  - `barely_moves` true: almost nothing happened.
  - `has_sound` false where speech or sound was asked for.
  - `seconds`, `width` or `height` not what was asked: plan the fix on the real clip.
  - `starts_on_a_blank_frame` true: the opening is empty.
- To see the moment itself, call `cut_frame` with the clip's `file_id` and `at` the
  second the person named. It keeps that frame as a picture, free. If this app can open
  pictures, look at it (`get_file` gives its preview). If it can't, take the person's
  word for what is there. Never guess what is in a frame you have not seen.
- Look at what the model was given too: the first frame, the reference pictures, the
  plate. A mistake that is already in a picture comes back in every take.
- If `can` doesn't include making things, `check_clip` and `cut_frame` are closed to this
  app. Ask the person to describe the moment instead.

## 3. Name why it failed

Before any fix, say the cause in one plain line: "Her face drifts because the shot is
wide and it opened on words alone, not on her picture." Then say the fix you propose.

Sort the fault first. Most are one of five:

- **The picture**: the mistake is in a file the model was given.
- **The words**: two lines fight, a line is vague, or a line names what it doesn't want.
- **The shot**: what was asked is hard for any model (a full turn, hands at work,
  contact, three faces in focus, readable text).
- **One defect in a good take**: everything is right but one detail.
- **The idea**: the take does what was asked, and it still doesn't say what the person
  wanted. No fix saves it. That is a new plan, and you say so before anything is spent.

| What the person sees | Why, usually | The cheapest fix |
|---|---|---|
| The face drifts or turns into someone else | No first frame or reference picture; a wide shot; a full head turn; many shots chained from last frames | Open on the character's still; go closer; cut instead of turning; after two chained shots, go back to the character's own picture |
| Clothes change | A busy pattern; the outfit picture wasn't sent; words that disagree with the picture | Send the outfit picture; take out the outfit words; a plainer outfit is a new picture |
| Two people merge or swap | Two faces in focus that look alike; no sides named | Name who is on the left and who is on the right; make them differ in colour or build; split into two shots |
| Extra people, limbs or copies | An open background; people already in the plate; no count | "Exactly two people: the woman and the boy." An empty plate. A tighter frame |
| Words or scribbles on screen | A sign, page or screen in shot; a line that says what must not be written there | Describe the surface plainly: "a plain wooden board". Turn papers away or out of focus. Real words go on in the person's own editor |
| The camera does the wrong thing, or wanders | Two moves asked for; none pinned; a move models follow poorly (an arc round someone, a fast zoom, focus passing between people) | One move, in its own sentence, in a plain word. Or "the camera stays completely still, as if on a tripod" |
| It looks fake: floating, sliding, smoke and hair blowing two ways, things passing through each other | Effects written large; no cause written; two lights or two winds | Write effects small; cause, then contact, then what happens; one light, one wind (section 6) |
| Lips out of sync, or the wrong person talks | A line too long for the clip; the face turned away or too far; two mouths in frame | Cut words; the face towards the camera and closer; "Only she speaks. He keeps his mouth closed." |
| The voice sounds rushed or robotic | Too many words, no pause, no breath | Cut words and add a pause. Never ask for faster speech |
| Too much happens, or it rushes and skips | Too many actions for the length | Two actions at most; move the rest to a new shot |
| Almost nothing happens | A vague action with no end | One action you can see, with an end point |
| The key moment lands too early or too late | Beats in no order | Order words: first, then, at the end. End on a hold |
| A line was ignored | Another line argues with it; it is buried late; it names something the model never got; a setting rewrote the words | See "When a line is ignored" below |
| Music nobody asked for | The sound wasn't said | "Only the room and her footsteps. No music." |
| Skin looks plastic or waxy | The look is too clean | Add "natural skin texture, visible pores" to the look line |
| Dark skin looks grey | Under-lit | Name the skin tone and give the face a warm light |
| The same mistake in every take | It is in a picture the model was given | Fix the picture, then run again |
| The take is right but it's the wrong person | Not a fault of the take | Keep the clip and swap the person (the `oztend` guide's swap) |
| It does what was asked and still falls flat | The idea | Talk it through. Plan anew with `video-director` |

For a performance that rings false (staring into the lens, over-acting, a blank face),
the `acting-director` guide has the fixes.

### When a line is ignored

- Read the whole prompt for a line that argues with it. "She stands still" and "she walks
  to the door" in one shot: one of them loses. Make every related line agree.
- Move it up and give it its own short sentence.
- Refer only to what the model received. A name it can't see, or a picture that wasn't
  sent, means nothing to it.
- If `get_details` shows a setting that rewrites the words, tell the person, turn it
  off, and quote again.
- Say it as what you want, not what you don't. Naming the thing to avoid makes it more
  likely. Use a what-to-avoid field only if `get_details` lists one, and only for the
  exact fault.

## 4. The fix ladder

Pick the first rung that fits the fault. A good take with one wrong detail goes
straight to rung 3. Say which rung you chose and why.

1. **Cut around it, free.** A fault in the first or last moment (people settling, a hand
   still moving after the action) is cut off in the person's own editor at no cost.
   Joining clips here plays each one whole, so the trim is theirs to do.
2. **Fix what the model was given, then test small.**
   - A fault in a picture: fix the picture first, with an editing tool that changes a
     picture the way the person describes (`find` with `kind` `tool`), or a new still.
     Then run the clip again on the fixed picture.
   - A fault in the words: change only the guilty sentence. Keep every other word, the
     model, the files and the settings. If the first take had a seed you set, keep it.
   - Test it the cheapest way `get_details` offers: a shorter length or a smaller size
     from its lists, or a draft a model can finish later (`earlier_results`). A fault
     that comes late in the clip, or one of timing, is tested at the real length.
3. **Edit the good take.** Keep the clip and change only what is wrong.
   - `find` with `kind` `tool` and `makes` `video`. An editing tool that changes a clip
     the way the person describes takes the change in words and what to keep exactly.
     Choose a gentle strength and keep the face or the product if it offers that.
   - The wrong person in a good take: the swap, in the order the `oztend` guide gives.
   - Some edits are only on the Oztend website, in its Video Editor: one thing changed
     over one stretch of a clip, new light on a stretch, a new look, a new framing of a
     still shot. Tell the person they can do those there. You can't start them from here.
4. **Twice the same fault? Change the shot, not the words.** Go closer. Hide the hand in
   a pocket or out of frame. Turn the detail that matters towards the camera: models get
   the near side of a person right more often. Start people already seated rather than
   sitting down. Cut before contact and after it. Split it into two shots.
5. **Only then, a new take, of that shot only.** Keep everything that worked. If the take
   went wrong part-way, `cut_frame` at the last good second and open the new take on that
   frame, with a model that takes a first frame. The person trims the old clip there.

When two rungs could both work, quote both and let the person choose by the price.

## 5. Give back the fixed prompt

Show the person, in this order:

1. The cause, in one line.
2. The fix and its rung, in one line.
3. The whole prompt with the fix in it, never a fragment. Say which sentence changed.
4. What stays exactly the same.

For an edit of the take, write it in three short parts:

> Change: the shop sign becomes a plain wooden board.
> Where: the sign above the door, the whole clip.
> Keep: the woman, her coat, how she moves, the street, the light, the camera, the
> timing, the sound.

Name everything the person liked in the keep part. What isn't named can move.

## 6. Lines that fix common faults

Short, plain, said as what you want. Put one in, not all of them.

- **Camera:** "The camera stays completely still, as if on a tripod." "The camera pushes
  in slowly." For an arc, a fast zoom or a focus pull that won't land, use a slow push in
  or a still camera; a fast zoom is added in the edit.
- **Counts:** "Exactly two people and one dog. No one else in the street."
- **Speed:** "At real speed." Heavy, slow movement smears less than fast movement.
- **One light:** "One light, the window on her left. Every shadow falls to the right."
- **One wind:** "A light breeze from the left moves her hair, the smoke and the grass the
  same way."
- **Small effects:** "a faint steam", "a few drops of rain". Ask for more next time.
- **Cause first:** "Her foot lands, and only then the dust lifts."
- **State stays:** what broke stays broken, what got wet stays wet, in every later shot.
- **Real sizes:** "a mug about the size of her hand", "a door twice her height".
- **Hands:** frame above the hands, or keep them still, clasped or in pockets.
- **Turning:** cut to the new angle rather than turning someone all the way round.
- **Sound:** "Only the rain and the kettle. No music."

## 7. Price it, run it, check it

- Say what you'll change and its price in one breath: "I'll change one line, the camera,
  and test it short: [credits from the quote] credits. Shall I start it?" Wait for a yes.
- One change a run. Change two things and you won't know which one worked, or which one
  broke something. Lines that must agree with each other count as one change.
- When it is done, check the new take against the fault and against the keep list. Did
  anything that was right go wrong?
- When a test looks right, make the full version: its own quote and its own yes. A
  finished draft stays close to the test; a new run at full size may differ. Check both.
- Two tries at the same fault: go to rung 4. A third failure: stop and talk. Ask whether
  it is the idea, before any more is spent.
- A fix raises the odds; it doesn't promise. Say so when you offer it.

## 8. Never

- Never start a fix the person hasn't agreed to at its price.
- Never rewrite the whole prompt to fix one thing.
- Never describe a reference picture or a face in words. Send the picture.
- Never guess what is in a clip or a frame you haven't seen.
- Never keep paying for takes of an idea that doesn't work. Say so plainly.
- Never reword a refused job to get past the refusal.
