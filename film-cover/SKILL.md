---
name: film-cover
description: Use when the person has a finished film, episode or short and wants a cover or poster that shows the real film with its title spelled right, made on their Oztend account, such as a wide cover for a video page, a tall poster for a festival entry, a phone status cover or a square for a feed. Covers finding the film, taking frames at chosen seconds for free with more of them near the end, the understanding sheet with a frame time behind every claim, the gate before any prompt, two cover ideas (the turn and the symbol), the frame as the reference, the prompt order, the title rules for capitals, the letter I, lines and contrast, quoting each picture, the letter-by-letter check, one title redraw, fixing words, and handing over. Not for a poster for a film not made yet, which an Image Studio poster recipe makes from a theme, a click-worthy video thumbnail with the person's face (use thumbnails), a product poster or banner (use product-shoot), or a lettered comic page (use manga-pages).
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Film cover

A cover sells the film people will actually watch. It is made from the film's own frames, not
from the maker's idea of it, shows the moment the film turns or the one object that stands for
it, and carries the title spelled exactly right. The frames are the truth; the maker's notes,
script and prompts are only leads.

The `oztend` guide's rules hold here: the money rule, files, refusals, the two voices. If it
isn't loaded, read it with `get_guide`, topic `oztend`. Each picture is its own quote and its
own yes. Others help: `thumbnails` for a click cover built round the person's face,
`character-lock` for keeping a hero's face, `camera-director` for the view as a feeling, and
`spend-smart` for the cheapest way to a kept cover.

## 1. Find the film

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things, say
  so before any planning.
- The film is one finished file: a joined film, an uploaded film, or one finished clip the
  person names. Ask which, or `list_library` with `kind` `video` and let the person point.
  Never guess that one clip among many is the film. If there are only raw clips, ask.
- Get the project's title exactly as the person writes it, letter for letter, and where the
  cover will be seen: a video page (wide), a festival entry (tall 2:3), a phone status (9:16),
  a feed (square). Two covers is the default.
- `check_clip` on the film. It is free: its length, its cuts and its longest shot. The cuts
  show where the scenes change.

## 2. Take the frames

- `cut_frame` with the film's `file_id` and `at` set to a number of seconds. It is free, and
  each frame is kept as a picture in the person's library, ready to be a reference. Say so once.
- **Half the frames from the last quarter**, where the turn, the reveal and the payoff live;
  the other half spread across everything before it. About a dozen for a short film, more for
  a long one, plus one inside each big scene change that `check_clip` found.
- Start a second in, never on the first frame: many films open on black. The film ends at its
  last frame of story; credits, a logo card or a promo after it are not the film.
- Laurels, a logo or a watermark sitting in the same corner of every frame are laid over the
  film, not part of it.
- Write each frame's time beside it as minutes and seconds. Every claim later points at one.
- Look at every frame. If this app can't see pictures, give the person the links and ask what
  each one shows.

## 3. The understanding sheet

Write it from the frames first, then from the maker's notes. Anything only the notes say is
marked "the maker's words, not in the film", and never goes into a prompt as fact.

1. **Logline**: who wants what, and what stands in the way, with frame times.
2. **The turn**: what changes or is revealed, with its time.
3. **What it is about**: the idea under the plot.
4. **The hero**, by body part: hair, face, skin, clothes, what they carry and how many. This is
   for the check, not for the prompt.
5. **The central object**: the one thing that stands for the film, with a count.
6. **The look**: drawn or filmed, the colours, the light, and the film's own title card if one
   shows (its wording, capitals or not, its letters, its colour).

## 4. The gate

