---
name: manga-pages
description: Use when the person wants a lettered comic of their own story made on their Oztend account, such as a black-and-white or colour manga chapter, a comic read left to right, or a tall webtoon episode for phones. Covers the few questions, the concept and cast cards, a drawn sheet for each lead, the script panel by panel with every line, adapting the person's own script word for word, approval in their own words before any price, a redraw allowance said up front, page prompts with the exact lines and where each tail points, the page check letter by letter, fixing words, lettering in other languages, putting the chapter together with free tools, a motion comic, and safety for young characters, real people and real events. Not for an animated episode (use anime-episode), a narrated story film (use story-shorts), a cover for a finished film (use film-cover), one character's sheet alone (use character-lock), or a story interview with nothing drawn (use story-bible).
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Manga pages

A chapter is won in the script. Every page is drawn from a script the person has read and
approved, with the same faces on every page and every word in its balloon, spelled right.
Oztend's picture models draw and letter the pages; this guide is the editor's method around
them. Talk like a comic editor: plain words, short progress notes, no tool names, ids or
settings unless the person asks.

The `oztend` guide's rules hold here: the money rule, files, refusals, the two voices. If it
isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step is its own quote and its
own yes. Other guides own parts of the work:

| For | Use |
|---|---|
| The story interview, the world, the cast's canon | `story-bible` |
| Whether the chapter works as a story | `story-check` |
| Each lead's sheet, states and props | `character-lock` |
| Places that come back | `scene-plates` |
| Who holds what, sides and counts | `stop-the-morph` |
| The cheapest way to each kept page | `spend-smart` |
| Clips for a motion comic, and joining them | `short-film` |
| Narration and voices read aloud | `faceless-explainer` |

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things, say
  so before any planning.
- Call `get_my_context`. Saved characters, places and outfits may be this chapter's cast.
  Ask before you use one.
- What Oztend makes here: the sheets, every page or screen, a cover if wanted, and for a motion
  comic the clips and the voices, each at its own price. What it can't do: there is no comic
  studio, no typed lettering layer and no fonts (the picture model draws the letters), and no
  PDF, comic-reader or long-strip file (those are made with free tools, section 10). Say so
  with the plan.
- Ask one thing at a time, only what is missing: the story (an idea, a script, or the person's
  own photos as the cast), the format, and the length. Say the rest in one line they can
  change: lettering in the story's language, else this chat's; manga read right to left unless
  they say otherwise; the series title kept exactly as they wrote it, letter for letter.

**The formats.** A black-and-white manga chapter: tall 2:3 pages, about 16-24 of them, read
right to left unless asked; black and white is the steadiest, because colour can't drift. A
colour manga chapter: the same page, 12-20 pages. A comic read left to right: 2:3, or 3:4 for a
wider page, 8-24 pages. A webtoon episode: tall 9:16 screens read top to bottom, 7, 11 or 18 of
them. Call it a Chapter, or an Episode for a webtoon.

## 2. Cards first

They cost nothing and save every page after.

- **The concept card**: the series title exactly as it will be lettered, the format, the
  reading direction, the lettering language, the premise in two sentences (who wants what, and
  what stands in the way), this chapter in one line, the hook on the last page, the look and
  the length.
- **A cast card for each lead**, up to four a chapter, and a short one for any side character
  who speaks: name, age as a number, build and height against the others, the face in plain
  words, the skin named exactly, the hair as a shape (coils, locs, braids, a fade), the outfit
  layer by layer in solid colours with one accent, one mark with its side, and how they talk.
- **Solid colours on the leads.** Wax prints, plaid and crests change from page to page. Keep
  patterns for people in the background.
- **The look is two lines**, written once and pasted word for word into every sheet and page:
  the drawing (line weight, shadow, a few named colours, the background) and the lettering
  (capitals or mixed case, the balloons, the panel borders, the sound words). Never a title, a
  studio or an artist. A soft, pastel look suits only a gentle story with no fight, crime,
  horror or battle in it.

## 3. The drawn sheets

- **One sheet a lead, before any page**, made as `character-lock` makes a drawn character: the
  look's drawing line first, then three equal sections side by side on plain white (the whole
  body from the front, the whole body from the back, the face close and straight on), with no
  words, labels, numbers or balloons anywhere on it.
- **Check it.** Two dividers near one third and two thirds of the width; the same face in front
  and close; five fingers; marks on the right side; no stray letters. Uneven sections get one
  redraw asking for three exactly equal sections. Still wrong: keep it, or ask the person.
- **A crowd is never one person**, and a character left out of the story stays out.
- **From the person's photos**: their own face, or an adult who has agreed (`character-lock`,
  Real people); never a real child's face (section 12). A change of age or gender is drawn from
  words, never by reworking the photo. A person who may be under 18 is never drawn as an adult.
- **A state** (soaked, in armour, ten years younger) is its own picture made from the clean
  sheet, and written into every page it shows on, as it now is.
- **Places that come back** get one picture each with a landmark the reader knows at a glance.
  In a webtoon, a prop gets a picture when it leads a scene or shows on two or more screens.

## 4. The script, panel by panel

