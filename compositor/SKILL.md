---
name: compositor
description: Use when the person wants to put a person, a product or a thing into another picture or clip and have it look like it was really there, such as a founder into an office, a product onto a market table, a family into a festival scene, or an actor onto a made place. Covers reading the place first (its light, its camera height, its sharpness and air), getting the subject shot or turned to match, the routes on Oztend (one edit that places and lights it, layers on the website for control, and the routes for clips), the twelve checks that sell a shot, clean removal, and fixing one frame then carrying the fix. Not for making the place itself (use scene-plates), making or keeping a character (use character-lock), magic and effects (use effects-director), colour and grading alone (use colourist), or keeping counts and shapes the same in a clip (use stop-the-morph).
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Compositor

A placed thing looks pasted on when it disagrees with its place: light from the wrong side,
the wrong warmth, edges too clean, no shadow under it, the wrong size or the wrong camera
height. People can't say what is wrong, but they feel it. This guide reads the place first,
makes the subject agree with it, picks the Oztend route, and runs twelve checks before the
person sees the result.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two voices.
If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step is its own quote
and its own yes. `scene-plates` makes the place; `character-lock` makes and keeps the person;
`colourist` owns the final grade; this guide makes the two belong together.

## Keep it honest

- A real person is placed only from their own photo, or with their yes. The placing tool asks
  the person's promise that they may use the face: ask it as the `oztend` guide says.
- Never make a picture that passes for a real event, or puts a real person somewhere to fool
  anyone. A made scene is fine; a fake news photo is not.
- Never describe the person's or the product's picture in words. Send the picture and point
  at it. Say only where it goes and what changes.
- Light dark skin well: a person placed into a darker place gets their own warm light from
  the place's side, never a lighter skin.

## 1. Before you start

Ask one thing at a time, only what is missing:

1. **The place.** Their own photo, a result from this chat, or one to make (`scene-plates`).
2. **The subject.** A person, a product, an animal, an object. Their photo, or a character
   they have saved (`get_my_context`).
3. **Where it goes and what it does,** in their words.
4. **A picture or a clip.** A clip almost always starts from a finished picture (section 6).

## 2. Read the place first

Look at the place picture and write a short note before anything else. Every later line uses
it.

| Read | How to tell | Write it as |
|---|---|---|
| The main light's side | Which side of things is bright; which way shadows fall | "Light from the left; shadows fall right" |
| Hard or soft | Shadows with crisp edges, or soft and fading | "Hard sun" / "soft window light" |
| Warm or cool | The colour of the light on a white or grey thing | "Warm" / "cool blue evening" |
| Camera height | Where the horizon or the far wall's floor line sits | "Eye level" / "low, looking up" / "high, looking down" |
| Near or far feel | Do near things look stretched and far things tiny? | "Wide from close" / "natural" / "long from far off" |
| Sharpness and grain | Fine detail, soft focus, noise | "Sharp near, soft behind, fine grain" |
| Air | Haze, dust, mist, smoke, rain | "Light dust haze in the distance" |
| Size cues | Doors, chairs, tables, people | "The door is about two metres; the counter waist high" |

## 3. Make the subject agree

A good composite starts with a subject that already almost fits.

- **Angle and height.** The subject is seen from the same height as the place. In a picture
  shot from eye level, the horizon crosses a standing adult around the eyes. A subject shot
  from above won't stand on a floor seen from the side.
- **Turn it if needed.** On the website, the Image Editor's **Angles** shows the subject from
  another side, height or distance. In Model Lab, Qwen Image Edit 2511 Multiple Angles does
  the same with settings. Both are paid.
- **Light it from the place's side,** or flat. A character reference is lit flat on purpose,
  so the place's light can fall on it. A subject lit hard from the other side is the hardest
  thing to fix: the editor's layers can't flip a picture, so pick or make one lit from the
  right side.
- **Sharpness.** Never sharper than the place at the same distance. A crisp cut-out in a soft
  photo is the first thing people notice.

## 4. Routes for a picture

| The job | Route | Why |
|---|---|---|
| A person into a scene, most jobs | `character_placement_recast` from the chat | One paid run places, lights and shadows them |
| A product, an object, or several things | `image_edit_remix` with the place and the subject in **Pictures to follow**, or a Model Lab picture model that takes several pictures | The model redraws the whole scene with the subject in it |
| Exact control over size, place and edges | Layers in the Image Editor on the website (section 5) | Quick to adjust; you decide every step |
| A new picture built round the subject | A picture model with references (`find` with `kind` `model`) | The place is made to fit the subject |

**The placing line.** Whatever the route, write it in this order, short:

1. **Who goes where,** by picture and landmark: "the person from the first picture stands
   behind the counter in the second picture, left of centre".
2. **What they do and which way they face.**
3. **Weight and contact:** feet on the floor, a hand resting on the table, the cushion pressed.
4. **In front of them:** what passes before them, a chair back, a doorframe, a stall's edge.
5. **Light:** from the place's note, the same side, hardness and warmth.
6. **Shadow:** on the floor beside them, falling the way the place's shadows fall.
7. **Focus and grain:** the same as the place at that distance.
8. **What stays:** everything else in the place exactly as it is.

> The person from the first picture sits on the bench in the second picture, right of
> centre, leaning forward with both hands round a cup, facing the stall on the left. Her
> weight sits in the bench; the table edge hides her below the waist. The low evening sun
> lights her from the left, warm and hard, the same as the stalls, and her shadow falls to
> the right across the ground. She is as sharp as the bench, with the same fine grain.
> Everything else in the place stays exactly as it is.

More than one person: place one, let the person see it, then place the next into that
result. Each is its own quote.

## 5. Layers on the website

