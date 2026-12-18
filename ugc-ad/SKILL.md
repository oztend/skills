---
name: ugc-ad
description: Use when the person wants a short ad for their product that looks like a real customer made it, with someone talking to the camera about the product or showing it in use, made on their Oztend account. Covers the few questions to ask, writing the hook and the script, keeping the product and the presenter the same in every result, pricing the plan step by step, one test still and one test clip before the rest, fixing results that are off, and handing over. Not for a set of product pictures with no film (use product-shoot), a narrated film with nobody on screen (use faceless-explainer), a song with pictures (use music-video), or one picture or clip with no plan (use oztend).
metadata:
  version: "1.1.0"
  updated: "2026-12-18"
---

# UGC ad

A UGC ad is a short film that looks like a customer made it on their phone: one person,
an everyday place, the product in their hand, plain talk. This guide says how to plan one
with the person and make its parts on their Oztend account.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`.
This guide adds only what is particular to this kind of ad.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so before any planning.
- What Oztend makes here: a still of a person with the product, a clip of that person
  talking, clips of the product, and a voice reading the script.
- It can join the clips into one ad with `join_clips`: one after another, each whole and
  with its own sound, music low under it if the person wants some. Free.
- What it does not do: trim a clip, fade between clips, put words on screen, or post
  anything. Say so when you show the plan, not at the end. Plan the ad so one talking clip
  can stand on its own.
- With the person, call it an ad in a customer's voice. Say "UGC" only if they did.

## 2. Ask little

Ask one question at a time, and at most three before you show a plan. Never ask again
what the person already told you. No answer yet means wait; it is never a yes.

You must know:

1. **The product.** A clear photo of it is needed. If they say "my product", look in
   `get_my_context` first: a saved product may carry a `file_id` you can use as it is.
   Otherwise add the photo the way the hub's Files section says.
2. **The one thing to say.** What the product does, and for whom, in their own words.
   Every claim in the ad comes from this answer.
3. **Who is on camera.** The person themself, one of their saved characters, or someone
   made up for the ad. The first two need a photo as a file, and a saved character may
   carry a `file_id` too. A real person needs their own yes (section 9).

Choose the rest yourself and say what you chose, in one line the person can change: a
tall shape for phone feeds, the language of this chat, a friendly everyday tone, one
talking clip, no music.

## 3. Write the script first

The script costs nothing to change. A clip does. Agree the words before any price.

- Five moves, in this order: the hook, the trouble or the moment, the product doing its
  job, one honest result, what to do next.
- The hook is the first line. Make it a moment, a question or an admission the viewer
  knows from their own life. Not the brand's name, and not a greeting.
- Write it as speech: "I", short sentences, everyday words, one idea in each line.
- Use only what the person told you about the product. No numbers, results, reviews,
  offers or prices they didn't give.
- Fit the words to the clip. `get_details` gives the longest clip a model makes, or the
  longest sound it takes. If the script runs over, cut lines. Or split it in two at a
  natural pause, and tell the person that means two clips to join.
- Show the script and wait for a yes to the words.

## 4. Plan, then price

Look at what is on offer before you promise a step. `find` matches whole plain words, so
try more than one form (holds, held). More matching words rank higher, and `most` gives a
longer list. `get_details` says what each thing needs. A recipe that fits comes before a
model, as in the hub.

- **The still.** A picture recipe where a person holds or uses the product: `find` with
  `kind` `recipe` and words such as ugc, product, model, holds, held. Each recipe's
  `preview` is a sample. Show two or three, so the person picks a look for free.
- **The talking clip**, one of two ways:
  - *Voice first.* A voice model reads the script (`find` with `makes` `audio`, word
    voice). Then a video model that takes a picture of the speaker and a sound file
    (`find` with `makes` `video`, word audio) makes the person in the still say it. Use
    this when the exact words matter, which is most ads.
  - *In one go.* A video model that works from the picture and a prompt (`find` with
    `makes` `video`, word image), and makes sound with its clip when `get_details` shows
    it can. Fewer steps; the model picks the voice.
- **Product clips**, if wanted: the same kind of video model, given the product photo,
  for a close look at the product.
- **A new shape, or words on screen**, if wanted: an editing tool reshapes a clip for
  another screen. `find` the word captions, and offer that step only if something that
  does it comes back.

Then give the person the plan as numbered steps, in the order they will be made.

- `quote` every step whose files already exist. Never start anything to learn its price.
- A step that works from a file not made yet (the clip from a still) can't be quoted
  yet. Say so in the plan, don't guess its price, and quote it as soon as the file is
  there.
- When a quote carries `adjustments`, say them with the price, as the hub says. Here
  that is often a shape or a voice chosen for the person.
- A yes to the plan is not a yes to a price. Each start still needs the person's yes to
  that quote's price. Keep it light: put the quotes that are ready in one message, each
  with what it is and its price, and ask once. Start only the ones they agreed to.

## 5. One cheap check at a time

1. The still, one only. Show it and ask two things: is this the right person, and is the
   product right (shape, colour, label)?
2. The voice, when you go voice first. `get_details` names each voice in the field's
   `option_names`: offer two or three that fit, by name. Let the person hear the one
   they pick before a clip is made from it. Where a voice has no name, don't guess how
   it sounds: the first read is how the person chooses.
3. One clip. Show it before you quote another.

Only then make more. For several takes of the same still, quote the recipe once with
`count`, as the hub says. It makes takes of one request, not different scenes.

## 6. Keep the product and the person the same

- The product photo's `file_id` goes into every step that shows the product: the
  recipe's picture blank for the product, or the model's picture field. Never describe
  the photo in words instead.
- A recipe's text blank for the product takes its plain name, and the brand as printed on
  it. Not a description that stands in for the photo.
- For a recipe, pick an engine that `works_from_a_picture`.
- A presenter from a photo or a saved character goes into the recipe's picture blank for
  the person, as a file. A made-up presenter is described once, in the recipe's text
  blank for the person.
- Make the still in the ad's shape, so the clip made from it fits.
- The agreed still is the presenter from then on. Its result carries a `file_id`: send
  that same one for every clip. Don't make the person afresh for each clip.
- In a clip's prompt, say what happens and how it is filmed: a phone held at arm's
  length, an everyday room, light from a window, one small natural move. Call them "the
  person in the picture". Don't describe their face again.
- One voice for the whole ad: the same voice choice and settings for every line.

## 7. When a result is off

Change one thing, quote again and ask again. Every fix is a new job at its own price.

| what the person sees | what to change |
|---|---|
| The product looks different (label, colour, shape) | Check the photo went into the product's picture blank. Pick an engine that works from a picture. Ask for a sharper, front-on photo. |
| The presenter changes from clip to clip | Send the agreed still's `file_id` every time. Take face and hair words out of the prompt. |
| Words are wrong, mumbled or missing | Shorten the line, and put the spoken words in quote marks. If it still slips, go voice first. |
| The lips don't match the voice | Use a still with the face front-on and large in the frame, and a sound file with the voice alone. |
| It looks like a polished advert | Ask for a phone camera, a real room, window light, a slightly unsteady hand. Take out film words. |
| The last line is cut off | The script is too long for the clip. Cut words or split it. Never ask for faster speech. |
| The shape is wrong for the feed | Quote again with the right shape, or use the editing tool that reshapes a clip. |
| It was refused for what it shows | Say so plainly. Don't reword it to get past the refusal. |

## 8. Handing over

- Give each result as a link, with one line on what it is. Show a preview if this app
  can.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- If there is more than one clip, offer to join them: `join_clips` with the clips'
  `file_id`s in the order they play, and the music's `file_id` if there is some. It is free
  and needs no quote. Follow it with `check_join` and its `join_id`, no sooner than
  `check_again_in`; `done` gives the ad's link.
- Say what is left for the person: words on screen and posting. Everything made is in
  their Oztend library. Words on screen are theirs to add, in their own editor.
- Where they post may ask for a label on ads or on AI-made films. That is theirs to
  check.
- Offer one next step, not a list. A second hook for the same ad is the usual one.

## 9. Never

- Never use a real person's face or voice, or put words in their mouth, without their
  clear yes. A photo found online is not a yes.
- Never invent a claim, a number, a review, a price or an offer. If a line promises
  health, money or safety, ask once whether the person can back it, and write it only as
  they confirm.
- Never call the ad a real customer's review, and never give a made-up presenter a real
  customer's name.
- Never copy another brand's ad, a creator's look or a known person's voice.
- Never make a clip before the still is agreed, or more clips before the first is.
- Never say Oztend posted the ad, or joined clips it didn't join. Say what was made.
