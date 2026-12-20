---
name: character-lock
description: Use when the person wants a person, or a real kind of animal, who looks the same in every picture and clip. Covers a new character from a description, one from the person's own photos, keeping a face exactly as it is, the clean reference picture, clothes named layer by layer and made on them before the sheet, the sheet with one readable face (the front with the head left out, the back, the face close), the same character in another medium (photo, drawn, 3D, clay), new outfits and looks, states such as wet, tired or hurt made as separate edits, the things they carry, animals in the cast, and fixing a face that has drifted. Not for a one-off portrait nobody will reuse, an invented creature, machine or hero object (use creature-design), a brand mascot (use brand-identity-director), garment sheets, logos on clothes or try-ons (use merch-sheets), places (use scene-plates), directing a clip (use video-director), a whole cast decided from a story (use cast-director), or copying a real person who has not agreed.
metadata:
  version: "2.1.0"
  updated: "2026-12-20"
---

# Character lock

A character stays the same when every picture and clip is made from the same few files, not
from the same words. This guide makes those files in order, and says where they go every time
after.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step below
is its own quote and its own yes, as that guide says. Other guides take it from here:
`scene-plates` puts the character in a place, `video-director` and `acting-director` direct
them in a clip, and `stop-the-morph` keeps them the same inside one. Before this guide,
`cast-director` decides a whole cast from a story, one appearance card each.

## Before you start

- Call `get_my_context`. "My character" may be saved already. A saved character that carries
  a `file_id` is the reference picture: go to stage 2 or 3. One that carries none can't be
  reached from here: ask the person to add its picture.
- You must know three things. Ask one at a time, and only for what is missing.
  - **New, or from photos?** A character from a description, or one built from photos the
    person has.
  - **The medium.** A photograph, hand-drawn, 3D animated, clay. Ask it apart from what the
    character is for (a film, posts, a series): the use doesn't decide the medium. It shapes
    every later picture, so ask once and keep to it.
  - **Who they are**, in the person's own words: age range, build, skin, hair, face, whatever
    marks them out.
- These have defaults. Say them, don't ask: a calm face looking at the camera, plain clothes,
  a plain mid-grey background, soft even light.
- Not a person or a real animal? An invented creature, machine or hero object: use
  `creature-design`. A mascot that speaks for a brand: use `brand-identity-director`.

### Real people

- The person's own face is theirs to use. A photo of anyone else needs that person's yes. Ask
  kindly, once: "Is this you, or someone who has agreed to this?"
- If the answer is no, or the person isn't sure, don't use the photo. Offer a made-up
  character instead.
- Oztend refuses what its rules forbid. If a job is refused for who it shows, say so plainly.
  Don't reword it to get past the refusal.

### A face stays as it is

- Never lighten skin, slim a face or a body, narrow a nose, thin the lips, loosen hair texture
  or smooth a face towards someone else's idea of beauty. Not in the reference, not in an
  edit, not as a "fix". The person's photo, or their own words, decide.
- Leave beauty words out ("flawless", "perfect skin", "model looks"). They do exactly that.
- For a character from words, name skin and hair plainly: "deep brown skin with warm
  undertones", "short natural coils, black".
- A result that has drifted this way is a fault, not a style. Say so and fix it.

## Stage 1. The reference picture

One clean picture of the face. Everything else is made from it.

- Use a picture model, not a recipe: `find` with `kind` `model` and `makes` `image`. A recipe
  brings its own look and light, and a reference must have neither. A new character needs a
  model that works from words. A character from photos needs `takes_files` true, and a
  picture input under `files` in `get_details`.
- Keep it flat on purpose: soft, even light from the front, no shadow on the face or behind
  it. A reference that carries a light direction hands it to every picture made from it.
- Ask for full natural colour. A grey background can drain the colour from the whole picture.

A new character, in plain sentences:

