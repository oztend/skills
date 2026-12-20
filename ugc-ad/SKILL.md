---
name: ugc-ad
description: Use when the person wants a short creator-style ad for their product or service, made on their Oztend account in one of six formats (a talking review, an unboxing, a try-on, a product demo with a voice-over and no face, a step-by-step tutorial, or a talking head about an app or website). Covers picking the format from their words, the few questions, the product card (how it opens, how it is used, what it lacks, one honest flaw, size against a hand), the host-voice truth gate and the claims list, the script and its first second, casting and locking the creator, a cheap storyboard check before the clip, which model gets a face, local-language routes, captions and the post text, checks and fixes. Not for a story ad with a cast and parts (use drama-director or commercial), a plan of many posts (use content-plan), product pictures (use product-shoot), product ad ideas with nobody talking (use product-concept-director), a narrated explainer (use faceless-explainer), or one quick clip (use oztend).
metadata:
  version: "3.0.0"
  updated: "2026-12-20"
---

# Creator-style ad

A creator-style ad looks self-filmed: one person, an everyday room, the product in their hands, plain talk. It fails
four ways: advert words, a face that goes waxy or changes, a product that grows or gains a third hand, and a creator
who pretends to be a customer. Words are free, pictures are cheap, video is dear: fix every problem in the script or
the picture, never in the video.

The `oztend` guide's rules hold here (the money rule, the files, the refusals); if it isn't loaded, read it with
`get_guide`, topic `oztend`. Other guides own their parts: `character-lock` the creator's sheet, `scene-plates` the
room, `acting-director` the performance, `shot-sheet` timed cuts inside one clip, `stop-the-morph` keeping things
the same, `spend-smart` draft or direct, `fix-a-take` mending, `content-plan` the post text.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things, say so; the plan and the
  script are still free to write.
- What Oztend makes here: the creator, their look with the product, an optional storyboard picture, then the clips;
  a voice read; captions; joining clips with `join_clips`, free.
- What it does not do: trim a clip, lay a picture over a clip, read a shop's web page, or post anything. Say so when
  you show the plan. Call it a creator-style ad; say "UGC" only if the person did.

## 2. Pick the format

Pick by what the person wants to happen, never by what they sent. A shop link for a cream is still a review. If
their words fit two formats, ask which in one line.

| format | their words | what it is | it needs |
|---|---|---|---|
| Talking review (the default) | review, tell people, anything unclear | a creator talks to the camera with a cut every couple of seconds; the product plays a part in a small story | a product photo, or none for a service: then the scene does the work |
| Unboxing | unbox, haul, it just arrived | the parcel, the reveal, the product close, a settled verdict; once open, the parcel never returns | a person doing the reveal; a real package photo if one exists |
| Try-on | try on, fit check, outfit | a plain home outfit and a plain bag, a hard cut into the look, a turn, two close-ups of the fabric with no hands | everyday fashion only: never lingerie, underwear or see-through clothes |
| Product demo | no face, just show it, voice-over | the product in its place, two clearly different demos, the result; an off-screen voice, hands at most | a real product photo |
| Tutorial | how to, routine, steps | true physical steps, one action each, a short spoken next step at the very end | a product and steps that really work |
| App or website | my app, my site, my page | one talking shot, with the person's own screenshots shown as cards | real screenshots; the cards go on in the person's own editor |

- A box opening with nobody there is a product demo: never invent a creator to fit. A refused try-on is said
  plainly, never quietly changed into another outfit.
- Never draw an app or a screen: with no screenshots, show the back of the device, or join on their own recording.

**The playbooks.** Oztend's Academy (oztend.com/academy) has a playbook for each format, plus the Creator ad script
kit, Product in hand action lines and the Seven-post creator series. Each holds the slot plan for every length, the
seconds and camera of every cut, and filled prompts. If the person gives you one, follow its plan exactly; this
guide's rules still hold. If not, work from this guide and mention the playbook once, plainly, never as a push.

## 3. Ask little

