---
name: ugc-ad
description: Use when the person wants a short ad for their product in a creator's style, with one person talking to the camera about it or showing it in use, made on their Oztend account. Covers the few questions to ask, hooks that land in the first two seconds, a word budget set by the length, the script as a table with a jump cut at each beat, the person, their look with the product and the place made as pictures first, one take that holds the whole script or a voice read first, the read-aloud check, two hooks on one body, the checks before handing over, and honesty about who is speaking. Not for a story ad with pitches and parts (use commercial), a plan of many posts (use content-plan), a set of product pictures (use product-shoot), product ad ideas with nobody talking (use product-concept-director), a narrated film with nobody on screen (use faceless-explainer), or one quick clip (use oztend).
metadata:
  version: "2.0.0"
  updated: "2026-12-19"
---

# UGC ad

A creator-style ad looks like someone filmed it themselves: one person, an everyday place,
the product in their hands, plain talk. It fails in three ways. The words sound like an
advert. The face looks waxy or changes. The room looks staged, or the product isn't the
real one. Every step below guards against one of those.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own
their parts: `character-lock` the person's sheet, `scene-plates` the place,
`acting-director` the performance, `shot-sheet` timed cuts inside one clip,
`stop-the-morph` keeping things the same within a take, `spend-smart` draft or direct,
`fix-a-take` mending, `content-plan` the post text and where words sit on screen.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so; the script is still free to write.
- What Oztend makes here: a picture of the person, their look with the product, the
  place; then one take that holds the whole script with its jump cuts, or a voice read
  first and a talking clip made to it. Captions on a clip, a clip reshaped for another
  screen, and joining clips with `join_clips`, which is free.
- What it does not do: trim a clip, cut out pauses, or post anything. Say so when you
  show the plan, not at the end.
- With the person, call it an ad in a creator's style. Say "UGC" only if they did.

## 2. Ask little

One question at a time, at most three before you show a script. Never ask again what the
person already told you. No answer yet means wait; it is never a yes.

1. **The product.** A clear photo is needed. Look in `get_my_context` first: a saved
   product may carry a `file_id`. Otherwise add the photo as the hub's Files section says.
   No photo yet: a made-up picture of it is a mock-up, said plainly, and the real product
   must match it before the ad runs. An app is shown only from real screenshots the
   person gives; with none, the viewer sees the person and the back of the device, never
   an invented screen.
2. **The one thing to say, and how customers say it.** What it does, for whom, in the
   person's words. Then: "How do your customers describe the problem, in their own
   words?" Lines from their own reviews, their own comments or buyers' messages are the
   best hooks there are. `content-plan` keeps the full map of customer words.
3. **Who is on camera.** The person themself, a saved character, a saved influencer, or
   someone made up for the ad. A real person needs their own yes (section 10).

Choose the rest and say it in one line the person can change: a tall shape for phone
feeds, about half a minute, the language of this chat, one take, no music.

## 3. Write the script first

Words cost nothing to change. A take does. Agree the words before any price.

**The first two seconds do two jobs.**
- The first spoken line is ten words at most, specific, like a voice note sent to
  a friend. Not the brand's name, not a greeting.
- The first frame is already in the middle of something: the jar just landing on the
  counter, a hand mid-reach, a laugh already going. Never a person waiting to talk.

**The word budget comes from the length.** Creator talk runs a little quicker than the
ordinary talk in `acting-director`: plan on about two and a half words a second, with room
for a laugh and a breath. Half a minute holds about seventy words. The open takes the
first two or three seconds and the next step the last two or three. Between them, one
beat for every six or seven seconds, added in this order as the ad grows: the trouble,
the product at work, the proof, the doubt answered.

**Each beat opens on a jump cut**: a new framing in the same room, closer, further, or
another spot. That is how self-filmed videos move, and it keeps a long take alive.

**The rest:**
- One benefit, shown in one concrete moment: "she wipes the pot and the stain is gone"
  beats "cleans brilliantly".
- The speaker wants something from the viewer: a verdict, a guess, a go-ahead. A person
  after something meets the lens in a different way from one reciting lines.
  `acting-director` writes the rest of the performance from that want.
- A soft next step: "it's in the link", "go and find yours". Never a shout to buy.
- Only what the person told you. No numbers, results, offers or prices they didn't give.
  No lines that pretend to be a buyer: "I bought this", "I've used it for months".

**The read-aloud check.** Say every line in your head as the speaker would. Then strip:
- lines a poster would say: "game-changing", "next level", "must-have", "say goodbye
  to", "transform your", "elevate";