> A chest-up studio photograph of [age range, build, skin]. [Face: shape, eyes, brows, nose,
> mouth.] [Marks, each with its side and place: "a thin scar through the eyebrow on the left
> of the picture".] [Hair: colour, texture, length, how it sits.] A calm face, mouth closed,
> head level, looking straight at the camera. A plain top in one flat colour. A plain mid-grey
> background. Soft, even light from the front, no shadow on the face or behind it. Full natural
> colour, natural skin texture.

- Say the skin texture once. Said again and again, the pores turn harsh.
- **Drawn, 3D or clay.** Open with one sentence that fixes the medium, such as "A hand-drawn
  animation still with clean ink lines and flat colour." Keep it word for word: it opens every
  later prompt for this character.
- **The same character in another medium.** Make it from the reference picture, change only
  the medium sentence, and keep what makes them themselves: the outline, the hair's shape,
  the colours, the marks, the size of the head against the body.

From the person's photos: add them (the `oztend` guide, Files), send them in the picture
input, and write only this. Never describe the face; the file carries it.

> The exact likeness of the person in the picture: the same face, hair and skin. Chest-up, a
> calm face, looking straight at the camera. Plain mid-grey background. Soft, even light from
> the front, no shadows. Full natural colour.

- Good photos to ask for: the face clear and front-on, even light, nothing covering it, one
  person in the frame.
- To give a choice, a model may list a how-many field in `get_details`, and a recipe takes
  `count` in the quote. Say how many before asking for the yes. If the quote carries
  `adjustments`, say what Oztend set before you ask.
- The person picks one. That file is **the reference**. Keep its `file_id`.

## Stage 2. The outfit, then the sheet

One picture with three views. It carries the body, the back of the head and the clothes,
which the reference can't. It shows **one readable face**. A model that reads three faces in
one picture averages them, and the face drifts; with one, it takes the face from that panel
and the body, clothes and stance from the others.

- `find` a picture model with `takes_files` true, and send the reference's `file_id` in its
  picture input. A model takes file ids in `values`, under the field that `files` lists; a
  recipe or an editing tool takes them in `files`, under the blank's name. `how_to_quote`
  says which. Pick a wide shape from the model's own list.
- **Agree the clothes in words first, layer by layer from the skin out:** "a white vest, over
  it an open short-sleeved shirt in faded green, khaki trousers, brown leather sandals". When
  only the outer layer is named, its trait spreads: "sleeveless" can take the sleeves off the
  back view. So in each full-body view, say where each sleeve runs, whole.
- **The outfit on them first**, when the clothes must hold (a uniform, a wedding outfit, real
  cloth with its own cut): one picture of the whole body from the front, head to shoes,
  wearing it, made from the reference. Once agreed, send it second, after the reference, and
  write "wearing the outfit in the second picture" in place of the layers.
- **The clean base.** The sheet shows them dry, clean, rested and calm, in their main outfit.
  Wet hair, sweat, dust, wounds, tears and a later costume are states (stage 4). A state put
  into the base comes back in every clip.
- **Call them photographs.** "Reference sheet", "concept art" and "character design" pull a
  photo character towards a drawing.

> One picture: three studio photographs of the person in the reference picture, side by side,
> at the same scale. Left, the whole body from the front, standing straight, arms loose, with
> the head left out: the figure keeps its full height, the collar opens onto an empty dark
> hollow with nothing above it, no skin and no cut edge. Middle, the whole body from behind
> in the same stance, the head included, showing the back of the hair. Right, the face close
> and straight on, calm: the only face in the picture. Wearing [the outfit, layer by layer],
> the shirt sleeves whole from shoulder to elbow in both full-body views. The skin the same
> tone and depth on the face, neck, arms and hands in every view. The same plain mid-grey
> background and soft, even light, no shadows. Full natural colour. [Each mark, with its side.]

- **An open neckline** (a scoop, a boat neck, a strapless top) has nothing to hollow: "the
  neck ends in a clean, flat, level edge, like a dressmaker's form".
- **Drawn, 3D or clay.** A drawn face is a few fixed lines and holds from view to view, so
  the head may stay on in all three. If the views come back as different people, use the
  one-face layout above.
- Keep every view square to the camera. A turned view hides half of what the sheet is for.
- If the three views come out as three different people, make each view as its own picture
  from the reference. Each is its own quote.
- Ask the person: is it them from every side? When they say yes, tell them once how to keep
  the character (see Keeping it).

## Stage 3. Every later picture and clip

- Choose things that take the files. In `get_details`, look for an input meant for a person,
  a character or reference pictures. Its label and help say what it is for and how many.
- Send the reference picture every time. Add the sheet when there is room, or when the whole
  body and the clothes matter more than the face. In one input: the reference first, the
  sheet next, an outfit after, a place last.
- Give each picture one job, and say what to leave behind: "the first picture gives her face,
  hair and skin; the second gives her clothes, not its grey ground or its three panels".
- **The sheet gives the look, not the pose.** In a clip, say so: "how she stands and moves
  comes from this shot". Left unsaid, the clip copies the sheet's stiff stance.
- In the prompt, point at the file and say only what is new:

> Adaeze, the woman in the first picture, exactly as she is, [doing what], [where]. [Light.]
> [Camera.]

- A name helps only when it is tied to its picture, as above. Then keep the same name every
  time. If a field's help says how a prompt names a file, use that name exactly, and only for
  a file you attached.
- For a clip, a still of the character as the first frame holds the face best: see
  `video-director`. To put the character into a clip the person already has, in place of who
  is in it, use the swap in the `oztend` guide.

## Stage 4. Outfits, looks and states

Never remake the face to change the clothes.

- **An outfit.** Agree it in words first, layer by layer. Make it from the reference, with a
  photo of the garment or a saved outfit's `file_id` beside it if the person has one. Then a
  sheet in it, as stage 2: one sheet per outfit. A flat garment sheet, a logo on clothes, or
  a garment photo tried on: use `merch-sheets`.
- **A look that changes the head** (a haircut, a beard, a scar, years older) is a new
  reference made from the old one. Keep both, and be clear which one a job uses.
- **A state** means one change made to the approved sheet: soaked by the rain, dusty from
  the road, a bandaged hand, worn out after a night shift. Make it with the editing tool that
  changes a picture as described (`find` with `kind` `tool`), on the sheet's `file_id`, and
  write it the way `fix-a-take` writes an edit: the change, where it is, and what stays.
  - **The change**, as what can be seen at the end: "her braids dark and heavy with rain, stuck
    to her neck; the green shirt soaked darker across the shoulders".
  - **What stays: the face list.** The shape of the face, the eyes and their shape, the brows,
    the nose, the mouth, the jaw, the skin tone, the age they look, the skin's texture. Then
    every piece of clothing, nothing redesigned; the three panels, the background, the light.
  - **One state a run.** Wet and hurt are two runs and two files. The clean sheet is kept as
    it is.
  - If a state touched the face or the clothes, go back to the clean sheet and make the list
    of what stays longer.
- An expression is not a new look. Ask for it in the picture that needs it.

## Stage 5. The things they carry

A thing that keeps coming back in their hands (a market basket, a phone with a cracked case,
a folded letter, a walking stick) is made once, alone.

> One woven basket, whole, filling about half the frame, upright and turned a little to the
> left. Palm leaf, darker and smooth where hands hold the rim. About as wide across as a
> forearm is long. On a plain mid-grey background, in soft, even light, the whole basket sharp.

- A picture model that works from words makes it. If the person has a photo of the real
  thing, send that instead and write only what changes: the plain ground and the light.
- Keep the whole thing sharp. A close, soft look makes it read as a toy.
- No brands. Words on it: short, exact, in quotes.
- If they carry it in most scenes, make it as a state of the sheet too: held the way the film
  needs it, in the same hand.
- A thing that already stands in a plate needs no picture of its own unless a hand picks it
  up. Then, in the clip, call it "the only [thing]", or take it out of the plate, or there
  may be two.
- A designed hero object, a vehicle or a machine: use `creature-design`.

## A set of poses

Stickers, reactions or a mascot's moods are a set, judged side by side. Every pose starts
from the approved base picture, one pose a run, with only the pose and the face changed in
the words. Keep the canvas shape, the size in the frame, the line under the feet and the
plain background the same in all of them. Choose poses that change the outline (arms wide,
a crouch, a jump, a turn away): a change of face alone is lost at sticker size. Compare the
set together; remake only the pose that drifts, from the base, never from another pose.

## Animals in the cast

A real kind of animal that comes back (the family goat, a guard dog, a hen and her chicks)
gets one photograph each, the way a wildlife photographer would take it, not a sheet.

- The whole animal, nose to tail, side-on and turned a little towards the camera, in a plain
  open place under an even, overcast sky. Every animal in the film gets the same place and the
  same light; only the animal changes.
- A handful of facts the model can check: horn shape and count, ear shape, coat pattern and on
  which side, tail length, markings.
- A real hide: uneven colour, dust, a healed nick in one ear.
- A young one is sized against its parent or the person.
- That photograph is the animal's reference picture from then on.
- An invented creature, or an animal turned into something else: use `creature-design`.

## Keeping it

- Remember which `file_id` is the reference, the sheet, each outfit, each state and each
  object for as long as this chat lasts. They are for the tools, never read out to the person.
- The files are in the person's Oztend library. To keep the character for other chats and
  for Oztend's studios, call `ask_to_save` with `kind` `character`, the name, and the
  reference picture first. Add other pictures that show them alone in one view. Leave sheets
  out: they hold several views in one picture.
- That saves nothing. Give the person the link: they confirm the pictures are theirs to use
  and save the character on Oztend themselves.
- It is saved as a draft. The person finishes it on Oztend, where its own pictures are made
  at their own price. Say so once, plainly, before they open the link. It is ready when
  `get_my_context` says so. On its page there the person can then make more of them, such as
  a Turnaround, Expressions, In an outfit or An object.
- In a new chat, call `get_my_context` first. If the character isn't there, `list_library`
  with `kind` `image` shows the newest pictures with previews. Files carry no names, so show
  the likely ones and let the person point.
- Ready material is in the Academy at https://oztend.com/academy: live-action cast sheets
  filled in from first face to turnaround, drama cast and wardrobe by role, wardrobe and
  colour by role, and nine drawn looks for drawn sheets.

## When something is off

Change one thing, say what you changed, and quote again. A changed job is a new quote and a
new yes.

| What the person sees | What to change |
|---|---|
| The face differs from picture to picture | Check the reference went in, in the input meant for it. Take the face words out. Choose something with an input for a person or for references. |
| The face came out lighter, slimmer or with other features | Send the reference again. Take out beauty words. Name skin tone and hair plainly. Never pass it on as a style. |
| The clothes keep changing | Send the sheet or the outfit picture too. Name the outfit once, layer by layer, in the same words each time. |
| Sleeves vanish in the back view | Name each layer. Say where each sleeve runs, whole, in each full-body view. |
| A wet, hurt or dusty look shows in every clip | It is in the base. Use the clean sheet; the state is its own file. |
| A state changed the face or the clothes | Start again from the clean sheet with the face list and every piece of clothing in what stays. |
| A scar or mole has gone, or moved sides | Give its side and place, and say it again at the end of the prompt. |
| Every picture has the same odd shadow or colour cast | The reference carries light. Remake stage 1 flat, then the sheet. |
| The sheet came out grey on grey | Ask for full natural colour; name each garment's colour. |
| Harsh, crunchy pores | Say skin texture once only. |
| A photo character came out drawn | Call them photographs. Take out "reference sheet" and "concept art". |
| The sheet shows three different people | Make each view alone, from the reference. |
| The front view shows a face | Say the head is left out, with the neckline words. Still there: send the sheet after the reference, and say the face comes from the first picture only. |
| A stump, a cut or a blur at the neck | An empty hollow for a collar, a flat level edge for an open neckline; no skin, nothing faded. |
| The back view's skin came out darker | The skin the same tone and depth in every view, said once in the prompt. |
| They look older, younger or too polished | Give the age range, ask for natural skin texture, take out beauty words. |
| The back view invents a print or a tattoo | Say what is there: "a plain back, nothing printed". |
| Writing or labels on the sheet | Ask for a clean, unmarked background. A what-to-avoid field only if `get_details` lists one. |
| A drawn style shifts | Put the medium sentence back, word for word. Send a picture in that style too. |
| The clip copies the sheet's stiff stance | Say the sheet gives the look only; the pose comes from the shot. |
| Two characters blend into each other | One reference each. Say who is on which side. If they still blend, make each alone and place them after. |
| An object looks like a toy | The whole object sharp; its size against a body. |
| An object appears twice in a clip | "The only [thing]", or take it out of the plate. |
| The face slips during a clip | Start the clip from a still of the character. See `video-director` and `stop-the-morph`. |
| The job is refused for what it shows | Say so plainly. Don't reword it. |

## Never

- Never describe a face in words when its picture can be sent.
- Never lighten, slim or reshape a face, in any picture or any fix.
- Never put a state into the clean base.
- Never put three readable faces on a photograph sheet: one face, in the close view.
- Never remake the reference to fix one picture. Fix that picture.
- Never say from memory what a model takes. `get_details` says, each time.
- Never use a photo of someone who hasn't agreed.
- Never tell the person a character is saved on Oztend when it is a file in their library,
  or ready when it is still a draft.
- Never carry on from a reference the person hasn't agreed to.