One question at a time, at most three before you show a script. Never ask again what the person already said. No
answer yet means wait; it is never a yes.

1. **The product.** A clear, front-on photo. Look in `get_my_context` first: a saved product carries its `file_id`.
   No photo: a made-up picture is a mock-up, said plainly, and the real product must match it before the ad runs.
2. **The one thing to say, and the claims.** What it does, for whom, in their words; how their customers describe
   the problem (their reviews, comments and messages make the best hooks); and the list of claims they may make.
   `get_my_context` gives a saved product's name and picture, not its claims: ask them to paste Approved claims,
   Restricted claims and Required disclaimers from its page in Saved Context, Products.
3. **Who is on camera.** A made-up creator, a saved character or influencer, or a real person with their yes.

Then choose the rest and say it in one line they can change: the format, a tall shape, the length (offer ten,
fifteen, thirty or forty-five seconds; never assume one), the language of this chat, no music. If they wrote their
own beats, put them on the cuts one by one, in their order. If they wrote a few words, use the format's usual shape.

## 4. The product card

The photo carries the look: never describe it in words. The card carries what a photo can't:

- **Size against a hand, plus centimetres**: "fits in one palm, about eight centimetres across". Size against
  another object drifts large. To show it bigger, move closer.
- **How it opens**: the first motion, named (twist, flip, tear, unzip). Clips show it before any use.
- **How it is used**: the action word and where it goes (scooped and pressed into the back of the hand; one press
  onto the palm; rolled on the wrist; a sip).
- **What it doesn't have**, as plain facts ("no pump, no cord, no buttons"), or the model adds the usual ones back.
- **One honest flaw** for made-up frames: a faint thumbprint, a slightly creased label.
- **The front.** The label faces the camera as printed, never turned to a side nobody has seen.
- **The tier**, read from the packaging, never the price: it sets the room and the clothes.

Local packs: sachets tear at a notch; pouches unzip; market jars unscrew; roll-on oils uncap and roll; a nozzle hair
oil goes onto a parted scalp; a wig lifts by its cap, never by the hair. Big lettering smears in video: close shots
hold the product still for a breath.

## 5. The truth gate

Run it before the script, and again over the finished words.

