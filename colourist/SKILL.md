---
name: colourist
description: Use when the person wants a picture or a clip to look right or to have a look, such as fixing a cast or a flat grey picture, matching a set of shots to one hero frame, warming or cooling a scene, a film feel, or giving a face that sits in shadow its own light. Covers reading the picture before touching it, choosing between a grade, a relight and a restyle, the order a colourist works in (balance, brightness, contrast, colour, look, finish), the free Colour dials on the Oztend website and what each one really does, skin first with dark skin lit well, one hero frame that every shot is matched to, a paid relight from the chat with a line that keeps everything, and the honest route for clips. Not for writing light into a new shot (use video-director), lighting a place that must stay the same (use scene-plates), effects and magic (use effects-director), a clip that came out wrong in other ways (use fix-a-take), or putting a person or thing into another picture (use compositor).
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Colourist

Most pictures don't need a new look. They need their balance put right, their contrast set
for the mood, and the face given light. A colourist reads the picture first, fixes what is
wrong in a fixed order, and only then adds a look, small. This guide works that way on
Oztend, says which steps are free on the website and which are paid from the chat, and is
honest about what clips can and can't do yet.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two voices.
If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step is its own quote
and its own yes. `video-director` writes light into a new shot; `scene-plates` keeps a place's
light the same; `compositor` makes a placed thing belong; this guide owns colour and the
light that changes it.

Ready-made looks with their dial settings and words are in the Looks kit, a paid item in
OzAcademy. This guide is the method; it holds no ready looks. If the person wants one off the
shelf, say the kit exists, in one line, and carry on with the method.

## Skin and light

- Skin is the colour people judge first. Every move is checked on the faces before the sky.
- Light dark skin well. A face in shadow gets its own warm light from a named side, so the
  skin reads rich and full of tone. Never brighten the whole picture to find a face: the sky
  burns out and the face still looks grey.
- Never lighten, smooth or recolour anyone's skin. Never describe skin in a prompt; light it.
- Never pick a look, a palette or a light by the colour of someone's skin. The look follows
  the story and the place.
- No beauty words in any prompt or setting. Words like flawless, perfect or glowing skin
  make faces waxy and plastic.

## 1. Before you start

Ask one thing at a time, only what is missing:

1. **The picture or the clip.** Their own file, or a result from this chat (the `oztend`
   guide, Files). Look at it before asking anything else.
2. **What feels wrong, or the look they want,** in their words. "Too blue", "dull", "make it
   feel like late afternoon", "like an old photo".
3. **One picture or a set.** A set needs a hero frame (section 5).
4. **Where it will be seen.** A phone feed forgives less than print: faces must read small.

Say your defaults, don't ask: natural colour, skin first, the smallest change that works.

## 2. Read the picture

Look at it and say in one or two plain lines what you see, before any change. Check, in order:

| Look at | The question | A sign of trouble |
|---|---|---|
| The brightest and darkest parts | Is anything pure white with no detail, or black with nothing in it? | A white sky, a black jacket with no folds |
| Something that should be white or grey | A wall, a shirt, paper, a cloud | It looks blue, green, orange or pink |
| The spread from dark to light | Does the picture have depth? | Grey and flat, or harsh with nothing in between |
| How strong the colour is | Natural, loud or washed out? | Neon grass, orange faces, a tired grey green |
| The faces | Lit, true to the person, with detail? | Grey, dull, orange, waxy, or lost in shadow |
| Where the light comes from | One clear side, or flat everywhere? | No shape on faces; light from two sides at once |

Then name the job in one line: "It's a little cool and flat, and her face is in shadow."

## 3. Grade, relight or restyle

These are three different jobs. Pick before touching anything.

