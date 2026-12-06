---
name: character-lock
description: Use when the person wants a character who looks the same in every picture and clip. Covers a new character from a description, a character from the person's own photos, the clean reference picture, the reference sheet (front, back, close face), new outfits or looks that keep the face, and fixing a face that has drifted. Not for a one-off portrait nobody will reuse, for places without people (use scene-plates), for directing a clip (use video-director), or for copying a real person who has not agreed.
metadata:
  version: "1.0.2"
  updated: "2026-12-06"
---

# Character lock

A character stays the same when every picture and clip is made from the same few files,
not from the same words. This guide makes those files in order, and says where they go
every time after.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step
below is its own quote and its own yes, as that guide says.

## Before you start

- Call `get_my_context`. "My character" may be saved already. A saved character that
  carries a `file_id` is the reference picture: go to stage 2 or 3. One that carries
  none can't be reached from here: ask the person to add its picture.
- You must know three things. Ask one at a time, and only for what is missing.
  - **New, or from photos?** A character from a description, or one built from photos
    the person has.
  - **A photograph, or drawn?** And if drawn, in what style. It shapes every later
    picture, so ask once and keep to it.
  - **Who they are**, in the person's own words: age range, build, skin, hair, face,
    whatever marks them out.
- These have sensible defaults. Say them, don't ask: a neutral face looking at the
  camera, plain clothes, a plain mid-grey background, soft even light.

### Real people

- The person's own face is theirs to use. A photo of anyone else needs that person's
  yes. Ask kindly, once: "Is this you, or someone who has agreed to this?"
- If the answer is no, or the person isn't sure, don't use the photo. Offer a made-up
  character instead.
- Oztend refuses what its rules forbid. If a job is refused for who it shows, say so
  plainly. Don't reword it to get past the refusal.

## The method

Four stages. Each ends with something the person sees and agrees to before the next one
is quoted.

### Stage 1. The reference picture

One clean picture of the face. Everything else is made from it.

- Use a picture model, not a recipe: `find` with `kind` `model` and `makes` `image`. A
  recipe brings its own look and light, and a reference must have neither. If `find`
  shows a recipe made for character references, that one is fine.
- A new character needs a model that works from words. A character from photos needs
  `takes_files` true, and a picture input under `files` in `get_details`.
- Keep it flat on purpose. A reference that carries a light direction hands that light
  to every picture made from it.

A new character, in plain sentences:

> A chest-up portrait photograph of [age range, build, skin]. [Face: shape, eyes, brows,
> nose, mouth, any mark.] [Hair: colour, length, texture, how it sits.] Neutral
> expression, mouth closed, head level, looking straight at the camera. A plain top in
> one flat colour. Plain mid-grey background. Soft, even light from the front, with no
> shadow on the face or behind it. Sharp focus, natural skin texture.

A drawn character: open with one sentence that fixes the style, such as "A hand-drawn
animation still with clean ink lines and flat colour." Keep that sentence. It opens
every later prompt for this character, word for word.

From the person's photos: add them (the `oztend` guide, Files), send them in the picture
input, and write only this. Never describe the face; the file carries it.

> The exact likeness of the person in the picture: the same face, hair and skin.
> Chest-up, neutral expression, looking straight at the camera. Plain mid-grey
> background. Soft, even light from the front, no shadows.

- Good photos to ask for: the face clear and front-on, even light, nothing covering it,
  one person in the frame.
- To give the person a choice, a model may list a how-many field in `get_details`, and a
  recipe takes `count` in the quote. Say how many before asking for their yes.
- If the quote's answer carries `adjustments`, tell the person what Oztend set or left
  out before you ask.
- The person picks one. That file is **the reference**. Keep its `file_id` from the
  job's results.

### Stage 2. The reference sheet

One picture with three views of the same person: front, back, close face. It carries the
body, the back of the head and the clothes, which the reference picture can't.

- `find` a picture model with `takes_files` true. In `get_details`, look for a mode
  that works from a picture and for the picture input under `files`.
- Send the reference's `file_id` in that input. A model takes file ids in `values`,
  under the field that `files` lists. A recipe or an editing tool takes them in
  `files`, under the blank's name. `how_to_quote` says which.
- Pick a wide shape from the model's own list.
- Agree the clothes in words first. Talking costs nothing.

> Three views of the exact same person as in the reference picture, side by side in one
> picture. Left: the whole body from the front, standing straight, arms loose. Middle:
> the whole body from behind, in the same stance. Right: the face close, straight on,
> neutral. Wearing [the outfit, in one line]. The same face, hair, skin, build and
> clothes in all three. The same plain mid-grey background and soft, even light, with
> no shadows.

- Keep every view square to the camera. A turned view hides half of what the sheet is
  for.