- **The creator is a host, never a customer.** Present-tense reactions to what the camera sees ("heavier than I
  thought", "it smells of lime"). No purchase, past use, results over time, others' opinions, stars or "verified".
- **One exception.** A real person may speak about their own real use only when they wrote or approved the exact
  words, said yes to being filmed, and confirm it is their experience. A photo of someone is never their permission.
- **Claims.** A claims list is the whole list, each claim word for word. No list: the ad claims nothing beyond what
  the camera shows. At the end, delete any claim or number not on the list; never soften or swap it. Seconds and
  step numbers are never claims. Compare with a rival only on approved facts, otherwise with the old way.
- **People.** Adults, 21 and over. If the brief suggests anyone younger, stop and ask; never make someone look older
  to fit. A real face or voice only with that person's clear yes.
- **Off limits:** politics, gambling, drugs, tobacco and vaping, weapons, and any promise to cure an illness.

## 6. The script

Words cost nothing to change. Agree them before any price.

- **Story first.** One situation and one "but then" turn. In a longer ad the product walks in about halfway, as a
  supporting actor; in a two- or three-clip ad the first clip is about the person. A tutorial's spine is its steps;
  a demo's voice says what it does, when you'd reach for it and how it feels.
- **The first second.** The first frame is already mid-action; the first word or a small laugh lands within half a
  second. The first line is ten words at most, like a voice note to a friend; never a greeting or the brand.
- **The word budget.** Each line keeps the one count: its words ÷ 3 in seconds, plus 0.3 s, never past 3.5 a second.
  Where lips must follow, the breaths bring it to about two words a second: fifteen seconds holds about thirty words.
  Calm ads use fewer; a voice-over with no lips may run quicker. Too many words: cut words, never ask for faster
  speech. One closed-mouth beat per clip; wordy phrases on cuts where the mouth isn't seen. No sentence twice; later
  clips open mid-thought.
- **The voice.** Natural is the default: lively, one honest peak, no hype words. Hyped only when they ask; calm for
  quiet, luxury or routine looks. Write the voice once (age, where from, pace, energy) and paste the same sentence
  into every clip. An accent only when asked, never guessed from a face or a country: describe its rhythm and
  melody, a step stronger than wanted, never spelled out.
- **Like a person.** Each praise carries one concrete thing the camera shows (a place on the body, a size in the
  hand, a smell, a sound). One stretched vowel, one broken sentence at the peak. The speaker wants something from
  the viewer, a verdict or a guess; `acting-director` plays that want. A soft next step inside the words ("send me a
  message for the price"); the price goes in the post text, never spoken and never on a prop.

**The read-aloud check.** Say every line as the speaker would, then strip: greetings and stock openers (OK, So,
Wait, OMG, "Hey guys", "Hello my people", "Stop scrolling", "Story time"); poster words (obsessed, game-changer,
holy grail, changed my life, literally as filler, elevate, seamless, effortless, unreal, mind-blowing, must-have,
next level, "trust me", "you need this", "it's not X, it's Y"); lists of three; more than one exclamation mark; any
line that would fit any other product (the swap test).

**Show it as a table**, and wait for a yes to the words:

| cut | what we see | what is said |
|---|---|---|
| 1 | Akosua catches the jar as it lands on the counter, already laughing. | "Wednesday. Payday is Friday." |
| 2 | Set on the counter, wide: plain rice, one fried egg. | "Rice and egg. Again." |
| 3 | Very close: the lid already off, a spoon lifts sauce onto the rice. | "But then. Look at this." |
| 4 | Close: she tastes, eyebrows up, the jar beside her face. | "Smoky. Okay, hot. Message me." |

**Two hooks, one body.** The first seconds decide who watches, so test the opening: make the body once and two short
openings, then join each to the body. Quote each.

## 7. Cast and lock the creator

- **The real buyer, just before the product helps**: skincare, a bare face; hair care, hair out in the style it's
  for; sleep, a little tired; fitness, the flush after a workout; fashion, fully dressed; food, home clothes and
  hungry; tech, busy, the old way in reach.
- **Africa first** unless the market is elsewhere. Name the skin tone only so the light suits it, never tied to the
  price. Hair as people wear it (a 4C puff, cornrows, knotless braids, locs, a wig, a gele, a hijab; waves, a fade).
  One real feature (a gap tooth, laugh lines, glasses). Everyday wear; big made-up prints, never small writing.
- **Modesty in positive words**: what it is (a closed front, the neckline at the collarbone, sleeves to the wrist; a
  hijab, an abaya, a long kaftan), never what it isn't.
- **The room from the tier**: an everyday flat (tiled floor, standing fan, louvre windows), a newer apartment, a
  house with a garden, a salon, a shop counter. One light with a direction; never a sunset glow. No mirrors: they
  grow extra hands. Skip Golden hour and Mirror selfie looks as first frames.
- **Lock the face.** One waist-up still, no product; `character-lock` makes its sheet; offer `ask_to_save`. Send the
  same picture every time, never describe the face, never make a new face mid-job. A second creator for one seller
  differs in at least two of age, hair, build and clothes.
- **The look with the product.** Bria FIBO Edit 1.5 - Product Holding (the creator and the product photos), an
  image-to-image model with the creator first and the product second, or a picture recipe (`find` with `kind`
  `recipe`, words such as holds, held, product). Check: the same face, the label as printed, five fingers a hand,
  the real size.

## 8. The board: a cheap check before the clip

A board draws each cut of one clip as a frame in one picture: for the price of a picture you see the wrong hand, the
giant jar and the melted face before paying for video. Optional, and worth it.

- **Layout.** Four frames in one wide row (shape 21:9). Eight frames as a square of two rows of four (shape 1:1), so
  each frame stays tall. Thin white gutters, read left to right.
- **Pictures in order:** the product photo, the creator with the product, and from the second clip on, the last
  clean board, so the room, light and clothes carry over.
- **Every frame is a new action.** Two neighbours never share both their camera (held, or set down) and their
  distance (very close, close, middle, wide): change one, better both.
- **Hands.** A held frame leaves one free hand. Anything needing two hands is set down. Name each hand's job; never
  more than two; a third thing rests on the surface.
- **States.** A lid is on or off, never both; once opened, it stays open in every later frame. Exactly one product,
  its real size, its front to the camera. No mirrors, and no readable words anywhere but the product's own label.
- **Clean-up.** Seedream 5.5, with the board as its picture, keeps every frame exactly and changes only the realism.
  Then look frame by frame: one product, five fingers, one face, the label the right way round. Fix it here.

In the clip, the board goes in last with one line: it is a plan only, and the video never shows the grid. Test that
on a short clip first; if the grid shows, drop the board and keep the cuts.

## 9. Which way it talks

- **A face on camera goes to HappyWan or HappyWan Prime**, in its references mode: one generation plays the script
  with its cuts and makes the voice with it. Seedance turns down real-looking faces, so it never gets a creator.
  Read `get_details` for the modes, lengths, how many pictures it takes and whether it takes a reference sound clip.
- **No face** (a product demo, an end card): Seedance 2.5 in its references mode, with a draft first where
  `get_details` offers one, or HappyWan.
- **Voice first**, when every word must be exact: a voice reads each beat (`find` with `makes` `audio`, word voice),
  then a model that takes a still of the speaker and a sound file makes them say it: Kling AI Avatar Pro or
  Standard, or MiniMax H3 Max - Lip Sync. One beat per clip, each from its own framing of the look, joined in order:
  each join is a free jump cut.

**Local languages.** English, Pidgin or Sheng as plain words can go in one take; test the first, never promise.
Yoruba, Hausa, Igbo, Swahili, Twi, Zulu, French and others go voice first, with a native speaker writing or checking
every line; never post a language nobody on the person's side speaks. A product demo can be made with no voice, and
one read laid over the joined film as the join's music file at the loud level (a short end card makes the second
clip the join needs). A finished take can't be redubbed with matching lips: settle the language first. A reference
sound clip may carry an accent; test it short. Only a voice the person has the right to.

## 10. The clip prompt

Write it in this order, in plain sentences.

1. **Sound.** One close voice in a small room, the sounds of what the hands do, the room's own quiet. No music.
2. **The view.** A tall, self-filmed video. Say which cuts are held at arm's length (a small sway) and which are set
   down (perfectly still). Only the creator in frame. Never name the filming device: a named device turns up in the
   picture.
3. **The pictures**, one line each, by name and job, in the order sent, in the tag spelling the model's page uses.
   Never describe a face or the product in words.
4. **The voice** sentence, word for word as agreed. 5. **The want.** 6. **The story** in one line.
7. **Each cut** with its time span in whole seconds, adding up exactly: held or set down, the distance, the action
   with each hand's job, the quoted line, then "Hard cut." Four cuts in a clip under twelve seconds; eight only at
   twelve or more. Write motion (breath, a weight shift, a grip changing), never a caption of the frame.
8. **The room**, one sentence. 9. "Each line is said once, by [name], in this order."
10. **The look.** Real skin with pores, everyday window light, deep focus, real-time speed, a little grain. One
    product only, its label sharp as printed. No words on screen.
11. **The product's safety.** No cream, water or spray crosses the label; when it must read, it is held still for a
    breath.

Say a motion once, how many times and when it stops ("repeatedly", "keeps", "again and again" make clips loop). The
last cut stays alive to its last frame. One outside sound per clip (a generator, a hawker, rain on the roof) is
fine. Stay well inside the prompt room `get_details` gives.

## 11. Price, then one test

- Give the plan as numbered steps in the order they are made. `quote` every step whose files exist; a step that
  needs a picture not made yet can't be priced yet: say so and quote it once the picture is there.
- Say `adjustments` and `notes` with the price, as the hub says. A yes to the plan is not a yes to a price. Put the
  ready quotes in one message, ask once, start only the ones agreed.
- Test the hardest thing first, small: the opening, at the smallest size or a draft. `spend-smart` says when a draft
  pays. Then the keeper: its own quote, its own yes.
- Variants change one thing each: the hook, the voice or the room. Never all three.

## 12. Check before showing

Use `check_clip` (length, cuts, sound) and `cut_frame` at the start, middle and end to read the label. One new take
is worth asking for only for a defect:

- the lips drift off the words, or a line is skipped or said twice;
- music, captions, letters or the board's grid appear;
- the filming device is in frame, or a second person;
- the product changed shape, label or colour, there are two, or extra fingers appear;
- the face isn't the sheet's, the skin looks waxy, or the room looks like a showroom;
- the length or shape is wrong.

Quote that one take and ask. Taste alone is not a defect: mend at the cheapest layer (the line, then the picture,
the take last). The same fault twice: `fix-a-take` takes over.

## 13. When a result is off

Change one thing, quote again, ask again. Every fix is a new job at its own price.

| what the person sees | what to change |
|---|---|
| The product changes or grows | Send the photo every time; size against the hand; "one jar only"; move closer instead |
| A third hand or extra fingers | Two hand jobs at most; two-handed actions set down; the third thing rests on the surface |
| The face changes between cuts | The same locked picture every time; take face and hair words out |
| Lips drift, words mumbled | Fewer words; long phrases on the very close cuts; a closed-mouth beat; or go voice first |
| The last line is cut off | Too many words: cut a line, never ask for faster speech |
| It looks like a polished advert | Window light, deep focus, real skin, a little grain; take out film and lens words |
| It sounds like a pitch | The read-aloud check again; a want from the viewer; a concrete detail per praise |
| The filming device appears | Remove every word that names one; say what the hands hold |
| The board's grid shows | Say it is a plan only, or drop the board and keep the cut lines |
| The same motion repeats | Remove loop words; say once, how many, and when it stops |
| It was refused for what it shows | Say so plainly. Don't reword it to get past, or make a new face |

## 14. Join, captions, the post

- Give each result as a link, one line on what it is. Say what was charged as `check_jobs` reports it:
  `credits_charged`, and `credits_given_back` for anything that failed.
- Several clips: `join_clips` with their `file_id`s in playing order, free, each keeping its own sound; then
  `check_join`. Music only if asked and only one the person has the right to.
- Captions only after the clip, only if wanted: Auto Captions (`find` the word captions) or the Video Editor's
  Captions on the website. At most five words a line, never over the face or the product, clear of the top and
  bottom where the app puts its buttons. No words drawn into the pictures, except a tutorial's short English step
  headings when the person wants them.
- The post text (`content-plan` owns it): what it is, the approved claims word for word, how to order, the delivery
  areas they gave, a few hashtags people use; a WhatsApp status line with "message me" when they sell there.
- Say this with every finished ad, in your own words: it is made with AI; the person on screen is a host, not a
  customer, so it never goes up as a review, with a buyer's name, stars or "verified"; turn on the app's AI label
  and its ad or paid label; keep every claim true.
- Offer one next step: the second hook on the same body.

## 15. A series

A week of posts from one creator is several full ads, so show the arc as a table and agree it before any price.
Carry over word for word: the creator picture, the voice sentence, the accent, one small quirk, the clothes. Sell
lightly at the start, more in the middle, and end on a post for the community: a series that sells in every post
wears out the page. The Seven-post creator series playbook holds the full arc.

## 16. Never

- Never use a real person's face or voice, or put words in their mouth, without their clear yes. A photo found
  online is not a yes.
- Never present the ad as a customer's review, give the creator a buyer's name, or write that they bought or used
  the product, unless a real person speaks their own true words.
- Never invent a claim, number, result, price or offer, draw an app's screen, or make a new face to dodge a refusal.
- Never copy another creator's words, face, voice or ad, or show another brand's product.
- Never make a clip before the look is agreed, or more clips before the first is.
- Never say Oztend posted the ad.
