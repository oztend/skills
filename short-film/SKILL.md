---
name: short-film
description: Use when the person wants a short film on their Oztend account, a story told in several clips and joined into one film. Covers the few questions to ask, the plan before anything is priced (the story, the staging, and whether each scene is one generation holding several shots or one clip a shot), the list of pictures every clip points at, carrying people, things and sides from clip to clip, how each clip opens and ends (the last on a hard cut), sound, a score with a cue for each scene, a check of the whole plan, pricing clip by clip, judging each clip by how much it spoils, joining the clips into one film, and handing over. Not for one clip or one picture (use oztend or video-director), an ad with someone talking (use ugc-ad), a narrated explainer with nobody on screen (use faceless-explainer), pictures planned to a song (use music-video), or a show with episodes (use series-and-show).
metadata:
  version: "2.1.0"
  updated: "2026-12-20"
---

# Short film

A short film here is a story told in several clips, joined into one film. You plan it with
the person. Each picture and clip is made on their Oztend account at its own price, with
their yes each time. The last step joins the clips, and that step is free.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`. This
guide adds what is particular to a film: the order of the work, the pictures every clip
shares, what carries from clip to clip, and the join. Other guides own the rest:

| Part of the work | Guide |
|---|---|
| Pin down the story, cast and places | `story-bible` |
| Check the plan works as a story | `story-check` |
| Stage each scene: floor plan, light, sides, the shot list | `scene-staging` |
| Several timed shots inside one generation | `shot-sheet` |
| One shot in one clip | `video-director` |
| Faces, eyes and spoken lines | `acting-director` |
| Keeping people and things the same inside a clip | `stop-the-morph` |
| A character's pictures, a place's pictures | `character-lock`, `scene-plates` |
| Mending a clip that came out wrong | `fix-a-take` |
| Where the credits go furthest | `spend-smart` |
| A drama of people talking, in episodes or as an ad; an anime film | `drama-director`; `anime-episode` |

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so before any planning.
- What Oztend makes here: stills, clips made from stills or from words, speech and sound
  inside a clip where the model makes sound, music, and one film joined from the clips.
- What the join does: it plays the clips one after another in the order you give, each one
  whole and with its own sound, with the person's music under all of it if they want some.
- What the join does not do: trim a clip, fade between clips, change a clip's speed, or put
  titles or words on screen. Say so when you show the plan, not at the end. On the Oztend
  website, Movie Studio's Edit step can move where each clip starts, and the Video Editor
  adds captions.
- A film here is short, a few minutes at most: `join_clips` says when a plan is too long.

## 2. Ask little

Ask one question at a time, and at most three before you show a plan. Never ask again what
the person already told you. No answer yet means wait; it is never a yes.

You must know:

1. **The story.** In a line or two: who wants what, and how it ends. With only a subject or
   a feeling, offer two one-line stories to pick from; to build it with care, `story-bible`.
2. **Who is in it.** Their own photo, a saved character from `get_my_context` (which may
   carry a `file_id`), or someone made for this film.
3. **Where it will be watched.** That sets the shape: wide for a film look, tall for phone
   feeds.

Choose the rest yourself and say what you chose, in one line the person can change: how
many clips, the look, the language of any speech.

## 3. Plan in words first

Planning costs nothing. Nothing is quoted until the person agrees to the plan. Work in this
order, and read each part back before the next:

1. **The story** as three beats: how it starts, what turns, how it ends. One line each. Run
   `story-check` on them: each beat causes the next, something is at risk, and the turn
   changes what the viewer thinks.
2. **The scenes.** Group the beats into scenes, each one place and one stretch of time.
3. **The staging.** Stage each scene with `scene-staging`: where everyone stands, where the
   light comes from, which side of the frame each person keeps, and a shot list with each
   shot's first and last frame.
4. **The route.** For each scene, choose one generation holding all its shots, or one clip a
   shot. `shot-sheet` (its first section) weighs the two and says which models take a timed
   cut list. One generation is written with `shot-sheet`; one clip a shot with
   `video-director`, a clip at a time.
5. **The count.** Say how many clips the plan has, and that each is priced on its own before
   it is made.

A scene made as one generation is one clip on the list. Its shots keep the face, the clothes
and the light the same with no chaining, so for one place and one or two people it is
usually the stronger way. Chain clips from last frames only where a scene can't fit in one.

## 4. The picture list

Every clip points at the same pictures. Make one list of them before any clip is quoted, and
keep it for the whole film.

- One row for each picture: a short id (C for a person, P for a view of a place, O for a
  thing, F for a first frame made for one clip), what to take from it, the clips that use
  it, and where it stands: to make, made, or agreed.
- **People.** One reference picture or sheet each, made as `character-lock` says. Its row
  says what to take from it: the look, not the sheet's standing pose or plain ground.
- **Places.** One view for each side of the place the camera faces in any shot, as the
  staging lists them, all made from one master view as `scene-plates` says. A place left off
  the list changes from clip to clip.
- **Things.** A thing that is held or used gets its own picture, once, when it must look the
  same each time. A thing already in a place's picture gets none: sent twice, it can come out
  twice.
- **Order.** Keep the list's order and send each clip's pictures in it. Where a model's field
  help says how the words name a file, a name counts the files that clip was sent, so a
  picture left out of one clip moves the names after it. Check the names clip by clip, and
  name in the words only the pictures that clip was given.
- **Agreed first.** Each picture is its own quote and its own yes. Show it; the person agrees
  to it before any clip that uses it is quoted.
- **Kept.** A saved character's or place's `file_id` from `get_my_context` goes straight on
  the list. When the person likes a new face or place, offer `ask_to_save`. It doesn't take
  things: keep a thing's `file_id` with the list, for the tools only.

```text
C1  Efua, sheet                  the look, not the pose    clips 1-4   agreed
C2  the conductor                the look                  clips 2, 4  made
P1  the stop, from the road      the place and its light   clips 1, 3  agreed
P2  the stop, from the kiosk     the reverse side          clip 2      to make
O1  her woven school bag         the bag only              clips 1-4   agreed
F3  clip 3's opening picture     the first frame           clip 3      to make
```

## 5. One film, not several clips

- **One shape.** Make every still and every clip in the film's shape. The first clip sets
  the film's size. A clip in another shape is shown whole, with bars beside it.
- **One model for the clips**, where it can be. `find` it with `makes` `video`, then read
  `get_details`: its modes say whether it takes a first frame, a first and a last frame, or
  reference files.
- **One look line.** The colours, the light and the kind of picture, written once and used
  unchanged in every clip. Rewording it is how clips drift apart.
- **The same sides.** Each scene's screen rule from `scene-staging` goes into every clip of
  that scene, in the same words. Who is frame-left, who frame-right, which way they travel.
- **Each clip stands alone.** The model remembers nothing from the clip before. Each clip's
  words say again what matters at its start: where each person is and which way they face,
  what they hold and in which hand, what is wet, torn, open or broken.
- **A carry list between clips.** After each clip, note each person's place and side, what
  they hold and in which hand, what changed on them, the light and the time. The next clip
  opens exactly there. Nobody turns up where the last clip didn't take them. A thing ends
  where it was left. Damage stays until the story mends it. A look carries over too: a tight
  jaw at the end of one clip is still there at the start of the next.
- **No change at a seam.** A thing picked up, dropped or handed over happens well inside a
  clip, never in its first or last moment, where it gets lost.

How a clip opens decides how it joins the one before:

| The clip opens | Use it when |
|---|---|
| On a picture made for it, from the list | A new place, a new time, a new person, a new angle |
| On the last frame of the clip before | The same moment carries on, from the same view |
| On words alone | Nothing in it has to match: sky, hands, a detail |

- **Carry on.** Call `cut_frame` with the earlier clip's `file_id`. It keeps that clip's last
  frame as a picture, for free. Use it as the next clip's first frame.
- **Two carry-ons at most.** Each clip opened on a last frame adds small errors. After two in
  a row, open the next on a fresh picture made from the list.
- **A new angle on the same moment.** A last frame keeps the old view, so a cut to a new angle
  can't open on it. Make a first frame for the new angle from the list's pictures, or, on a
  model that takes references, send the last frame among them for where everyone stands, and
  write the new angle and the sides as they now read.
- **Cut on a change.** Neighbouring clips that look nearly alike read as a jump.
  `scene-staging` plans what changes between them.

**How a clip ends.** The join plays every clip whole and can't trim, so each clip's last
frame is the cut.

- When the next clip opens on this one's last frame, end settled: the action done, the
  person still breathing and looking, nothing in mid-air. Say in its words that it ends
  settled because the next clip carries straight on from it.
- Otherwise keep it alive to the last frame, mid-movement. A cut lands better on movement.
- Never a frozen last moment. It looks like a stopped film.
- **The film's last clip** ends on a face, a second or two after the last line or the last
  change, and the film cuts hard there: no "The end" or "To be continued", black only when
  the story asks for it.

## 6. Sound and music

- `get_details` says whether the model makes sound. If it does, say in each clip what is
  heard, and write any speech word for word, as `video-director` and `acting-director` say.
- The join keeps each clip's own sound. A clip made with no sound stays silent. A character's
  speech belongs inside its clip. A narration over the whole film can go in as the join's
  music file (`faceless-explainer` shows how); even at `music_level` `loud` it plays softer
  than the clips' own sound. The join takes one sound file: a narration or a score.
- **Every clip is made with no music.** The score goes over the joined film as one sound
  file: one cue for each scene, back to back, a silence where a scene asks for one. Make the
  first scene's cue as an instrumental (`find` with the word music), then lengthen it from
  the scene change with the next scene's cue (`find` with the words extend a song), and so
  on; write each cue's stops and lifts into its own timed words. Or use the person's own
  track. Each cue is a job, quoted and agreed like any other. Forty ready cues, and how to
  score a whole episode, are a kit in the Academy at https://oztend.com/academy.
- The join plays it low under the whole film from the start, comes round again if it is
  shorter than the film, and stops with the film. When the clips have little sound of their
  own, `music_level` `loud` plays it beside them instead.
- If the music is someone else's, ask once whether the person has the right to use it, and
  go on only after a clear yes.

## 7. Check the whole plan before the first quote

Once the plan and the picture list are done, go through these. Mark each pass, fix or not
needed, and fix before any clip is quoted. Each clip's own words get their check in
`shot-sheet` or `video-director`.

- **Story.** A start, a turn, an end; `story-check` found no broken link.
- **Pictures.** Every person, every side of a place the camera faces, and every thing that
  must match is on the list and agreed, with one sending order.
- **Sides.** Each scene has one screen rule, and no clip breaks it by accident.
- **Carry.** Every clip opens where the one before ended; every thing has a route; nothing
  changes at a seam.
- **Lengths.** Each clip's length is one its model offers. The whole film stays short.
- **Sound.** Which clips make sound, every spoken line inside its clip, one music file at
  most, and the person's right to use it.
- **Endings.** Each clip marked: settled (the next carries straight on) or alive.
- **Shape and model.** One of each, or a reason for the exception.

## 8. Price, and check as you go

Give the person the plan as numbered steps, in the order they will be made.

- `quote` every step whose files already exist. Never start anything to learn its price.
- A clip that opens on a still or a last frame not made yet can't be quoted yet. Say so in
  the plan, don't guess its price, and quote it as soon as the file is there.
- When a quote carries `adjustments` or `notes`, say them with the price, as the hub says.
- A yes to the plan is not a yes to a price. Put the quotes that are ready in one message,
  each with what it is and its price, and ask once. Start only the ones they agreed to.

The checks, in order. Show each before going on.

1. The pictures on the list.
2. The first clip. Is this the person, the look and the movement? It is the cheapest moment
   to change course.
3. The rest of the clips, in story order, a few at a time. A clip that opens on another's
   last frame can only be made after it.
4. The film, joined.

**Judge each clip by how much it spoils.** Before the next clip, set it against its row in
the plan: first frame, action, last frame, sides, sound. `check_clip` reads it for free:
cuts where none were planned or missing where they were, `barely_moves`, an empty opening, no
sound where a line was asked for. To look at a moment, `cut_frame` at that second, as
`fix-a-take` says. Keep what was seen apart from why you think it happened. Never judge a
whole clip from one frame. If this app can't look, ask the person what they saw.

| Weight | What it means | What to do |
|---|---|---|
| Breaks the story | The wrong person, a turn that doesn't land, a line unsaid, a jump nobody can follow | Mend or remake it before the next clip: what follows depends on it |
| Visible | Anyone would notice: a side flips, a thing changes hands, a face slips for a moment | Mend it if a cheap fix exists (`fix-a-take`), or ask the person whether to keep it |
| Polish | Only the maker would notice | Leave it, and say so once |

## 9. Join the clips

- When the person is happy with every clip, call `join_clips` with `files`: the clips'
  `file_id`s in the order they play. A clip may be listed more than once. Add `music`, the
  sound file's `file_id`, if there is some.
- It is free and needs no quote. Say so plainly: the clips are already paid for.
- It answers with a `join_id` and `check_again_in`. Ask `check_join` with that `join_id`, no
  sooner. `waiting` and `working` mean not yet; tell the person once that it is under way.
  `done` gives the film as a `file`, with its link and its own `file_id`. `failed` gives
  `why`: tell the person, put it right and join again.
- `busy` means a film is already being put together for this person, one at a time across
  their apps. With a `join_id` it is this app's: follow it with `check_join`. With none,
  another app is making it: wait for `retry_after`, then join again.
- An account has a set number of joins in a day. When they are used up the `message` says
  so: tell the person, and don't keep trying.
- Any other refusal comes with a `message` that says what to change: fewer clips, a shorter
  film, a file that isn't the person's or isn't a clip.
- Joining again is free too. To change the order, drop a clip or swap in a better take, join
  again with the new list.

## 10. When a result is off

Remaking a clip is a new job at its own price: quote again and ask again. Only the join is
free. To mend one clip, use `fix-a-take`.

| What the person sees or hears | What to change |
|---|---|
| A face changes between clips | The same picture, in the same order, in every clip. Make a scene as one generation with several shots. After two carry-ons, open on a fresh picture. |
| The place changes between clips | A side the camera faced had no picture: add that view to the list. Send it with every clip set there. |
| A side flips between clips | Write the scene's screen rule into each clip, in the same words. A new angle from across the line flips everyone: plan it again with `scene-staging`. |
| A thing jumps hands or vanishes | Read the carry list. Name it, with its hand, in every clip it is in. Move its change away from the clip's edges. |
| A jump between two clips | If the moment carries on, open the second on the first's last frame. If not, change how close and the angle, as `scene-staging` says. |
| The look drifts | Use the look line unchanged. Keep one model and one shape. |
| Bars beside one clip in the film | That clip is in another shape. Make it again in the film's shape, then join again. |
| A clip drags, or ends frozen | Make it again shorter, alive to its last frame. The join can't trim. |
| The order feels wrong | Join again in another order. |
| The music is too quiet to carry the film | Join again with `music_level` `loud`. For music alone, the person finishes it in their own editor. |
| The story isn't clear | Back to `story-check` before any more clips are made. |

## 11. Handing over

- Give the film as a link. Say that the film and every clip are in their Oztend library.
- Say what was charged for the stills and clips as `check_jobs` reports it:
  `credits_charged`, and `credits_given_back` for anything that failed. Don't add figures up
  unless asked. The join itself cost nothing.
- If more films with these people may follow, give the picture and carry lists as one block.
- Say what is left for the person, if they want it: titles, words on screen, fades, a trim
  (Movie Studio's Edit step, the Video Editor's captions, or their own editor), and a cover
  from the film's own frames (`film-cover`).

## 12. Never

- Never start a still or a clip the person hasn't agreed to at that price.
- Never make the rest of the clips before the first is agreed.
- Never describe a person's or a place's picture in words. Send it, and write only what
  changes.
- Never promise fades, titles, words on screen or a trim from the join.
- Never put a real person in a film without their clear yes.
- Never join files that aren't the person's own clips.
