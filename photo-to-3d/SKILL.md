---
name: photo-to-3d
description: Use when the person wants a 3D model of one object from a photo, several photos, a picture made first or words, such as a product for a shop page or an iPhone AR view, a game prop or character, a mascot that walks, a figurine to print, or a raised badge, coin, plaque or pet medallion. Covers what the model is for and the detail, surface and file that follow, the photo and how to clean one up, making and checking missing sides, choosing a 3D model by job from the live list, setting it, a cheap draft before the keeper, rigging and ready-made animations, printing and reliefs, checking the result, the fix order and handing it over with what was guessed. Not for a scene or a room with several things in it (use scene-staging or interior-concept-director), new views of a place (use scene-plates), designing a creature before it becomes a model (use creature-design), a grey blockout to follow in a clip (use previs-to-prompt), changing a 3D file the person already has, or a real person's face without their yes.
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Photo to 3D

A photo-to-3D model is only as good as its photo and its settings. The same stool needs a light
model for a phone game, a moderate one for a shop page, a dense bare one for a printer, and a
different file for each. This guide takes one object from a photo to a 3D file that suits its
job, checks it, and hands it over with the truth about what was guessed.

The `oztend` guide's rules hold here: the money rule, files, refusals, the two voices. If it
isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step is its own quote and its
own yes. Other guides own their part: `product-shoot` makes a clean product picture,
`creature-design` designs a creature before it becomes a model, `character-lock` keeps a
character the same in pictures and clips, `scene-plates` makes new views of a place, and
`previs-to-prompt` turns a 3D blockout into a clip.

## What Oztend's 3D does, and doesn't

- **Does:** one object a run, from a picture, several pictures of the same thing, or words.
  Every file the job makes is kept. The person turns the model in the viewer on Oztend (Model
  Lab, 3D Models, or their Assets) and downloads it.
- **Doesn't:** a scene of several objects; open a 3D file the person brings; change a model
  that is already made (lower its detail, repaint it, add a skeleton); save a picture of the
  model from a chosen angle (a screenshot of the viewer works). A wrong model is made again
  with better settings. Say this plainly when it matters, before any quote.

## 1. Ask only what is missing

One question at a time, each with the default said out loud.

- **Which object?** One object a model. Several in the photo: which one, or one model each,
  each its own quote.
- **What is it for?** Default: a 3D viewer on a web or shop page. The use decides everything
  after this.
- **Photos of how many sides?** Default: the one photo, and the back will be guessed.
- **A character: should it move?** Default: no.
- **Its real size,** if it will be printed, placed in AR, or put in a game.

## 2. The use sets the job

| What it is for | Detail to aim for (polygons) | Surface | File |
|---|---|---|---|
| A viewer on a web or shop page (the default) | 30,000 to 50,000 | Realistic materials | GLB |
| An iPhone or iPad AR view | 30,000 to 50,000 | Realistic materials, the photo's light taken out | USDZ |
| A phone game prop | 2,000 to 8,000 | Painted, no realistic materials | GLB |
| A game hero or a character | 10,000 to 30,000 | Realistic materials | GLB or FBX |
| Close-up renders, room pictures | 100,000 to 500,000 | Realistic materials; quads if someone will edit it | FBX or GLB |
| A 3D print | 200,000 and up | Shape only | STL |
| A raised picture to print | A relief model | Shape | STL |

More detail and bigger textures make a heavier file. A phone or a web page wants the light end.

## 3. The photo

A good photo: one object; a plain background; the object filling at least half the frame; all
of it in view; sharp; soft, even light; a three-quarter view from a little above; no hands,
stand or packaging that isn't part of it; as little shine as possible. If this app can see
pictures, look; if not, ask the person what the photo shows.

- **Busy background, a hand, other things in it:** cut the object out first. `find` with kind
  `tool` and "cut the subject out"; plain white behind it. A paid step: quote it.
- **A bad angle or hard light, and no new photo:** a clean picture of the same object from a
  picture model that takes a photo. Send the photo and ask for that object alone on plain white,
  whole, three-quarter from a little above, in soft even light. Point at the photo; never
  describe the object's look in words. Lay the result beside the photo: same parts, colours and
  writing. For a real product, say a made picture can drift from the real thing.
