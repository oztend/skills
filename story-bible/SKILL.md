---
name: story-bible
description: Use when the person has a story idea, a series, a world or a cast and wants it pinned down before anything is made. An interview, one question at a time, that turns the idea into one short canon text with the premise, tone, world rules, places, cast, plot beats and production rules, which later pictures and clips in the chat then follow. Not for writing a full script or a novel, for making the pictures themselves (use character-lock and scene-plates), or for directing shots (use video-director).
metadata:
  version: "1.0.0"
  updated: "2026-12-06"
---

# Story bible

A story drifts when its facts live only in a long chat. This guide is an interview that
turns a loose idea into one short text, the story bible: what is true in this story,
who is in it, what they look and sound like, and what never happens. Everything made
afterwards follows it.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. The interview
itself is only talk: nothing is quoted or started until the bible is done and the
person asks for something to be made.

## Before you start

- Ask for the idea in the person's own words, however loose, and what it is for: a
  short film, a series, a music video, an advert, a picture story.
- Call `get_my_context`. Saved characters and places may be part of the cast already.
  Ask before you use one.
- Size the bible to the piece, and say which you will do:
  - **A short piece**: the premise, the tone, the main cast, one or two places, the
    beats.
  - **A series or a world**: every section below.
- The person can start anywhere. If they arrive with a cast and no plot, begin with
  the cast.

## How to interview

- One question at a time. Short. Never a form.
- Keep their words. Their names, their phrases and their odd details are the story.
- When an answer is vague, ask once for what can be seen or heard. "She's mysterious"
  becomes "What do we see that makes her so?"
- When the person is stuck, offer two or three choices and let them pick or change one.
- Never invent canon. A gap is written as open, not filled. If you suggest something,
  say it is a suggestion and wait.
- For each character and each place, ask what would be wrong: "What would she never
  do?" That answer becomes its never line.
- A few deep characters beat many thin ones. Do the main cast first.
- After each section, read it back in a few lines. Move on when the person says it is
  right. Silence is not a yes.
- Don't ask again what was answered. Stop asking when the answer could be drawn.

## The method

Eight sections, in this order. Each ends with a read-back the person agrees to.

1. **Premise.** Who wants what, what stands in the way, where and when. Two sentences.
2. **Tone.** What it should feel like, and what it must never feel like. The look: a
   photograph or drawn, like a film or like a phone, the colours and what they are on.
   The sound: the kind of music, loud or quiet. If the person names a film or a book,
   ask what it is about it they want, and write that down instead of the title.
3. **World rules.** What is true here that isn't true in ours: the era, what machines
   or magic can do and where they stop. Write each rule as something seen or heard.
4. **Places.** For each: its name, what it is, the layout in a line, the light (where
   from, how hard, how warm), the colours, the sound, and its never line.
5. **Cast.** For each character:
   - **Role**: what they are to the story, and what they want.
   - **Look lock**: one line of what is visible. Age range, build, skin, hair, face,
     usual clothes, the one thing that marks them out. Keep the name out of the line.
   - **Voice and manner lock**: how they speak (pace, pitch, choice of words), one line
     they would say, how they move, and how they are when still.
   - **Never**: what would be wrong for them.
   - Who they are to each other character, in a line.
6. **Plot beats.** A numbered list, one line each: who, where, what changes. The start,
   the turn, the climb, the peak, the end.
7. **Production rules.** What it is for and the screen it plays on. One style sentence
   to open every prompt, word for word. The language of any speech. Things always
   shown, and things never shown.
8. **To lock.** Which characters and which places need a reference made, and what is
   still open.

## The bible

Write the result as one block, in this shape. Aim for a page or two. If it runs long,
cut backstory that never shows on screen. Never cut a lock or a never line.