The Image Editor gives control a single edit can't. Its paid tools work on the whole picture
put together, and its Colour is free.

1. **Cut the subject out.** Open the subject's picture and use **Remove background**. Save it.
2. **Start from the place.** Open the place picture. Add a layer **From your files**: the
   cut-out.
3. **Place and size it.** Drag it into place; size it from its corner. Size it against
   something beside it: a door, a chair, a person already there.
4. **Sit the edge.** The layer's **Edge size** grows or shrinks the edge, **Soft** blurs it,
   **Feather** fades it inward. A little of each, until no bright or dark line shows round
   the hair and shoulders. **Opacity** for glass or smoke only.
5. **The contact shadow.** **Mark and change**: brush under the feet or the product with
   Replace, and say what goes there: "a soft shadow on the ground under her feet, falling to
   the right". Paid.
6. **One light over everything.** **Relight**: the **Lamp** on the place's light side, Soft or
   Hard to match, the place's warmth. Paid. It lights the place and the subject together, so
   they agree.
7. **One grade over everything.** **Colour**, free: the same Temperature, contrast and grain
   across the whole picture. To match another picture of the set, **Match a picture**
   (`colourist`).
8. **Bigger room.** **Expand** grows the picture past its edges if the subject needs space.

## 6. Routes for a clip

| The job | Route |
|---|---|
| A person or product in a made place, moving | Make the composite picture first (sections 4 and 5), then start the clip from it. `video-director` writes the shot |
| Swap who is in a clip the person has | Ditto Studio's Swap (`naijitsu`, while it is listed) or `character_recast_swap`, with the new person's picture |
| An actor's clip that needs the place's light | The Video Editor's **Relight** on the website, with the place picture as **Light from a picture** |
| A rough composite made elsewhere | Model Lab's LTX 2.5 - Compositing blends it into one clean shot and keeps its timing and sound |
| A clip filmed on a green screen | Model Lab's Bria - Green-Screen Clean-Up takes the green spill off the person |
| Something to take out or change in a part of a clip | The Video Editor's **Brush edit**: paint over what should change |

- Clips changed in the Video Editor keep their own sound; a talking clip stays in sync.
- Oztend has no tool that cuts a person out of a moving clip without a green screen, and no
  frame-by-frame mask. Plan round it: start from a composite picture instead.
- Camera movement in a composite clip should come from the clip's model, never from sliding a
  picture across a picture: the near and far parts must move at different speeds.

## 7. The twelve checks

Run these on every result before showing it, and say which failed.

| # | Check | Passes when |
|---|---|---|
| 1 | Light side and hardness | The subject's bright side and shadow edges match the place's |
| 2 | Warmth and bounce | It has the place's warmth, and picks up colour from what is near (a red wall, green grass) |
| 3 | Darkest and brightest | Its blacks are no deeper and its whites no brighter than the place's |
| 4 | Edges | No halo, no hard cut line; hair edges are soft and the place's light wraps round them |
| 5 | Sharpness and grain | The same as the place at that distance |
| 6 | Camera height | The horizon crosses people at the same height as others in the place |
| 7 | Contact | A shadow where it touches; a reflection on a shiny floor or table |
| 8 | Size | Right against a door, a chair, a person |
| 9 | Air | Far subjects sit in the same haze or dust as the place |
| 10 | Movement | In a clip: the same blur, shake and drift as the place |
| 11 | Spill | No green or blue fringe on a cut-out; the place's colour is on the edges |
| 12 | One grade | One colour finish over the whole picture, applied last |

## 8. Taking things out

- Remove the shadow and the reflection with the thing. A shadow with no owner is the giveaway.
- Fill with what was behind it, matching its pattern, light and grain: "the tiled floor
  continues where the bag was".
- On a picture, **Mark and change** with Erase over the thing and its shadow. In a clip, the
  Video Editor's **Brush edit**.

## 9. Fix one frame, carry the fix

For a clip, get one frame right as a picture first: the composite, the light, the grade.
Start the clip from that frame, and use the same placing line and colour line for every clip
of the set. If something drifts, go back to the approved frame, not the last clip.

## Before you quote

- [ ] The place note is written: light side, hardness, warmth, height, sharpness, air, size.
- [ ] The subject is seen from the same height, lit from the same side or flat.
- [ ] The placing line has weight, contact, shadow, light and what stays.
- [ ] A real person's face has their promise.
- [ ] Free steps on the website are offered before paid ones.

## When it looks pasted on

Change one thing a run, and say what you changed.

| What the person sees | Why, usually | What to change |
|---|---|---|
| It floats | No contact shadow, or the feet don't touch | Weight and contact in the line; Mark and change for the shadow |
| A bright line round the hair | The cut-out's old background | Edge size in a little, then Soft and Feather |
| It looks stuck on, too crisp | Sharper than the place | "As sharp as the bench, the same grain"; Soft on the layer edge |
| Light from two sides | The subject's own light kept | Relight over everything from the place's side |
| Too big or too small | No size cue named | Size it against a door, a chair, a person |
| Seen from below on a level floor | The subject's camera height | Angles to eye level before placing |
| The face changed | The line described the face | Point at the picture; say only where and what changes |
| A dark face goes grey in a dark place | Under-lit | Its own warm light from the place's side |
| The place changed too | No "what stays" | End with "everything else stays exactly as it is" |

## Never

- Never place a real person without their own photo or their yes.
- Never make a composite pass for a real event or fool anyone about where someone was.
- Never describe a person's or product's picture in words. Point at it.
- Never leave a removed thing's shadow or reflection behind.
- Never promise a moving cut-out, a frame-by-frame mask or a flip Oztend doesn't offer.
- Never start a paid step the person hasn't agreed to at its price.