- **Cut off, blurred or tiny in the frame:** ask for a better photo. The model will guess the
  missing parts.
- **Shine and reflections:** shoot in shade, or turn the object until the glare moves off it.
  Light-removal settings help with shadows, not with a white patch of glare.

## 4. More sides

- **Real photos of the real object beat everything.** Same distance, height and light for each;
  turn the object, not the light.
- **A made-up thing with missing sides:** make each view with a model that moves the camera round
  a subject (`find` with "multiple angles"), one view a run, on plain white or grey, in even
  light with no shadow. Each view is a quote.
- **Check every view against the first:** count the parts; the same features on the same sides
  (a pocket, a handle, a mark). Drop a view that adds or loses anything.
- **Never make up the back of a real product someone will buy.** Ask for a photo. If they go
  ahead without one, the hand-over says the back was guessed.
- **Which models take several pictures:** read `get_details`. The Views and Multi-Image models
  take them; so do Rodin 2.5's Picture box and Hunyuan3D 3.1 Pro's named view boxes. Keep the
  order a field's help gives.

## 5. Choose the model

`find` with kind `model`, makes `3d`, and the job in plain words; then `get_details` for each
model you might use. Never choose a model or a range from memory: the list changes. Go down
these questions and stop at the first that decides it.

1. **Several views?** A model that takes them (section 4).
2. **A file only some give?** USDZ or STL: a model whose File type lists it (Rodin 2.5 and
   Hitem3D 3.0 today). A raised picture: Meshy Relief, which gives a print file with each relief.
3. **Must it move?** The Meshy family (Rig as a character, Animate).
4. **Light for a game?** A model whose Polygon count goes low enough: Meshy T2 or T2.5, Tripo P2,
   or Rodin 2.5 Fast's Mesh quality. Hunyuan3D 3.1 Pro and Hitem3D 3.0 start too high for this.
5. **The finest detail?** Hitem3D 3.0. Its Master quality costs much more: say so with the quote.
6. **Only words?** A Text to 3D model. Better: make a picture first, check it, then use it.

Otherwise for a product or a prop: Hunyuan3D 3.1 Pro - Image to 3D, Meshy 7.1 - Image to 3D or
Tripo H3.1 - Image to 3D. Not sure the photo will work: draft first on a quick model (Rodin 2.5
Fast at its lowest Tier, or Hunyuan3D 3.1 Rapid), then make the keeper.

## 6. Set it

Every value inside the range `get_details` gives; offer choices by their names.

- **Detail:** Polygon count, or Mesh quality on Rodin, to the use's budget (section 2). Left
  empty, the model chooses, often far more than a phone wants.
- **Mesh:** Triangles keep fine detail. Quads only for someone who will edit it.
- **Surface:** Textured, or Shape only for a print or for painting later. Realistic materials
  when it will be lit live (web, AR, games); off for a print.
- **The photo's light:** Remove baked lighting, or Lighting removal, where the model has it.
- **Symmetric things** (bottles, chairs, most products): Symmetry On where it is offered.
- **Size:** Character height, Real-world size or Size limit, when size matters.
- **Facing,** where offered, so it faces the right way in the file.
- **File type** for the destination.
- **Repeat number:** the same number and settings give the same result again, so one change at a
  time can be judged.
- **Words** (a Text to 3D box, a Texture description): one object, its shape, its parts, its
  material, and "a single object, no background". On a picture model, the picture carries the
  look; words add only what the picture lacks.

## 7. Quote, yes, start

- Say in one line what it is and the quote's price: "A 3D model of your stool for your shop
  page, about 40,000 polygons, as a GLB: [credits from the quote] credits. Shall I start?"
- A draft and the keeper are two quotes. A changed setting is a new quote.
- 3D takes longer than a picture. `check_jobs` until it is done; the person can do other things
  meanwhile.

## 8. Characters that move

- **The picture:** standing straight, arms a little away from the body, legs a little apart, the
  whole figure, front or three-quarter, on a plain background.