- stock openers, and compliments that fit anyone;
- dashes used as pauses, and lists of three where one concrete thing would do;
- exclamation marks beyond one, and a rhythm so even it sounds typed;
- any "personal" line that could be sent about any other product: that is the swap test.
  If the person has posts or messages in their own voice, borrow its words.

**Show it as a table**, and wait for a yes to the words:

| time | what we see | what is said |
|---|---|---|
| open | Adaeze catches the jar as it lands on the counter, already laughing. | "Okay, I need you to settle this." |
| jump cut | Closer. She rubs a little into her dry knuckles. | "Kitchen hands, every evening. This is the only thing..." |
| jump cut | By the window, turning her hand in the light. | "...that's still there after the washing up." |
| jump cut | Close, the jar held still by her face. | "Shealu. It's in the link. Tell me I'm right." |

**Two hooks, one body.** Write two openings for the same ad. The first seconds decide
whether anyone watches, so the open is what to test, and it is the cheapest part to test:
make the body once and each open as its own short clip, then join each open to the body
with `join_clips`. That costs one body and two short opens, not two whole ads. Quote each.

## 4. The pictures first

Ask a video model to dream up the person, the room and the product in one go, and you get a
made-up face and a product that drifts. Make each piece as a picture, get it right, give
it a name, then film. Use the same names in every prompt after.

1. **The person.** Their own photo, a saved character or influencer (send the `file_id`),
   or someone made up: waist up, plain clothes with no logos, soft daylight, a bare wall.
   Mirror the product's real buyer in age and build, not a model, with one small human
   detail (a loose thread, a hair out of place) and natural skin. Offer a few; they pick.
2. **Their sheet.** `character-lock` makes it: front, back, the face close. Check that
   every panel is the same person before going on.
3. **Their look with the product.** The sheet again, dressed as this buyer dresses here,
   with the product worn or in hand at its real size: `character-lock` Stage 4, with the
   product photo as the second picture. A picture recipe where a person holds a product
   can do this step too (`find` with `kind` `recipe`, words such as holds, held, product).
   Check: the face matches the sheet, the label matches the photo, the hands are right.
4. **The place.** `scene-plates` makes it. For this ad: the room where the product is
   really used, seen from where the viewer's view will sit, about chest height, with a
   three-quarter view so the room reads when the person moves. One light with a
   direction, two or three lived-in details, ordinary picture quality, nobody in it.
   Never a showroom.

The person agrees each picture before the next is made. Offer to keep the person and the
place with `ask_to_save`.

## 5. Two ways to make it talk

- **One take.** A video model with a references mode that makes sound with its clip takes
  the look, the product photo and the place, and plays the whole script with its jump
  cuts in one generation. HappyWan, HappyWan Prime and Seedance 2.5 work this way today:
  `find` with `makes` `video` and the word references, and read `get_details` for its
  modes, its lengths, how many pictures it takes and whether it takes a reference sound
  clip. Where the references mode takes no first frame, the opening is written in words.
  Best for a natural, moving ad where the person handles the product.
- **Voice first.** A voice reads the script (`find` with `makes` `audio`, word voice),
  then a model that takes a picture of the speaker and a sound file makes them say it:
  Kling AI Avatar Pro and Kling AI Avatar Standard, among others (`find` with `makes`
  `video`, word audio). The words come out exact. Each beat is its own clip from its own
  framing of the look, joined with `join_clips`. Best when every word matters.
- **A saved influencer** whose `talks` is yes: Influencer Studio's talking video step.

A reference sound clip may carry a voice's sound into a one-take ad, but that is not
certain on every model: test it on a short take before a long one. Use only a voice the
person has the right to: their own recording, or a voice they made or saved on Oztend.

## 6. The one-take prompt

Write it in this order, in plain sentences. `shot-sheet` has the timing craft: times that
add up, a checkpoint line, the last short beat.

1. **Sound.** One close voice in a small room, the sounds of what she does, the room's own
   quiet. No music unless the person asked for it.
2. **The view.** A tall, self-filmed video seen from chest height. The view stays where
   it was set while she moves nearer and further. Only she is in frame. Never name the
   device that films: a named device tends to turn up in the picture.
3. **The pictures**, one line each, by name and job, in the order sent. "@Image1 is
   Adaeze in her look with the jar: keep her and the jar as shown. @Image2 is the jar
   alone: its label stays exactly as shown. @Image3 is her kitchen from this view: keep
   everything where it is." Never describe a face or the product in words.