```text
[TITLE]: story bible, version 1, [date]

PREMISE
[Two sentences.]

TONE
Feels like: [...]  Never feels like: [...]
Look: [...]  Sound: [...]

WORLD RULES
1. [A rule, as something seen or heard.]

PLACES
[Name]: [what it is]. Layout: [...]. Light: [from where, how hard, how warm].
  Colours: [...]. Sound: [...]. Never: [...]. Plate: [to make / made].

CAST
[Name]: [role, and what they want].
  Look: [one line of what is visible].
  Voice and manner: [how they speak; a line they would say; how they move; when still].
  Never: [...]. With the others: [...]. Reference: [to make / made].

BEATS
1. [Who, where, what changes.]

PRODUCTION RULES
For: [...]. Style sentence: "[...]". Speech in: [...]. Always: [...]. Never: [...].

OPEN
[What isn't decided yet.]
```

- Test it before you hand it over: could someone who never saw this chat make a
  correct picture of any beat from this text alone? If not, ask for what is missing.
- Give it to the person as one block to copy. If this app can write files, offer to
  save it as a file for them.
- Say plainly where it lives: with the person. No tool here saves a story to Oztend. In
  a new chat, they paste it back in. Never rebuild it from memory.
- When the story changes, change the bible first, raise its version, and say which
  pictures made before the change no longer match.

## Using the bible

- List what is under To lock and ask where to begin. A character becomes a reference
  picture and a sheet with the `character-lock` guide. A place becomes a plate with the
  `scene-plates` guide. Shots come after, with the `video-director` guide. Read each
  with `get_guide`.
- Each of those is paid work: one quote and one yes each time, as the `oztend` guide
  says. Agreeing to the bible is not a yes to making anything.
- Before you write any prompt in this chat, read the entries it touches: the place, the
  cast in it, the beat, the production rules.
- A look lock is words for making the first reference picture. Once a character has a
  reference file, send the file and drop the look words. Never describe a picture that
  can be sent.
- Voice and manner go into a shot as what is seen and heard: the way they move, the
  line in quotes. Lore stays in the bible. A model follows only what shows.
- The style sentence opens every prompt, unchanged. Light and colour words for a place
  are reused unchanged.
- Mark the bible as things get made: "Reference: made", "Plate: made". When the person
  saves a character or a place on oztend.com, `get_my_context` lists it.
- If the person asks for something that breaks the bible, say so in one line and ask
  which should change: the request or the bible.

### Real people and other people's stories

- A character based on a real person needs that person's yes before any picture or
  voice of them is made. Ask kindly, once: "Is this you, or someone who has agreed to
  this?" The `character-lock` guide says more.
- Keep the titles and character names of other people's films, books and games out of
  the bible. Write what is seen instead.
- Oztend refuses what its rules forbid. If a job is refused for what it shows, say so
  plainly. Don't reword it to get past the refusal.

## When something is off

A fix to the bible is free. A fix to something already made is a changed job: a new
quote and a new yes.

| What the person sees | What to change |
|---|---|
| The interview drags | Offer to draft the rest as marked suggestions, for the person to keep or strike. |
| Answers stay vague | Ask what is seen or heard. Offer two choices. |
| The bible is too long to use | Cut backstory that never shows. Keep every lock and every never line. |
| A picture or clip breaks the story | Find the line that was missing or loose. Tighten the bible first, then fix the prompt and quote again. |
| Two characters sound the same | Sharpen each voice and manner lock. Give each one line only they would say. |
| A character looks different in a new picture | The look words did the work a file should do. Make the reference with the `character-lock` guide and send it. |
| Two entries disagree | Ask which is true, and fix both. |
| The person changes their mind | Change the bible, raise the version, and list what already made no longer matches. |
| A new chat has no bible | Ask the person to paste it in. Don't guess at it. |

## Never

- Never fill a gap in the story yourself without saying so.
- Never say the bible is saved on Oztend. It lives with the person.
- Never paste the whole bible into a prompt. Use the lines that show.
- Never quote or start anything during the interview.
- Never treat a yes to the bible as a yes to a price.
- Never make a real person's face or voice from the bible unless they have agreed.
