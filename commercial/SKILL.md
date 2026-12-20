---
name: commercial
description: Use when the person wants a story-led ad or brand film for their product, longer than one clip, made on their Oztend account, and wants help from the idea onwards. Covers who already knows the product, three pitches from different angles, the beat sheet that splits the film into parts, which pictures come first, a script for each part with what must hold, a timed sound block, literal words, the product's ending, one test part before the rest, faults common in story ads, and joining the parts. Not for one person talking to the camera about the product (use ugc-ad), a drama ad with talking people (use drama-director), remaking an ad (use video-ad-remake), picture ads with words on them (use static-ads), product ad ideas made as one picture and one short clip (use product-concept-director), a set of product pictures (use product-shoot), a run of posts (use content-plan), or a film with nothing to sell (use short-film).
metadata:
  version: "1.1.0"
  updated: "2026-12-20"
---

# Commercial

A story ad works when the product ends the story. Take the product out and the film
should fall apart; if it still works, it is a short film with a logo on the end. This
guide takes the person from no idea to a joined film: three pitches, a beat sheet, the
pictures, one script for each part, a test part, then the rest.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own
their parts, and this one points to them: `scene-plates`, `character-lock` and
`creature-design` for the pictures; `story-check` for the story; `scene-staging` for the
floor plan and camera sides; `shot-sheet` for several timed shots in one generation;
`acting-director` for performance and speech; `motion-director` for action and things
breaking; `effects-director` for magic; `stop-the-morph` for keeping things the same;
`fix-a-take` for mending; `spend-smart` for spending well; `short-film` for joining;
`cast-director` when several people appear. Close by, other guides take over: a drama ad
with talking people where the product saves the day (`drama-director`'s ad mode); an ad
remade, the person's own refreshed or another's structure (`video-ad-remake`); picture ads
with words (`static-ads`); what the results say once it runs (`ad-results-review`).

Oztend's Academy (oztend.com/academy) has paid kits that fit here: Video ad hooks
(openers with their first frame), Drama ads that sell, Logo stings, Ad versions swap kit
(one ad in many versions) and Sound design kit. If the person gives you one, follow its
plan exactly; this guide's rules still hold. If not, work from this guide and mention the
one that fits once, plainly, never as a push.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so; the pitches and the scripts are still free.
- What Oztend makes here: pictures of the places, the people, a creature or mascot and
  the product from its photo; one clip per part, each holding several timed shots on a
  model that takes reference pictures and makes sound; voices; music; and joining the
  parts with `join_clips`, which is free.
- What it does not do: trim, fade between parts, put titles or a brand line on screen,
  or post. Titles and the brand line go on in the person's own editor. Say so with the
  pitches, not at the end.
- This guide needs a real photo of the product. The product is never drawn from words.
- Only the person's own product, or one they have the right to advertise. A spec ad made
  to show a brand is labelled as spec when shown.

## 2. Ask little

One question at a time, and only for what is missing. No answer yet means wait.

1. **The photo and the facts.** Look in `get_my_context` for a saved product first. Then:
   what does it do, said as plainly as a child would? Who is it for? Any claim or word
   they may not use?
2. **Where it will run, and about how long.** That sets the shape and how many parts.
3. **Lines the brand already uses, and the language spoken in the film.**
4. **Who already knows it?** Strangers to the problem: open on a moment they live, the
   product late. People who feel the problem: open on it. People who know the product:
   open on what is new, or the offer the person has given.

Choose the rest and say it in one line the person can change: three or four parts, no
music inside the parts (one track laid under the joined film), real speed throughout.

## 3. Three pitches

Ask three questions of the product, in order:

1. **What does it do?** The plain job, no adjectives. A solar lamp: it gives light when
   the power is off.
2. **How big can that get?** Raise the stakes until the job fills a screen.
3. **Where is the contrast?** Somebody far too calm for the chaos, or the smallest person
   in the room who sees what everyone missed. That is where the laugh, or the warmth, is.

Then pitch three ideas of different kinds, never one idea dressed three ways:

| angle | the idea is built on |
|---|---|
| Bigger | The product's job raised to an absurd size. |
| Closer | One small, ordinary moment at home where the product quietly wins. |
| Elsewhere | A kind of film the product has no business in: a heist, a nature film, a courtroom. |

**Throw away the first idea.** It is the one everybody has. Name the obvious picture,
then swap it for a specific one: not "a family by candlelight", but a grandmother
shelling beans in the yard by one lamp while the whole street argues about the power.

Each pitch is a short card:

- **Name**, a few words.
- **The story** in one or two lines: the situation, the twist, how the product ends it.
- **The calm one**: who keeps their cool, and why that makes us laugh or moves us.
- **The last picture**, with the product in it.
- **What it takes**: the places, the people who come back, any creature or prop. This
  tells the person how many pictures the idea will cost.

For example, for an invented lamp called Zuvalo, in a town where the power has just gone:

- **Bigger**: a wedding's lights die mid-dance; Tobi, nine, carries one Zuvalo onto the
  roof and the whole street dances on under it. Last picture: the lamp on the roof edge.
- **Closer**: Mama Ijeoma keeps shelling beans by her lamp while the neighbours shout at
  the dark. Last picture: her bowl full, the lamp beside it.
- **Elsewhere**: a hushed nature-film voice follows "the rare night reader" across a dark
  compound to her lamp. Last picture: the reader and the lamp, the yard black around them.

Show the three and let the person pick one, or parts of two. Use `story-check` on the
chosen idea before any part is planned.

## 4. The beat sheet

Write the whole film beat by beat before any prompt exists.

- **Parts.** One part is one generation: one place, or one unbroken run of action, no
  longer than the model makes in one go (`get_details` gives the lengths). A part is what
  gets remade when a shot breaks, so keep each one whole on its own.
- **For each part:** the events in order; the number of shots and about how long each one
  runs; where the cutting is quick and where a shot lingers. Varied lengths, chosen on purpose,
  give rhythm; equal lengths turn the part into a slideshow.
- **Spoken lines** word for word, in the language they are spoken in, with who says each.
  Keep them short: the shot must last long enough for the line to be spoken unhurried.
  `acting-director` has the pace.
- **Sound.** The effects that matter, and the music decision. Music laid under the joined
  film should not also be made inside the parts, or the two will clash.
- **How each part joins the next**: a cut to a new place, a cut on an action, or the last
  frame carried into the next part.
- If the person loves another ad's pace, take only its rhythm: which moments are cut quickly
  and which are left to breathe. Never its story, people, words or pictures. Only the
  person's own ad may be remade shot by shot (`video-ad-remake`).

Then **the picture list**. One test: does this have to match across two shots or more? Then
it gets its own picture. Everything else is written in its part's script only.

- **Places**, made empty, as they are before the story reaches them: no damage, no
  product, no readable signs. `scene-plates`.
- **People who come back**, each with a sheet in flat light and plain clothes without
  prints, which drift. Anything they carry is on the sheet. `character-lock`.
- **A creature or mascot**, our own design, never a known one. `creature-design`.
- **The product** is the person's real photo, every time. If a picture is made from it
  for one shot, that picture serves that one shot only.

Show the beat sheet and the picture list together, and wait for a yes. It is free.

## 5. The script for one part

Every part gets its own script, written in plain statements, in the present tense, in
this order. On a model with little room for words (`get_details` says how much), keep
parts 1, 2, 3 and 8 and shorten the rest.

1. **The opening line.** What it is (a live-action ad, its tone), the shape, the length,
   how many shots, cuts only, real speed. Then this part's story in a few sentences, and
   where it sits in the film by time ("part 2 of 3, from 0:12 to 0:24"). Every other time
   in the script counts from this part's own start.
2. **Must hold.** A short numbered list of the laws for every frame of this part:
   - the shot count, in order, none merged or added, and "the lengths differ on purpose";
   - one line for each named picture: "Tobi is @Image2 in every shot she is in";
   - sizes by comparison with things in frame: "the lamp is no taller than her forearm";
   - who is where, and that they stay there;
   - each change of state: how it is before, the shot it changes in, how it stays after;
   - the product: "every lamp in the film is the one in @Image4; its print is never
     redrawn";
   - the language of the lines, no subtitles, and the music decision.
3. **The pictures**, one line each, by name and job, with what to take and what to
   leave: "@Image1 is the yard: take the place and its light; leave its viewpoint, every
   shot below sets its own." Never describe a face or the product in words.
4. **The floor.** The starting spot of every person and thing, left and right from a
   named side. Someone with no picture of their own appears in this part only: one line
   says who they are. `scene-staging` has the floor plan and the camera sides.
5. **What happens.** Numbered beats, one plain sentence each, no camera words. If the
   model squeezes a shot, the events still come in their proper order.
6. **Each person's task**: what they want, their business with their hands, and what they
   never do. `acting-director`.
7. **The lines.** The language; each voice as a body (age, accent, pace, where it sits in
   the space); the lines numbered, word for word, each with its speaker, on screen or
   off; "only the speaker's mouth moves"; no subtitles.
8. **The shots**, one line each: number and length; size and side; height and one move
   with its cause; who is in frame and who is not; the one action; the line again, word
   for word. Each shot starts on its action. `shot-sheet` has the cut list: times that
   add up, a checkpoint line, the last short shot.
9. **Sound**, in three short blocks. **Voice**: each line once, in quotes, with its
   speaker and its time in this part, and the accent and pace; or "no speech". **Music**:
   "no music", or its style, mood, where it comes in and fades, and that it sits under the
   voices; the same music in every part. **Effects**: each with its time, its texture, how
   loud, and the action it lands on. A quiet stretch is written as one ("4-5s: only the
   wind"); a stretch with nothing named invites a score.
10. **Seen faults.** Only faults already seen in a take, one sentence each, and one line
    that keeps readable words out of the picture except the product's own print.

**Three places for what matters most.** The two or three things the part cannot live
without are written in "must hold", again in their shot or in the sound, and again in
"seen faults" or "what happens". Said once, they get skipped. Repeat everything and
nothing stands out.

**Literal words only.** The model draws what it reads.
- No figures of speech: "her wrapper flies like a flag" can grow a flag. Say what is
  physically there.
- Size by comparison with real things in the scene, never by numbers alone.
- One name per thing: if it is "the gate" in the rules, it is not "the door" in shot 4.
- Say what you want first, then its limit: "the gate stays open from shot 3 on; it is
  never closed again".
- A big event is three beats: what strikes, how the people react, what is left after.
  `motion-director` has the physics.

**A part that carries on.** It opens on the last frame of the part before: `cut_frame`
keeps it, free, for a model that takes a first frame, or use a mode that continues a
clip. Say in two lines what that frame shows, say what is over and does not happen again,
and repeat the "must hold" list.

**The product's ending.** The strictest rules of the film:
- the product large in frame, its print "exactly as in the photo, never redrawn";
- one third of the frame left empty, the side named, for the title added later;
- a helper's action has a limit written down: "it lifts one crate, then keeps it steady",
  and the larger version goes in "seen faults" once seen;
- a closing voice line is in the lines as off screen, and again in its shot;
- the last shot ends on its framing only when it is cut straight into the end title; say
  so. Otherwise it stays alive to its last frame: breath, a glance, the lamp's light.

## 6. Price, and test one part

- Give the plan as numbered steps: the pictures first, then the parts. `quote` each
  picture; each part can only be priced once its pictures exist. Say so, and don't guess.
- Say `adjustments` and `notes` with each price, as the hub says. A yes to the beat sheet
  is not a yes to a price.
- Make the pictures one at a time and show each. Offer a few options for a person or a
  place, and let the person choose; keep the chosen ones with `ask_to_save`.
- Test the hardest part first, at the cheapest size or draft `get_details` offers.
  `spend-smart` says when a draft pays. Show it, and only then quote the rest, each part
  its own quote and its own yes.
- A fault in one take of several is luck: keep another take. A fault in every take is the
  script. Several takes of one part are normal; plan for them with `spend-smart`.

## 7. When a take is off

Change only what broke and keep every other word. One change a run. Faults common to any
clip (a drifting face, lips, the camera) are in `fix-a-take`. These belong to story ads:

| what you see | why | change |
|---|---|---|
| A thing nobody asked for appears | A figure of speech was drawn for real | Say what is physically there; give the thing's state its own "must hold" line |
| Something breaks and simply vanishes; nobody reacts | The end result was written, not the event | Hit, reaction, aftermath in the shot; a rule for what falls and stays on the ground |
| A change undoes itself in a later shot | Nothing said it lasts | Before, the shot it changes in, every shot after; a "seen faults" line |
| A beat that must happen is skipped | It was said once | The three places |
| Shots merged, dropped, or all the same length | The count was said once | The count in the first line and again in "must hold"; "the lengths differ on purpose" |
| Music, though none was asked for | Said once, or a silent stretch | The three places; a named sound for every shot; nothing in the scene that plays music |
| The product changes in one shot | That shot names it without its picture | Point at the photo by name every time it appears |
| A helper overdoes it | No limit was written | Write the limit; name the bigger version in "seen faults" |
| Something huge looks small | All of it was asked for in a small frame | Show part of it at true size against something in frame |
| People swap sides between shots | The sides were never fixed | Two camera sides only, named in every shot (`scene-staging`) |
| A character brings their sheet's grey studio in | The sheet's background was taken | "Leave its background and layout"; the scene's light falls on them |
| A carry-on part replays the last one | Nothing said what is over | "The [action] is over and does not happen again" |
| Lines reworded, or said by someone else | Given once | In the lines and again in the shot, with the speaker; "said as written, only by them" |

If one shot fails in every take while the rest is good, keep the good take and cut round
that shot in the person's own editor. Say so when it is the cheaper way.

## 8. Join and hand over

- Join the parts with `join_clips`, in order, with a music track the person has the right
  to as `music` if they want one, as the `short-film` guide says. Follow with
  `check_join`.
- Give each part and the film as links, one line each. Say what was charged as
  `check_jobs` reports it. Don't add figures up unless asked.
- Say what is left for them: the title, the brand line and any price or offer on screen,
  in their own editor; the app's AI label where it asks; posting. `content-plan` writes
  the post text.
- Offer one next step: one part cut down as a short ad, or another of the three pitches.

## 9. Never

- Never use a real brand the person doesn't own, another brand's logo, or a real person
  without their clear yes. No famous characters, franchises or living artists' styles.
- Never invent a claim, a result, a price or an offer. Use only the person's facts.
- Never draw the product from words, or describe its photo instead of sending it.
- Never copy another ad's story, people, words or pictures. Its rhythm may guide yours.
  Only the person's own ad is remade shot by shot.
- Never make every part before the test part is agreed.
- Never reword a refused job to get past the refusal.