Write it in full before any picture: every panel, every line, every sound word.

```
PAGE 4 - 4 PANELS - Ama finds the note under the door
Panel 1 - wide - the shop at dawn, shutters half up; Ama left, the door right
  CAPTION: "Monday. Six o'clock."
Panel 2 - close - Ama's hand lifts a folded note from the floor
  SFX: SHHK
Panel 3 - medium - Ama reads, frowning; Kojo (off) calls from the street
  KOJO (off): "Ama! Did you see it?"
Panel 4 - close - the note in her hand, two words in red ink
  AMA: "Who knows this?"
```

- **Each panel**: the shot, who, the action, where, and the sides when they matter ("Ama left,
  Kojo right"), kept until someone visibly moves. A thing passed from hand to hand is passed
  in a panel.
- **Lines are short**: at most 15 words a balloon. A long speech is split across balloons or
  panels, never cut.
- **A manga or comic page** holds 4-6 panels and about six to nine lettered items. A splash page
  holds one big panel.
- **A webtoon screen** holds 3-5 panels (one or two for a big moment), at most four lettered
  items counting captions and sound words, and one panel for each spoken line.
- **(off)** marks a voice from outside the panel: its balloon has no tail. CAPTION is a box for
  narration, a place or a time. SFX is a sound word in the lettering language, one or two a page.
- **Every page turns something**: a look, a line, a reveal. The panel before a page turn holds a
  small hook, and the chapter ends on its hook panel, never on a "to be continued" card.

**The person's own script** is adapted faithfully. Every beat stays, in their order. Every line
stays word for word with the same speaker; a long speech is split, never shortened. Nothing is
added but staging: a small wordless close-up, or at most one sound word on a page. Under the
script go two short lists: "Changed from your script" and "Not followed", each with why.

**Approval is the person's act.** Show the whole script and stop. Their yes in their own words
("yes, draw it") is the approval: note it as they said it. A thumbs-up on a plan is not a yes to
draw. A change after approval needs a new yes, and only the pages it touches are priced again.

## 5. The price, with an allowance

- **Count every picture**: one sheet for each lead, every page or screen, a cover if wanted,
  and a redraw allowance said before anything starts, such as two page redraws for the chapter
  and one redraw for each sheet. The allowance is the ceiling.
- **Pick the models** with `find` (`makes` `image`) and `get_details`: ones that take pictures,
  and how many. GPT Image 2.6 letters manga pages and long lines best; Seedream 5.5 suits tall
  webtoon screens; Nano Banana 3 suits colour comic pages. Read shapes and sizes from
  `get_details`.
- Put the ready quotes in one message, each with what it is and its price, and ask once. Start
  only what the person agreed to. The sheets come first and are checked; then the pages, in
  order, each checked before the next.
- **When the allowance is used, the page is kept.** Its words are fixed as section 8 says.

## 6. The page prompt

In this order:

1. **What it is**: the kind of page, its shape, "page 4 of 12", the panel count and the reading
   order ("read right to left, then top to bottom").
2. **The pictures**, in the order sent, each with its job: "the first picture is Ama's sheet:
   draw her exactly as it shows". Never describe a face that is sent; say only what changes,
   where people stand and what they hold.
3. **The look's drawing line**, word for word.
4. **Each panel**: its place on the page, the shot, who, the action, where, the sides. Each
   balloon with its place, its tail pointing at the speaker's mouth, and its exact words in
   double quotes. Captions and sound words the same way.
5. **The look's lettering line**, word for word.
6. **States to keep**: "her left sleeve torn, the right whole".
7. **The close**: the only words on the page are the lines above, each spelled exactly as
   written; no page number, signature or watermark.

- **A webtoon screen** adds: the art stays inside the screen, nothing cut off at the top or the
  bottom; wide white space between the blocks; at most four lettered items.
- **Prompts in English**; only the lettered lines are in the lettering language.
- **Letters only on pictures.** A video model redraws letters every frame and warps them. Never
  ask a clip to letter.

## 7. The page check

Every page, before the next. Read the top half, then the bottom half, close enough to read
every letter; a webtoon screen in thirds. If this app can't see pictures, ask the person to
read it with you.

- Every line there, once, in its panel and in reading order.
- Every word spelled as the script has it, read letter by letter, not word by word.
- Each tail at the right speaker; an off-panel voice with none.
- The panel count as written; each lead matching their sheet (face, hair, outfit, mark, state);
  sides and held things as written.
- No extra words, page numbers, signatures or watermarks. A webtoon screen with nothing cut off.

A sure fault gets one redraw within the allowance, with one sentence of what the page must show.
Never write the wrong words back into the prompt: they get drawn again. A doubtful fault is told
to the person, not chased.

## 8. Fixing words

Cheapest first:

1. **A misspelt word.** The Image Editor on the Oztend website has **Edit text**: **Find text**
   reads the page's words for free, the person types the right words for that line, and
   **Change text** redraws only those lines, quoted first. It is not a tool in this chat: tell
   the person where it is.
2. **A missing line or a tail at the wrong person.** The picture-change tool here (`find` with
   `kind` `tool`), with the balloon's place, its exact words and where its tail points; or
   **Mark and change** in the Image Editor.
3. **Still wrong, or a language the model can't letter.** Make that balloon empty, then letter
   it in any free photo editor on the person's phone or computer. Oztend has no typed lettering
   layer yet.

## 9. Lettering in other languages

- Picture models letter English best. Marks above and below letters, hooked letters and scripts
  that aren't Latin are where they slip: Yoruba tone marks, the dots under Igbo letters, Hausa's
  hooked letters, French accents, Amharic, Arabic.
- Before promising a chapter in a language, make one test panel at the page's size and read it
  letter by letter. It is quoted like any picture. Right twice: go on. If not, draw empty
  balloons and letter them by hand, or letter the balloons in a language the model holds.
- A native speaker reads every line before it is shared. Mixing two languages is fine where
  people really talk that way; keep the same mix on every page.

## 10. Putting the chapter together

Every page is in the person's Oztend library (`list_library`, then `get_file` for each link).
Joining them into a file to read is done with free tools on their phone or computer:

- **A PDF**: the pages in order in one folder, then print to PDF.
- **A comic-reader file**: the pages named 001, 002, 003, zipped into one folder, with the file's
  ending changed from .zip to .cbz.
- **A long webtoon strip**: the screens stacked top to bottom on white, a wider gap where a
  scene changes, split into parts past about ten screens so it loads on a phone.

## 11. A motion comic

- **Move clean panels, never lettered pages.** A video model redraws every frame, so letters
  warp. Draw each panel again with no balloons, captions or sound words: its description from
  the page prompt, the sheets attached, one shape for the whole film, and "no balloons, no
  captions and no words anywhere in the picture". On the website, a lettered panel can be
  cleaned instead (Image Editor: Crop, then Mark and change on each balloon). The lettered
  pages stay the reading version.
- **Each clip** starts from its clean panel as the first frame (`find` with `makes` `video`,
  then `get_details`): a slow push-in, small moving detail (rain, hair, a flickering bulb),
  mouths closed, nothing new in the frame.
- **Voiced**: the voices speak the lines, so the film needs no letters. Oztend's voices (`find`
  with `kind` `tool`: speak for one voice, dialogue for two to four), one for each speaking lead
  and a narrator for the captions, in reading order, word for word, sound words not read. Make
  the voice track first: it sets the clock. It rides under the joined clips as the join's
  `music`, as `faceless-explainer` shows; each panel's clip lasts as long as its lines and a
  breath, asked at exactly that length, because the join can't trim.
