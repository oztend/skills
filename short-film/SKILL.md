---
name: short-film
description: Use when the person wants a short film on their Oztend account, a story told in several clips and joined into one film. Covers the few questions to ask, planning the story and the shot list before anything is priced, keeping the people, the place and the look the same from shot to shot, opening a shot on the last frame of the one before, sound and music, pricing clip by clip, seeing one still and one clip before the rest, joining the clips into one film, fixing what is off, and handing over. Not for one clip or one picture (use oztend), an ad with someone talking (use ugc-ad), a narrated explainer with nobody on screen (use faceless-explainer), or pictures planned to a song (use music-video).
metadata:
  version: "1.0.3"
  updated: "2026-12-08"
---

# Short film

A short film here is a story told in several clips, joined into one film. You plan it
with the person. Each picture and clip is made on their Oztend account at its own price,
with their yes each time. The last step joins the clips, and that step is free.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`.
This guide adds only what is particular to a film of several clips.

Four other guides each do one part of this work. Read one when its part comes:
`story-bible` pins the story down, `character-lock` keeps a character the same,
`scene-plates` keeps a place the same, and `video-director` writes each shot.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so before any planning.
- What Oztend makes here: stills, clips made from stills or from words, speech and sound
  inside a clip where the model makes sound, music, and one film joined from the clips.
- What the join does: it plays the clips one after another in the order you give, each
  one whole and with its own sound, with the person's music low under all of it if they
  want some.
- What the join does not do: trim a clip, fade between clips, change a clip's speed, or
  put titles or words on screen. Say so when you show the plan, not at the end.
- A film here is short: a handful of clips, a few minutes at most. `join_clips` says so
  when a plan is more than it takes.

## 2. Ask little

Ask one question at a time, and at most three before you show a plan. Never ask again
what the person already told you. No answer yet means wait; it is never a yes.

You must know:

1. **The story.** In a line or two: who wants what, and how it ends. If the person has
   only a subject or a feeling, offer two one-line stories and let them pick. If they
   want to build it with care, use `story-bible`.
2. **Who is in it.** Their own photo, a saved character from `get_my_context` (which may
   carry a `file_id`), or someone made for this film.
3. **Where it will be watched.** That sets the shape: wide for a film look, tall for
   phone feeds.

Choose the rest yourself and say what you chose, in one line the person can change: how
many shots, the look, the language of any speech.

## 3. Plan in words first

Planning costs nothing. Nothing is quoted until the person agrees to the plan.

- Write the story as three beats: how it starts, what turns, how it ends. One line each.
- Turn the beats into a shot list, one row for each clip: its number, what is seen and
  done, how it opens, and what is heard.
- One action a shot, with a start and an end. If an action doesn't fit the lengths
  `get_details` lists for the model, split it into two shots. Don't squeeze it.
- Keep it small. Every clip is a job at its own price, so say how many clips the plan
  has and that each is priced on its own before it is made.
- Read the plan back. The person agrees to it before anything is quoted.

How a shot opens decides how it joins to the one before:

| the shot opens | use it when |
|---|---|
| On a still made for it | A new place, a new angle or a new person |
| On the last frame of the shot before | The same moment carries on |
| From words alone | Nothing in it has to match: sky, hands, a detail |

## 4. One film, not several clips

- **One shape.** Make every still and every clip in the film's shape. The first clip
  sets the film's size. A clip in another shape is shown whole, with bars beside it.
- **One model for the clips**, where it can be. `find` it with `makes` `video`, then read
  `get_details`: its modes say whether it takes a first frame, a first and a last frame,
  or reference files.
- **The same people.** A character's picture goes in as a file, the same `file_id` in
  every shot they are in. Never describe the picture in words instead. `character-lock`
  says how to make that picture.
- **The same place.** One plate for each place, sent as a file with every shot set
  there. `scene-plates` says how to make it.
- **One look line.** Write the colours, the light and the kind of camera once, and use
  that line unchanged in every prompt. Rewording it is how shots drift apart.
- **Carry on from the last frame.** When a shot continues the one before, call
  `cut_frame` with the earlier clip's `file_id`. It keeps that clip's last frame as a
  picture, for free. Use that picture as the next clip's first frame.
- **Cut on a change.** When the place, the time or the angle changes, open on a new
  still. Two different pictures read as a cut. Two nearly alike read as a jump.

## 5. Sound and music

- `get_details` says whether the model makes sound. If it does, say in each shot what is
  heard, and write any speech word for word, as `video-director` says.
- The join keeps each clip's own sound. A clip made with no sound stays silent.
- The join lays no voice over the film. Speech belongs inside a clip.
- Music is one sound file: the person's own, or a track made on Oztend (`find` with the
  word music, made and agreed like any other job). It plays low under the whole film
  from the start, comes round again if it is shorter than the film, and stops with the
  film. It is a bed under the clips, not the main sound. When the clips have little
  sound of their own, `music_level` `loud` plays it beside them instead.
- If the music is someone else's, ask once whether the person has the right to use it,
  and go on only after a clear yes.

## 6. Price, and check as you go

Give the person the plan as numbered steps, in the order they will be made.

- `quote` every step whose files already exist. Never start anything to learn its price.
- A clip that opens on a still or a last frame not made yet can't be quoted yet. Say so
  in the plan, don't guess its price, and quote it as soon as the file is there.
- When a quote carries `adjustments`, say them with the price, as the hub says.
- A yes to the plan is not a yes to a price. Each start still needs the person's yes to
  that quote's price. Keep it light: put the quotes that are ready in one message, each
  with what it is and its price, and ask once. Start only the ones they agreed to.

The checks, in order. Show each before going on.

1. The character's picture and each place's plate.
2. The first shot's still.
3. The first clip. Is this the person, the look and the movement? It is the cheapest
   moment to change course.
4. The rest of the clips, in story order, a few at a time. A shot that opens on another's
   last frame can only be made after it.
5. The film, joined.

## 7. Join the clips

- When the person is happy with every clip, call `join_clips` with `files`: the clips'
  `file_id`s in the order they play. A clip may be listed more than once. Add `music`,
  the sound file's `file_id`, if there is some.
- It is free and needs no quote. Say so plainly: the clips are already paid for.
- It answers with a `join_id` and `check_again_in`. Ask `check_join` with that
  `join_id`, no sooner than that. `waiting` and `working` mean not yet. Tell the
  person once that the film is being put together.
- `done` gives the film as a `file`, with its link and its own `file_id`.
- `failed` gives `why`. Tell the person, put it right and join again.
- `busy` means the account is already having a film put together. It is one at a
  time for a person, across all their apps. With a `join_id`, the film is this app's
  own: follow that one with `check_join`. With none, another app is making it: wait for
  `retry_after`, then join again.
- An account has a set number of joins in a day. When they are used up the
  `message` says so: tell the person, and don't keep trying.
- Any other refusal comes with a `message` that says what to change: fewer clips, a
  shorter film, a file that isn't the person's or isn't a clip.
- Joining again is free too. To change the order, drop a clip or swap in a better take,
  join again with the new list.

## 8. When a result is off

Remaking a clip is a new job at its own price: quote again and ask again. Only the join
is free.

| what the person sees or hears | what to change |
|---|---|
| A face changes between shots | Send the same character file in every shot. Make clips from stills, not from words alone. |
| The place changes between shots | Send the plate as a file with every shot set there. |
| A jump between two shots | If the moment carries on, open the second on the first's last frame. If it doesn't, change the angle or how close the camera is, so it reads as a cut. |
| The look drifts | Use the look line unchanged. Keep one model and one shape. |
| Bars beside one clip in the film | That clip is in another shape. Make it again in the film's shape, then join again. |
| A shot drags | Make it again at a shorter length, if the model offers one. The join can't trim. |
| The order feels wrong | Join again in another order. |
| The music is too quiet to carry the film | Join again with `music_level` `loud`. For music alone, with no clip sound, the person finishes the film in their own editor. |
| The story isn't clear | Fewer shots, one action in each. Change the plan before making more clips. |

## 9. Handing over

- Give the film as a link. Say that the film and every clip are in their Oztend library.
- Say what was charged for the stills and clips as `check_jobs` reports it:
  `credits_charged`, and `credits_given_back` for anything that failed. Don't add
  figures up unless asked. The join itself cost nothing.
- Say what is left for the person, if they want it: titles, words on screen, fades, a
  trim. Those are for their own editor.

## 10. Never

- Never start a still or a clip the person hasn't agreed to at that price.
- Never make the rest of the clips before the first is agreed.
- Never promise fades, titles, words on screen or a trim from the join.
- Never put a real person in a film without their clear yes.
- Never join files that aren't the person's own clips.
