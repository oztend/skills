---
name: series-and-show
description: Use when the person wants a recurring show or series on their Oztend account, with the same faces, places and voices in every episode. Covers the show bible and what keeps making episodes, saving the cast and the sets once, one voice for each character, the shape every episode keeps, picking up exactly where the last episode stopped, a pilot before the season, pricing each episode, and joining each episode into one film. Not for one short film (use short-film), the story interview alone (use story-bible), making one character's reference picture (use character-lock), or one clip or picture (use oztend).
metadata:
  version: "1.0.0"
  updated: "2026-12-18"
---

# Series and show

A show is a machine for episodes. Its fixed parts are decided once: the faces, the
voices, the sets, the look and the shape of an episode. Each new episode is then a short
pitch made from those parts. Viewers watch episode five with episode one in mind, so
what stays the same matters more here than in any single film.

The `oztend` guide's rules hold here: the money rule, refusals, files, jobs and results.
If it isn't loaded, read it with `get_guide`, topic `oztend`. Each episode is made the
way the `short-film` guide makes a film, so read that one too. Others do one part each:
`story-bible` the story interview, `character-lock` a face's reference picture,
`scene-plates` a set, `video-director` each shot. This guide adds what makes it a show.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so before any planning.
- Call `get_my_context`. Saved characters, places and voices may already be this show's
  cast, sets and voices. Ask before you use one.
- What Oztend makes here: the stills, clips and voices of each episode, each at its own
  price, and each episode joined into one film, for free.
- What it does not do from a chat app: keep the show's words, put titles or words on
  screen, trim or fade, or post an episode. Say so when you show the plan.

## 2. Ask little

Ask one question at a time, and at most three before you show a plan. Never ask again
what the person already told you. No answer yet means wait; it is never a yes.

You must know:

1. **The engine.** The situation that keeps making trouble on its own: who is stuck
   where, with whom, and what keeps going wrong. If the person has only a feeling or a
   kind of story, offer two one-line engines and let them pick.
2. **Who comes back.** The characters in every episode: the person's own photos, saved
   characters, or people made for the show.
3. **Where it plays.** Tall for phone feeds, wide for a screen. It holds all season.

Choose the rest yourself and say what you chose, in one line the person can change: the
episode shape (section 5), how many episodes to plan, the language of all speech.

## 3. The show bible

Talking costs nothing, so the bible comes before any price. For the full interview, use
`story-bible`, sized for a series. Then add what a show needs and a film doesn't:

- **The engine**, in two sentences. Test it: do ten episodes come to mind quickly? If
  only one does, it is a film. Say so, and offer `short-film`.
- **The lead's rule.** One rule the lead lives by. Every episode tests it. It breaks once,
  late in the season, for the biggest moment.
- **The fixed parts**, written once:
  - The look line: the colours, the light and the feel, in one sentence. It opens every
    prompt of every episode, word for word.
  - The cast: each one's name, what they want, how they talk, one line only they would
    say, and what they would never do.
  - The sets: the two or three places where most episodes happen.
  - The language of all speech, and the episode shape (section 5).
  - The closing line: one short sentence that ends every prompt, word for word, such as
    "Keep the exact likeness of everyone in the pictures. No words on screen."
- **What may change.** A short list: a guest for one episode, a trip, a wedding outfit.
  Anything not on the list stays fixed.

Read it back. The person agrees to it before anything is made. Give it to them as one
block to keep, and offer to save it as a file if this app can. No tool saves a story to
Oztend: in a new chat they paste it back in. Never rebuild it from memory.

## 4. Cast, sets and voices, made once

A face, a set and a voice are made once for the show, not once an episode. Each paid
step is its own quote and its own yes.

**Faces.**

- One reference picture for each recurring character, made as `character-lock` says.
  Choose it with care: it is that face for the whole season.
- That picture rules the face. It goes first in every shot the character is in. The
  prompt points at it and never describes the face: words about a face compete with the
  picture, and the picture loses.