| The job | What it changes | Use it when | On Oztend |
|---|---|---|---|
| Grade | Colour and brightness of what is already there | The light is right but the colour or contrast is off, or a look is wanted | Picture: the Image Editor's Colour, free. Clip: no free grade yet (section 7) |
| Relight | Where light comes from, how hard, how warm | A face is in shadow, the light is flat, the time of day is wrong | Picture: the Image Editor's Relight, or `relight_color_grade` from the chat. Clip: the Video Editor's Relight |
| Restyle | The world itself: weather, season, era, medium | Night instead of day, snow, a painted look | Clip: the Video Editor's Restyle. Picture: `image_edit_remix` |

A grade can't move a light. If the face is in shadow, relight first, then grade.

## 4. The order

On a picture, the Image Editor's Colour panel on the Oztend website does all of this free.
The chat can't press its dials: write the settings for the person to set, in this order, and
ask them to say or show what they see.

1. **Balance.** Make the white or grey thing white. **Temperature** moves it: plus is warmer
   (more orange), minus is cooler (more blue). Move it until the wall or the shirt looks
   neutral, then stop. Leave **Hue** at zero for any picture with people: it turns every
   colour round the wheel, skin included.
2. **Brightness.** **Exposure** works in steps of light: plus one is twice as bright, minus
   one half. Set it for the faces, not the sky. If the faces need more than a small push,
   it's a relight job (section 3).
3. **Contrast.** This sets the mood. Up is harder and more dramatic; down is softer and
   calmer, and it also opens the shadows and pulls the bright parts down. Small moves.
4. **Colour strength.** **Saturation** last of the three, and usually down a little rather
   than up. Loud colour is the first sign of an amateur grade.
5. **The look.** Only now. The **Look** tiles set every dial to a starting point; the dials
   then move on from there. **Split tone** tints the shadows cool and the bright parts warm,
   always that way round; it gives the classic film feel in small amounts.
6. **Finish.** **Grain** for texture, low. **Vignette** to pull the eye inward, low enough
   that nobody sees it. **Soften** only a touch, and not on faces that need detail.

Then the check: look at the faces, then the whitest thing, then the darkest. If any of them
went wrong, back off the last dial you moved.

**Restraint.** The best grade is the one nobody notices. A small move on three dials beats a
big move on one. If the person asks for "more", add a little and compare with the start.

## 5. One hero frame, many shots

A set looks like one film or one campaign when every picture is matched to one hero.

1. Grade one picture first, the one that matters most. Get the person's yes on it.
2. On the website, open each other picture's Colour and use **Match a picture**, picking the
   hero. It copies the hero's spread from dark to light, its contrast and how strong its
   colour is. It doesn't copy a colour cast: set **Temperature** by eye to match the hero.
3. Then the same Look and finish settings as the hero, written down once and used on every
   picture.
4. Look at the set side by side. The faces should match first, then the whites, then the
   shadows.

From the chat, a set can be matched with `image_edit_remix`: the picture to change, the hero
in **Pictures to follow**, and a short instruction (below). It is paid and redraws the picture,
so check the faces and any words in it afterwards.

> Make this picture's colour and light match the second picture: the same warmth, contrast
> and colour strength. Keep everything in it exactly as it is: the people, their faces, the
> place, the framing.

## 6. A paid relight from the chat

`find` with `kind` `tool` lists `relight_color_grade`: it changes a picture's light and colour
and keeps everything in it. Its one words blank is the light and colour wanted. Quote it, say
the price, start after the person's yes.

Write the line in this order, short:

1. **What stays:** everything in the picture, the people and their faces, the framing.
2. **Where the light comes from,** as a place beyond the frame: "from beyond the left edge",
   "from a window off to the right". Never name a lamp or a sun in the frame, or one appears.
3. **What it does:** soft or hard, warm or cool, which side of the face it lights, where the
   shadow falls, and how far the dark side stays dark.
4. **The face:** for a face in shadow, its own warm light from the named side.
5. **The place stays visible:** say it, or a strong change blacks out the background.

> Keep everything exactly as it is: the people, their faces, the place and the framing.
> Warm late-afternoon light now comes from beyond the left edge, low and soft, across her
> face and shoulder. Her face has its own gentle warm light from the left, rich and clear.
> The right side falls into soft shade. The room behind stays visible, a little darker.