Lines 1, 2 and 5 must each be one confident sentence about what is seen, with a frame time
behind it. If one is open, take frames a second apart across that stretch and look again. If it
is still open, show the person the frames and ask one exact question ("At 07:42, is she cutting
her mother's cloth or a new one?"), then stop until they answer. A meaning the frames leave open
is named as open at the handover. Never guess.

## 5. Two ideas

- **The turn**: the moment the film changes, in the film's own action and direction of travel,
  staged bigger and from a new angle and distance. Never a copy of the film's own shot, and
  never its title shot.
- **The symbol**: the central object as one bold graphic picture, two or three colours, wide
  empty space. A centred title suits it when the picture is symmetrical.
- **On request**: a studio cover (the hero on a plain seamless ground, the title huge behind
  them, the hero overlapping at most part of one letter), a tall version, a phone status cover
  or a square. A new shape is a new picture, not a crop.

## 6. The model and the reference

- `find` with `makes` `image`, then `get_details`: a picture model that takes pictures, in the
  shapes the person needs. Seedream 5.5 is the first choice for most covers; GPT Image 2.6 for
  long titles, several lines, accented letters and scripts that aren't Latin.
- **One clean frame for each cover** as its reference, with no subtitles or captions burnt in.
  For the hero, the frame where the face is largest and sharpest.
- **Point at the frame, never describe it.** Ask for the exact likeness of the person in the
  picture, and write only what changes: the pose, the action, the place, the light. Point by
  position when the frame holds two ("the man on the right of the picture"). Counts and which
  hand holds what are the only details added about a thing in the frame.
- With no person, or when every frame of the moment has text burnt in, describe the object in
  words: its material, colour, size and marks, with a count.

## 7. The prompt, in order

1. **The scene.** What kind of cover and its shape ("a designed film cover, one strong picture,
   not a collage and not a screenshot"); who, by pointing; the place in three depths (near,
   middle, far); one light, named, from past which edge, and "no other light"; two or three
   colours from the film; the angle as a feeling (low from the ground, close to the face, from
   far above), never a lens figure; how the film is made (drawn with clean outlines and flat
   colour, or filmed on a grainy night street); the title zone, described as nothing but
   background, with the subject fully clear of it.
2. **The title.** Where it sits (on the right two-fifths when the action runs left, and the
   reverse); the exact title in double quotes; then the rules in section 8.
3. **The reference line.** Which frame, at what time, and what to keep from it; a line to ignore
   any laurels, logo or watermark in it.
4. **The close, always last**: the only text in the image is the title, with no tagline,
   credits, subtitles or watermark.

## 8. The title rules

- **The project's title, exactly**, even where the film's own title card differs. Name the
  difference at the handover.
- **Capitals are safer than mixed case.** In capitals, add: all capitals, every letter the same
  full height, no small capitals, no lowercase letters.
- **The letter I.** Models often draw a small dotted i inside a capital word. For each word
  with an I, add that the I in that word is a full-height capital I, a plain vertical bar.
- **Long titles go on lines.** Four or more words on two or three lines, saying which words go
  on which line, every line the same letter height.
- **One long word on a tall cover** splits at a syllable onto two lines, both parts written out,
  with "exactly two lines of text".
- **Mixed case, spelled out.** Write it exactly, then spell the case: one capital K, then the
  lowercase letters a, d, u, n, a.
- **Contrast in words**: light lettering over the dark ground behind it, or dark over light, to
  match the scene you described.
- **Lettering made for this film**: a letterform and a texture from its world (tall capitals
  cut from tin, thick brush capitals, thin hand-inked capitals), in one colour.
- **The letters stand alone**, with nothing drawn beside, under or inside them, and the ground
  runs on unbroken behind them: no panel, box or frame.
- Quoted words invite lettering. The title is the only quoted text in the prompt.

## 9. Price and make

- Quote each cover. A pair is two pictures. Say the allowance before anything starts: one
  title redraw for each cover, each quoted when needed.
- Put the ready quotes in one message, each with what it is and its price, and ask once. Start
  only what the person agreed to.

## 10. The check

Before anyone sees it. It is free.

1. **See it small**, at the size it will be seen. Do the title and the hero read?
2. **Crop to the title** and read it letter by letter. Count the letters against the title.
   Look for a lowercase letter, a small capital, a dotted i, a doubled or missing letter, an
   extra line or mark.
3. **Nothing extra**: no other words, no second title, no logo, no figure or object the prompt
   didn't ask for; nothing crossing the title zone; the subject not cut by the frame's edge.
4. **Against the frames**: line 4 of the sheet, part by part. The same hero, the same counts,
   the film's own drawing or film look.
5. **A near-copy**: if the cover nearly repeats the reference frame, say so, and restage it from
   a new angle and distance.

## 11. When something is wrong

- **A title fault gets one redraw**, with the fault written in ("the title has exactly 14
  letters"; the I rule for that word; the capitals line in full). It is quoted like any picture.
- **Still wrong after that**: the Image Editor on the Oztend website has **Edit text**. **Find
  text** reads the words for free; the person types the right spelling, and **Change text**
  redraws only those lines, quoted first. It is not a tool in this chat: tell the person where
  it is. Failing that, the title is typed over the cover in a free editor on their phone or
  computer. Oztend has no typed lettering layer yet.
- **Any fault outside the title** is named at the handover, not chased with more pictures.
- **A title in another language**: test it first on one small cover, quoted. Name each accent,
  dot or hooked letter in turn. A native reader reads the result. If the script won't hold,
  make the cover without a title and letter it as above.

## 12. Hand over

Say, in plain words, for each cover:

- the idea and its frame times (the turn from 07:40 to 07:42; the lamp at 02:05 and 08:15);
- what you read in the film (the logline and the turn), with "if we misread it, say so";
- any difference between the project's title and the film's title card;
- any of the maker's words you used, and any near-copy;
- what was checked (the title letter by letter, the hero against the frames, the counts), and
  any fault you named but didn't chase;
- what was charged, as `check_jobs` reports it.

Never rank the covers unless asked; let the maker choose. Never show prompts or ids. For print,
the Image Editor's **Upscale** makes it bigger; read the title again afterwards.

## 13. Several films

Take the frames and write the sheet for every film first. Give one plan with every cover
listed; each picture is still quoted and starts on its own yes. A film held at the gate doesn't
hold up the others: ask its question and carry on. Keep results grouped by film, and name any
film you couldn't read rather than skipping it.

## 14. Never

- Never write a cover from the maker's words alone when the film can be looked at.
- Never guess which clip is the film, or what the turn is.
- Never describe in words a person who is sent as a picture.
- Never change the project's title, or let another quoted word into the prompt.
- Never chase a fault outside the title with more pictures, or go past the allowance without a
  new quote and a new yes.
- Never a real person on a cover without their yes, and never another film's title, poster or
  characters.