4. **The voice.** Age, accent, pace, energy, where the laugh comes.
5. **The want.** What she wants from the viewer, what is in the way, how she tries.
6. **The first frame**, already mid-action.
7. **The open**: the action first, then the quoted line and the way it is said.
8. **Each beat** with its time: "Jump cut at [time]", the fresh framing, the action, the
   quoted line, and a glance at the viewer after it. The last beat stays alive to its
   last frame: she is still moving, still looking for the viewer's answer.
9. **"Each line is said once, by Adaeze, in this order."**
10. **The look.** Real skin with pores and fine hairs, a little grain, window light, no
    polish. The label stays sharp and spelled as on the jar. No words on screen.
11. **The product's safety.** No cream, water, steam or spray crosses the label. When the
    label must read, she brings it close and holds it still for a breath while she talks.

Stay well inside the prompt room `get_details` gives.

## 7. Price, then one test

- Give the plan as numbered steps in the order they are made. `quote` every step whose
  files exist. A step that works from a picture not made yet can't be priced yet: say
  so, don't guess, and quote it once the picture is there.
- Say `adjustments` and `notes` with the price, as the hub says. A yes to the plan is not
  a yes to a price. Put the ready quotes in one message, each with what it is and its
  price, ask once, and start only the ones agreed.
- Test the hardest thing first, small: the open, or one short beat, at the cheapest size
  or draft `get_details` offers. `spend-smart` says when a draft pays and when to go
  straight to the full take. Then the full take, its own quote and its own yes.
- Variants change one thing each: the hook, the voice or the place. Never all three.

## 8. Check before showing

Use `check_clip` (its length, cuts and sound) and `cut_frame` at the first, middle and
last moments to read the label. One new take is worth asking for only for a defect:

- the lips drift off the words, or a line is said twice or skipped;
- music, captions or letters appear that nobody asked for;
- the filming device is in frame, or a second person;
- the product changed shape, label or colour, or extra hands or fingers appear;
- the face isn't the sheet's, the skin looks waxy, or the room looks like a showroom;
- the length or the shape is not what was asked.

Quote that one new take and ask. Taste alone is not a defect: mend at the cheapest layer
instead, the script line first, then the picture, the take last. If the same fault comes
twice, `fix-a-take` takes over.

## 9. When a result is off

Change one thing, quote again, ask again. Every fix is a new job at its own price.

| what the person sees | what to change |
|---|---|
| The product looks different | The photo goes in as a file every time, in the product's place. Ask for a sharper, front-on photo. |
| The label smears as she moves | Keep liquids and mist off it. She brings it close and holds it still for a breath. |
| The presenter changes between beats | Send the agreed look every time. Take face and hair words out. |
| The filming device appears | Take out every word that names one. Say what her hands hold. |
| Words wrong, mumbled or missing | Fewer words; the line in quotes; if it still slips, go voice first. |
| The last line is cut off | The script is too long. Cut words. Never ask for faster speech. |
| It looks like a polished advert | Ordinary light from a window, a little grain, real skin. Take out film words. |
| It sounds like a pitch | Run the read-aloud check again; give her a want from the viewer. |
| The shape is wrong for the feed | Reshape the take (`find` the word reframe), don't make it again. |
| It was refused for what it shows | Say so plainly. Don't reword it to get past the refusal. |

## 10. Handing over

- Give each result as a link, one line on what it is. Show a preview if this app can.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Several clips: offer `join_clips` with their `file_id`s in playing order, and music the
  person has the right to if they want some. Free; follow with `check_join`.
- Captions, the post text and where words sit on a tall screen: `content-plan`.
- Say this with every finished ad, in your own words: the ad is made with AI; the person
  on screen is not a customer, so it must never be posted as a review, with a buyer's
  name, stars or "verified"; turn on the app's AI label where it asks for one; and keep
  every claim true of the real product.
- Offer one next step: the second hook on the same body.

## 11. Never

- Never use a real person's face or voice, or put words in their mouth, without their
  clear yes. A photo found online is not a yes.
- Never present the ad as a real customer's review, give the presenter a customer's
  name, or write that they bought or used the product.
- Never invent a claim, a number, a result, a price or an offer. A line about health,
  money or safety goes in only as the person can back it.
- Never copy another creator's words, face, voice or ad, or show another brand's product.
- Never make a take before the look and the place are agreed, or more takes before the
  first is.
- Never say Oztend posted the ad.