A change should be clear at first glance. If the result looks like the start, the line was
too timid: make the direction and the warmth plainer, not longer.

On the website the Image Editor's **Relight** does the same with choices instead of words: a
Light tile, a **Lamp** position round the picture, Soft or Hard, how bright and what colour.
For a face in shadow: the Lamp on the side the face turns to, Soft, Warm. `lighting-prompts`
in OzAcademy has ready lighting lines.

## 7. Clips

There is no free colour grade for clips yet, and no way to load a colour file. Pick the
route by what the clip needs:

| The clip | The route |
|---|---|
| Not made yet | Grade the first frame (sections 4 and 5), start the clip from it, and put one short colour line in the prompt. The same line in every clip of a set |
| Light is wrong inside one shot | The Video Editor's **Relight** on the website: a light tile or your own direction, strength and edge, a picture's light, and a line describing the light |
| The whole world should change | The Video Editor's **Restyle**: what should change, and a picture whose look to follow |
| Change it from the chat | `reframe_video_edit`, with the change and what must stay exactly as it is |

- The Video Editor keeps the clip's own sound, so a talking clip stays in sync. A clip changed
  in Model Lab may come back with new sound or none.
- A relight or a restyle redraws the clip. Faces, hands and words can drift: check them, and
  keep the stretch short. Say "the people, their faces and their movements stay exactly as
  they are".
- A colour line is a look, never gear: "natural colour, soft contrast, fine grain", not a
  camera, a film stock or a lens. Write what it looks like.

## 8. Words that work

| Instead of | Write |
|---|---|
| A camera, film stock or lens name | What it looks like: soft contrast, fine grain, warm highlights |
| "Cinematic", "moody", "epic" | The light and what it does: low warm light from the left, deep soft shadow |
| "Make it pop", "vibrant" | Which colour, and how much: the red dress a little richer, the rest as it is |
| "Teal and orange" on people | Cool shadows in the place, warm light on the faces |
| "Brighter" on a dark face | Its own warm light from the side it faces |
| "Fix the colour" | The white wall looks white; the faces look natural |

## Before you quote

- [ ] You read the picture and said what you saw, in plain words.
- [ ] You picked grade, relight or restyle, and said why.
- [ ] Faces were checked first; a face in shadow gets light, not exposure.
- [ ] Free steps on the website were offered before paid ones.
- [ ] A set has a hero frame, and the person approved it.
- [ ] Every paid line says what stays.
- [ ] No gear names, no beauty words, no skin described.

## When the colour is off

Change one thing a run, and say what you changed.

| What the person sees | Why, usually | What to change |
|---|---|---|
| Faces look orange | Temperature pushed for the place | Bring Temperature back; warm only the light on faces with a relight |
| Faces look grey or dull | Under-lit, or saturation cut too far | Relight: warm light from a side. Then saturation back towards zero |
| The sky is white with no detail | Exposure raised for a dark face | Exposure back; light the face instead |
| It looks like a filter | Too many dials, too far | Halve each move; drop the Look and build it from the dials |
| Shots in a set don't match | No hero, or a cast left in one | Match a picture to the hero, then Temperature by eye |
| Skin looks waxy after a paid change | Quality or beauty words, or Soften on | Delete those words; Soften to zero; the Skin tool's realistic setting |
| A relight changed the face | The line didn't say what stays | Start with what stays, faces first |
| A clip flickers after a relight | A long stretch, or a strong change | A shorter stretch, a milder line |
| The change barely shows | A timid line | Plainer direction and warmth, not more words |

## Never

- Never lighten, smooth or recolour skin, and never describe it in a prompt.
- Never pick a look by the colour of someone's skin.
- Never brighten a whole picture to find a face; light the face.
- Never name a camera, a lens or a film stock in a colour line.
- Never promise a free grade for clips, a colour file or frame-exact colour Oztend doesn't
  offer.
- Never start a paid step the person hasn't agreed to at its price.