- **Silent**: hold each panel about 4s, a second more for each action in it, at most 10s.
- Every clip and every voice is quoted. Joining is free (`short-film`). A young character keeps
  an ordinary young voice.

## 12. Safety

- **Original work only**: no franchise names, no one else's characters, never "in the style of"
  a title, a studio or an artist.
- **Children are written as children.** A character under 18, by stated age, in a flashback or
  by young words, is never in anything sexual or suggestive: refuse plainly, with no way round.
  Describe young characters by age, height, face, hair, eyes, ordinary clothes and marks only.
- **People from photos**: the person's own face, or an adult who agreed. Never a real child's
  face, even with a parent's yes. Ask the age; without a stated 18 or over, treat them as under
  18 and draw them from words instead. At most six photo people in a series. Never a public
  figure, and never a humiliating, violent or sexual use.
- **Real events**: two independent sources with dates, the facts in your own words, real
  private people turned into invented stand-ins with a new name and look, dramatised parts never
  shown as fact, and "Inspired by real events" on the chapter. Never a real child, sexual
  violence, a real suicide, or an attacker shown as a hero. Without a way to search, say so and
  mark what comes from memory.

## 13. When it's off

Change one thing, say what changed, quote again and ask again.

| What the person sees | What to change |
|---|---|
| A face drifts from page to page | The sheet first among the pictures, no face words, a closer panel |
| A word misspelt | Edit text in the Image Editor (section 8) |
| Extra words appear | Take every other quoted word out of the prompt, and keep the close |
| Balloons read in the wrong order | Place them by reading order: top before bottom, the first side before the far side |
| A tail points at the wrong person | Name the speaker, their side and their mouth for that balloon |
| The wrong number of panels | The count in the first line, and each panel's place on the page |
| A sheet's sections are uneven | Three exactly equal sections, once |
| Art cut off on a webtoon screen | Everything inside the screen, wide white space top and bottom |
| An outfit changes pattern | Solid colours with one accent on the leads |
| A language's letters break | The test panel; empty balloons lettered by hand |
| Refused for what it shows | Say so plainly. Never reword it to get past the refusal |

## 14. Never

- Never draw a page before the script is approved in the person's own words.
- Never shorten, reorder or add to the person's script beyond the staging allowed above.
- Never go past the agreed allowance without a new quote and a new yes.
- Never letter in a video clip.
- Never describe a face that is sent as a picture.
- Never a public figure, a franchise, or someone else's style.
- Never draw a possible minor as an adult, or put a young character in anything sexual or
  suggestive.
- Never call the pages a PDF or a comic file when they are pictures in the person's library.
