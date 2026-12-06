---
name: faceless-explainer
description: Use when the person wants a narrated explainer with nobody on screen, a voice reading a script over pictures or short clips, made on their Oztend account. Covers the few questions to ask, writing the script as beats, one look for every picture, pricing the plan step by step, hearing the voice and seeing one picture before the rest, fixing results that are off, and handing over the parts with a beat sheet. Not for an ad with a person talking to the camera (use ugc-ad), a set of product pictures (use product-shoot), a song with pictures (use music-video), a script with nothing made, or one picture or clip with no plan (use oztend).
metadata:
  version: "1.0.1"
  updated: "2026-12-06"
---

# Faceless explainer

A faceless explainer is a short film with no presenter: a voice explains one idea while
pictures or short clips show it. This guide says how to plan one with the person and make
its parts on their Oztend account.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`.
This guide adds only what is particular to an explainer.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so before any planning.
- What Oztend makes here: the narration as a sound file, a picture for each beat, short
  clips made from those pictures, and music or sounds if wanted.
- What it does not do from a chat app: join the parts into one film, or post anything.
  Say so when you show the plan, not at the end. The person gets the parts and a beat
  sheet that says where each one goes.

## 2. Ask little

Ask one question at a time, and at most three before you show the script. Never ask again
what the person already told you. No answer yet means wait; it is never a yes.

You must know:

1. **The idea.** What it explains, and the one thing the viewer should know or do at the
   end.
2. **Who it is for.** So the words fit: a child, a customer, a colleague, anyone.
3. **The look.** Offer three and let them pick or name their own: clean flat drawings,
   paper cut-outs, or real-looking photographs. If they have a picture of the look they
   want, add it as a file and use that.

Choose the rest yourself and say what you chose, in one line the person can change: five
beats, a tall shape for phone feeds (wide if they name a wide-screen site), the language
of this chat, a calm clear voice, still pictures, no music.

## 3. Write the script as beats

The script costs nothing to change. Agree the words before any price.

- One idea for the whole film. If it needs two, it is two films.
- Open with the question the viewer already has. Close with the one thing to remember or
  do.
- A beat is one or two spoken sentences and one picture. Write each beat as a row: what
  is said, what is seen, still or moving.
- Write for the ear: short sentences, everyday words, one fact in each. No brackets, no
  lists, no web addresses. Say a hard word once and explain it at once.
- Facts come from the person, or are plain common knowledge you are sure of. Mark
  anything you are unsure of and ask. No made-up numbers, quotes or sources.
- Each picture shows one thing, large and plain, that can be read at a glance. No words
  in the picture unless the beat needs them.
- Show the beat sheet and wait for a yes to the words.

## 4. Plan, then price

Look at what is on offer before you promise a step. `find` matches whole plain words, so
try more than one form (step, steps). More matching words rank higher, and `most` gives a
longer list. `get_details` says what each thing needs.

- **The narration.** A voice model that reads text aloud: `find` with `makes` `audio`
  and the word voice. Read a short script in one go. Read a long one section by section,
  so one section can be made again without paying for all of it.
- **The pictures.** `find` with the topic and the look first; a recipe may fit a beat
  (words such as explainer, steps, diagram). Where none fits, use a picture model and
  write the prompt yourself.
- **Moving beats**, if wanted: a video model that works from a picture (`find` with
  `makes` `video`, word image), given the beat's picture and one slow move.
- **Music or sounds**, if wanted: `find` with `makes` `audio` and the word music or
  sound. Ask for music with no singing, so it sits under the voice.
- **Clips that carry the voice**, if on offer: some video models take a picture and a
  sound file (`find` with `makes` `video`, word audio), and `get_details` says when the
  clip keeps that sound. Then each beat is read to its own file and made into its own
  clip, and the person only places the clips in order. Offer this only when
  `get_details` says it, and test one beat first.

Then give the person the plan as numbered steps, in the order they will be made.

- `quote` every step whose files already exist. Never start anything to learn its price.
- A step that works from a file not made yet (a clip from a picture) can't be quoted yet.
  Say so in the plan, don't guess its price, and quote it as soon as the file is there.
- Each beat's picture is its own quote: `count` makes several takes of one request, not
  different beats.
- When a quote carries `adjustments`, say them with the price, as the hub says. Here
  that is often a voice or a shape chosen for the person.
- A yes to the plan is not a yes to a price. Each start still needs the person's yes to
  that quote's price. Keep it light: put the quotes that are ready in one message, each
  with what it is and its price, and ask once. Start only the ones they agreed to.

## 5. One cheap check at a time

1. The voice first, one beat only, as a test. `get_details` names each voice in the
   field's `option_names`: offer two or three that fit, by name. The person hears the
   one they pick before the whole script is read. Where a voice has no name, don't
   guess how it sounds: the test is how the person chooses.
2. The whole narration. The read sets the pace, and a wrong word is fixed before any
   picture depends on it.
3. One picture, for the beat that matters most. Show it and ask: is this the look?
4. The rest of the pictures.
5. One moving beat before any others.

## 6. Keep one look and one voice

- Write one look line and use it unchanged in every picture prompt: the style, the
  colours, the background, and what is never shown. Rewording it is how pictures drift
  apart.
- When the first picture is agreed, its result carries a `file_id`. If the model takes a
  picture to follow (`get_details` says), send that same file with every later beat.
- If the person gave a picture of the look, send the file. Never describe it in words
  instead.
- The same recipe engine or model for every picture, and the film's shape for all of
  them.
- The same voice choice and settings for every read.
- No real person's face. Where people are needed, show them small, from behind or as
  simple figures.

## 7. When a result is off

Change one thing, quote again and ask again. Every fix is a new job at its own price.

| what the person sees or hears | what to change |
|---|---|
| The voice says a word wrong | Spell the word the way it sounds, or use another word. Read that section again. |
| The read is rushed or flat | Shorter sentences, and commas where a breath belongs. Try another voice. |
| The pictures don't look like one film | Use the look line unchanged. Send the agreed first picture with each beat. Keep one model and one shape. |
| A picture has misspelt or stray words | Ask for no words in the picture. If a word must be there, use an engine that is good with words, or the editing tool that changes a picture as described. |
| A presenter or a clear face appears | Add to the look line: nobody facing the camera. |
| A picture is too busy to read | One subject, a plain background, nothing else. |
| A clip warps or moves too much | Ask for one slow move and nothing else changing. Or keep that beat as a still. |
| The words run longer than the pictures | Add a beat or split the sentence. Don't stretch a clip. |

## 8. Handing over

- Give the beat sheet again with a link beside each beat: its picture or clip, and the
  narration it goes with. That sheet is the person's guide for the cut.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Say what is left for the person: placing each picture over its line, words on screen,
  the level of any music, and posting. Everything made is in their Oztend library. The
  cut is theirs to finish, in their own editor.
- Offer one next step, not a list. The next film in the same look is the usual one.

## 9. Never

- Never invent a fact, a number, a quote or a source. Say what you are unsure of.
- Never give advice on health, money or law as if it were certain. Keep it general, and
  tell the person the facts are theirs to check.
- Never copy a real person's voice, or ask for a voice "like" a known narrator. Never
  show a real person without their clear yes.
- Never copy another film's script or a channel's look.
- Never make the rest of the pictures before the first is agreed.
- Never say Oztend made one finished film when it made the parts. Say what was made.