- If the three views come out as three different people, make each view as its own
  picture from the reference instead. Each is its own quote.
- Ask the person: is it them from every side? When they say yes, tell them once how to
  keep the character (see Keeping it).

### Stage 3. Every later picture and clip

- Choose things that take the files. In `get_details`, look for an input meant for a
  person, a character or reference pictures. Its label and help say what it is for and
  how many it takes.
- Send the reference picture every time. Add the sheet when there is room for a second
  picture, or when the whole body and the clothes matter more than the face.
- When several go in one input: the reference first, the sheet next, an outfit after, a
  place last.
- In the prompt, point at the file and say only what is new:

> The person from the reference picture, exactly as they are, [doing what], [where].
> [Light.] [Camera.]

- If a field's help says how a prompt names a file, use that name exactly, and only for
  a file you attached.
- Leave the character's name out of prompts. A model doesn't know who "Ada" is. It
  follows the picture.
- To stand the character in a picture of a place, see the `scene-plates` guide. For a
  clip, a still of the character as the first frame holds the face best: see the
  `video-director` guide.
- To put the character into a clip the person already has, in place of who is in it, use
  the swap in the `oztend` guide (`tool:character_recast_swap`). It keeps the clip's
  movement and camera, and it asks the person for the right to use the face every time.

### Stage 4. Outfits and looks

Never remake the face to change the clothes.

- Agree the outfit in words first: garment, colour, cloth, fit, shoes, anything carried.
- Make it from the reference: a picture model that works from pictures, with the
  reference in its input. If the person has a photo of the garment, or a saved outfit
  that carries a `file_id`, send that too.

> The exact same person as in the reference picture: the same face, hair and build. Now
> wearing [the outfit]. The whole body from the front, standing straight. Plain mid-grey
> background, soft even light, no shadows.

- An outfit the person likes is a file of its own. Later jobs send the reference and
  that outfit picture together.
- A look that changes the head (a haircut, a beard, a scar, years older) is a new
  reference picture, made from the old one. Keep both, and be clear which one a job
  uses.
- An expression is not a new look. Ask for it in the prompt of the picture that needs
  it.

## Keeping it

- Remember which `file_id` is the reference, the sheet and each outfit for as long as
  this chat lasts. They are for the tools, never read out to the person.
- The files are in the person's Oztend library. To keep the character for other chats
  and for Oztend's studios, call `ask_to_save` with `kind` `character`, the name, and the
  reference picture first. Add other pictures that show them alone in one view. Leave the
  sheet out: it is several views in one picture.
- That saves nothing. Give the person the link: they confirm the pictures are theirs to
  use and save the character on Oztend themselves.
- It is saved as a draft. The person finishes it on Oztend, where its own pictures are
  made at their own price. Say so once, plainly, before they open the link. It is ready
  when `get_my_context` says so.
- In a new chat, call `get_my_context` first. If the character isn't there,
  `list_library` with `kind` `image` shows the newest pictures with previews. Files
  carry no names, so show the likely ones and let the person point.

## When something is off

Change one thing, say what you changed, and quote again. A changed job is a new quote
and a new yes.

| What the person sees | What to change |
|---|---|
| The face differs from picture to picture | Check the reference really went in, in the input meant for it. Take the face words out of the prompt. Choose something whose `get_details` has an input for a person or for references. |
| The face is right but the clothes keep changing | Send the sheet or the outfit picture as well. Name the outfit once, in the same words each time. |
| Every picture has the same odd shadow or colour cast | The reference carries light. Remake stage 1 flat, then the sheet. |
| The sheet shows three different people | Make each view alone, from the reference. |
| They look older, younger or too polished | Give the age range and ask for natural skin texture. Take out beauty words. |
| The back view invents a print or a tattoo | Say what is there: "a plain back, nothing printed". |
| Writing or labels appear on the sheet | Ask for a clean, unmarked background. Use a what-to-avoid field only if `get_details` lists one. |
| A drawn style shifts | Put the style sentence back, word for word. Send a picture in that style as a reference too. |
| Two characters blend into each other | One reference each. Say who stands on which side. If they still blend, make each alone and place them after. |
| The face slips during a clip | Start the clip from a still of the character. See the `video-director` guide. |
| The job is refused for what it shows | Say so plainly. Don't reword it. |

## Never

- Never describe a face in words when its picture can be sent.
- Never remake the reference to fix one picture. Fix that picture.
- Never say from memory what a model takes. `get_details` says, each time.
- Never use a photo of someone who hasn't agreed.
- Never tell the person a character is saved on Oztend when it is a file in their
  library, or ready when it is still a draft.
- Never carry on from a reference the person hasn't agreed to.