- **The settings:** Rig as a character, Character height in metres, Pose A or T. For a move,
  Animate and one Animation: offer a few by their names from `get_details`, matched to what the
  person wants (a wave, a walk, a dance, a jump).
- **What comes back:** Rigged, Walking and Running versions, and Animated when an animation was
  chosen. Each is a tab in the viewer and a file.
- **What rigs well:** clear arms and legs. **What rigs badly:** long flowing robes or dresses,
  capes, big tails, four legs, things that aren't bodies. Say so before the quote; offer a
  rigged version in a shorter garment, or the model with no rig.
- **A plainly harmless thing stopped by the Safety check:** tell the person. The setting can be
  turned off with their yes, for a harmless thing only.

## 9. Things to print

- **A figure or an object:** Shape only, a high Polygon count, File type STL. Check thin parts
  (fingers, a spear, a tail), a flat base and nothing floating loose. The print shop has the last
  word on how thin a part can be.
- **A raised picture** (a badge, a seal, a coin, a pet medallion, a logo plaque, a wrap for a
  round mug): Meshy Relief. Size in millimetres along the long side; Depth Shallow for fine
  lines, Deep for faces and pets; Carving Raised or Carved in; Bend for a round surface; Base
  thickness. The picture: one subject, plain background, bold shapes. Fine lines and small
  writing disappear.

## 10. Check it

- `check_jobs` gives the files. `get_file` gives each file's `size_bytes`: tell the person the
  file size in plain words, and whether it suits a phone or a web page.
- Ask the person to turn it all the way round in the viewer: the back, the underside, the label,
  the legs. If this app can see pictures, look at the preview picture too; the viewer has the
  last word.
- The questions: does it read as the object at the size it will be seen? Do the sides match
  where they should? Does anything float, melt together or cut through? Is the paint free of
  shadows and shine?

## When something is off

Change one thing, say what changed, and quote again. Fix the detail first, then the paint, then
the shape. Try one other model, then stop: two models wrong on the shape means the photo is the
problem.

| What the person sees | What to change |
|---|---|
| Too heavy for the page or the phone | A lower Polygon count or Mesh quality; no Detail pack; a smaller texture |
| Faceted or lumpy | More detail; Rebuild the mesh where offered |
| Shadows or glare painted on | The light-removal setting; a softer-lit photo |
| Wrong colours | Texture picture or Texture description where offered; a truer photo |
| Blurry label or print | A higher texture quality; a closer, sharper photo |
| The back is wrong | A real photo of the back in a view box; a model that takes views |
| Parts missing or melted together | The whole object in view, plain background; one other model |
| Bits of background built in | Cut the object out first |
| The sides don't match | Symmetry On |
| Faces the wrong way, or the wrong size | Facing; Real-world size, Size limit or Character height |
| The rig bends in the wrong places | Pose A or T; arms away from the body; a plainer garment |
| A relief came back empty | Turn off No base plate, or lower Background cut |
| The job is refused for what it shows | Say so plainly. Don't reword it to get past the refusal |

## Hand it over

Say, in plain words:

1. Which model made it, and the settings that matter.
2. The detail and the mesh.
3. The file, and what opens it.
4. Its real size, if one was set.
5. Rigged or not, and its versions.
6. What was guessed: the back, the underside, a hidden side.
7. The file size.

Then one next step that fits the use: "open the USDZ from Files on an iPhone and place it on a
table", "send the STL to the print shop", "put the GLB in your shop's 3D viewer".

The model stays in the person's Oztend library. There is no saved kind for 3D models, so never
`ask_to_save` one. For a real product, suggest the shop page says the 3D view was made from
photos.

## Never

- Never start a job without the person's yes to its quoted price.
- Never choose a model, a range or a file type from memory: read `get_details`.
- Never guess a side of a real product without saying so.
- Never describe a reference picture in words when the file can be sent: point at it.
- Never promise a scene, a change to an existing model, or a file the form doesn't list.
- Never model a real person without their yes, or a character, mascot or logo the person has no
  right to use.
- Never turn off the Safety check except for a plainly harmless thing, with the person's yes.
- Never reword a refused job to get past the refusal.