- Small things don't always carry from shot to shot: a scar, a ring, a pen behind one
  ear. Write them as two or three short anchors, each with its side ("a silver ring on
  the right hand"), and repeat them word for word in every prompt. Anchors are for marks
  and props only, never the face.
- Give each lead one strong colour and outline for the season. If two could be mixed
  up when seen small, side by side, change the costume, not the face.
- One or two speaking characters an episode. A silent friend (a pet, a neighbour who
  only glares) adds life without another voice to keep.

**Sets.**

- One empty master picture for each set, and every other view made from the master, as
  `scene-plates` says. Check each view against it before any clip: the door, the window
  and the big furniture stay on the same walls.
- When the story changes a set (a party, a broken window, the morning after), edit the
  master with one change and keep both, each with a clear name. Use the one that matches
  where the story is now. Damage stays until the story mends it.
- Write each set's light once, and reuse those words in every episode.

**Voices.**

- A saved voice from `get_my_context` that is `ready` can speak: steps that read words
  aloud take it in their `saved_voice` blank. Its `file_id` is a sample, a sound file for
  any blank or field that takes one, such as a video model's input for a voice.
- No voice yet: offer ready-made voices by name (`option_names` or `choice_names`), or new
  ones designed from a description (`find` with `kind` `tool` and the words design voice).
  Hearing designed voices is a paid job. Keeping one is the person's step on Oztend:
  `ask_to_save` with `kind` `voice` and the character's name gives them the link.
- One voice for each speaking character, all season. Write in the cast list whose it
  is, and send the same voice, the same way, in every shot they speak in. One speaker a
  shot; the listener's mouth stays closed.

**Keep them.** When the person likes a face, call `ask_to_save` with `kind` `character`,
the name and the reference first. For a set, `kind` `place`, the master first and
`about` in a line from the bible. A character is saved as a draft and finished on Oztend
at its own price: say so before they open the link. Say it is saved only once
`get_my_context` lists it. Then the cast and the sets are there in every new chat.

## 5. The episode engine

Every episode has the same shape inside, even when the story is new. Pick one shape and
keep it all season.

| shape | inside each episode |
|---|---|
| Series | Settle or twist the last cliffhanger early. Then a small story of its own: setup, trouble, pressure, a face-off. End on the highest point. |
| Micro-drama | Tall and fast. A hook at once: a clash or a shock. Who wants what is clear soon after. A turn every little while, a second hook past the middle, and a cliffhanger stronger than all of it. It works with the sound off. |
| Sitcom | A normal day, something goes wrong, it gets worse, a twist, and a warm last moment with everyone back where they started. Only the trouble changes. |

- End a cliffhanger on a face, not on the thing. The reaction is the hook.
- Each episode starts as three sentences: the trouble this time; how it gets worse, and
  who is to blame; how it ends, on a face. The bible and the shape do the rest.
- Turn the pitch into a shot list as `short-film` says (section 3): one action a shot.
  Mark the hook, the turns and the cliffhanger.
- Plan the season in words first: one line an episode (its question, its peak, its
  ending). Decide the final twist now, and hide a clue to it in episode one.

## 6. Each episode picks up the last

Most shows come apart in episode two. Start each episode from exactly where the last one
stopped.

- When an episode is done, write its continuity sheet: where each character is, what they
  wear, what they hold and in which hand, any damage, who stands on the left and who on
  the right, the time of day and the weather. The next episode opens there, unless it
  shows that time has passed. Keep the `file_id`s of the set pictures and the last clip
  with the sheet, for the tools only.
- Use the same everything: the look line, the model, the shape, the reference pictures in
  the same order, the anchors in the same words, the closing line.
- Faces drift in known places. A face small in a wide shot is guessed: use medium shots
  and close-ups for the moments that matter. A head that turns away can come back as
  someone else: cut instead. A shot that carries on from the one before opens on its
  last frame, which `cut_frame` keeps for free; after two in a row, open on a fresh
  still made from the references, since each carry-on adds small errors.
- Open each new episode on a fresh still: the set's master, with everyone placed as the
  sheet says. Check it next to the last frame of the episode before.
- Before handing an episode over, look at it next to the one before, at phone size. Is
  this her? Is this the same kitchen? Not sure counts as no.

## 7. Price and make, one episode at a time

- The pilot first. Make episode one, and let the person watch it whole before the next
  is quoted. A face, the pace or a voice that is off is fixed in the bible now, while it
  is cheap.
- Price each episode as `short-film` says (section 6): quote every step whose files
  exist, say what each is and its price, ask once, and start only what they agreed to.
- A yes to the season plan is not a yes to any price, and a yes to one episode is not a
  yes to the next. Each is quoted and agreed on its own.

## 8. Join each episode

- Join each episode on its own: `join_clips` with that episode's clips in the order they
  play, and its `music` if there is some. Follow it with `check_join`, as `short-film`
  says (section 7). It is free and needs no quote.
- A short "previously" opener costs nothing more: put a few clips already made at the
  start of the next episode's list. A clip may be listed more than once.
- The same music each episode, if there is some, tells viewers it is this show.
- One shot wrong: make only that shot again (a new quote and a new yes), then join the
  episode again with the new take in its place. Joining again is free.

## 9. When something is off

| what the person sees or hears | what to change |
|---|---|
| A face differs from the last episode | Send the same reference first, in the input meant for it. Take every face word out of the prompt. Use a closer shot. |
| A mark or prop moves or vanishes | Write its anchor with its side, in the same words, in every prompt. |
| The set changed between episodes | Make the view from the master, not from another view. Use the named changed set until the story mends it. |
| A voice sounds different | Send the same saved voice or the same voice choice. One speaker a shot. |
| An episode doesn't pick up where the last ended | Read the continuity sheet. Open on a fresh still with everyone placed as they ended. |
| The look drifts across the season | Put the look line back word for word. Keep one model and one shape. |
| The ideas run dry | Back to the bible. Test the lead's rule harder, or bring a guest from the may-change list. |
| It was refused for what it shows | Say so plainly. Don't reword it to get past the refusal. |

## 10. Handing over

- Give each episode as a link. Say that every episode, clip and picture is in their
  Oztend library.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked. The
  joins cost nothing.
- Give the person the bible and the latest continuity sheet as one block to keep. A new
  chat starts from those and `get_my_context`.
- Say what is left for them: titles, words on screen and posting. Where they post may ask
  for a label on AI-made films. That is theirs to check.
- Offer one next step: the next episode's three sentences.

## 11. Never

- Never describe a face in words when its picture can be sent.
- Never start a still, a clip or an episode the person hasn't agreed to at that price.
- Never make the season before the pilot is watched and agreed.
- Never say a character or a set is saved until `get_my_context` lists it, and never say
  the bible is saved on Oztend. It lives with the person.
- Never put a real person in a show without their clear yes.
- Never use another show's title, characters or songs. Write the show's own.
