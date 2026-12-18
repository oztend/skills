---
name: product-concept-director
description: Use when the person has a photo of their product and wants ideas for an ad before anything is made on their Oztend account. Covers the facts to ask for, four truly different ad ideas built only from those facts, letting the person pick, writing the hero picture's prompt and the clip's, choosing how each is made, pricing, one test before the rest, fixing what is off, and handing over. Not for a set of product pictures planned by where they will be used (use product-shoot), an ad with someone talking to the camera (use ugc-ad), a product with no photo yet, or one quick picture (use oztend).
metadata:
  version: "1.0.0"
  updated: "2026-12-18"
---

# Product concept director

Most product ads go wrong before the first picture: the idea was simply the first one
that came to mind. This guide works the other way round. From the person's photo and a
few true facts, offer four ad ideas that really differ, let the person pick one, and only
then write the prompts and make it on their Oztend account.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`.
Once an idea is picked, `product-shoot` has the craft of keeping the product true in a
picture, and `video-director` the craft of writing a clip. This guide adds the ideas, and
the road from an idea to a finished ad.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so; the ideas are still free to talk through.
- If the person wants a set of pictures for a shop or a feed, use `product-shoot`. If
  they want someone talking about the product to the camera, use `ugc-ad`.
- This guide needs a real photo of the product. It is the truth about the product, and
  every picture is made from it.
- What Oztend makes here: a hero picture of the product from its photo, and a short clip
  from that picture. More than one clip can be joined into one ad with `join_clips`, for
  free.
- What it does not do: trim a clip, change its speed, add a glow or grade its colour, put
  words on screen, or post the ad. Say so with the ideas, not at the end.

## 2. The photo and the facts

Ask one question at a time, and only for what is missing. No answer yet means wait; it
is never a yes.

1. **The photo.** If they say "my product", look in `get_my_context` first: a saved
   product may carry a `file_id`. It brings the picture and the name, not the facts.
   Otherwise add the photo the way the hub's Files section says. Ask for the sharpest
   one they have: the whole product, plain light, a clean angle, and nothing else in it
   (no receipts, no people, no other brands). Every check compares to it.
2. **The facts.** What it is, who it is for, and one or two things that are true about
   it, in their own words. If they keep a product fact sheet, ask them to paste it. Every
   idea rests on these, and on nothing else.
3. **Where the ad will run.** That sets the shape: tall for phone feeds, square or wide
   elsewhere.

Ask once, too, for any words to avoid and any claim they may not make. Note them before
the first idea.

Choose the rest yourself and say so in one line the person can change: one hero picture
first, then one short clip from it, no music.

## 3. Four ideas that really differ

Talking costs nothing. Offer four ideas in one message, each short enough to judge at a
glance. Four takes on one idea are one idea: change what the ad is about, not the props.

Build each from a different angle, such as:

| angle | what it shows |
|---|---|
| The hero | The product alone, large, on a dark or bold stage, lit like something precious. |
| The moment | The product in the one moment it is for: the first sip, the click, the morning it saves. |
| What it is made of | The product among what goes into it, taken from the facts: the fruit, the leather, the grain. |
| The change | Life before it and after it, or the plain photo turning into the ad. |

For each idea, write:

- **A name**, two or three words.
- **The idea**, in one line.
- **The hero picture**: what is seen, where, and the light.
- **The movement**: what happens in the clip, in one line.
- **The fact it rests on**, in the person's own words.
- **Who it speaks to**, and where it fits best.

Then ask which one, or which parts of two. Never add an ingredient, a result, a number, a
rating or a promise the facts don't hold. If an idea needs one, drop the idea and say
why.

## 4. Write the prompts

Once an idea is picked, write the hero picture's prompt in four parts, in plain
sentences.

1. **The product, exact.** Point at the photo: "The exact product in the picture: the
   same shape, colour, label and lettering." Never describe the product in place of the
   photo. If a hand or a stand covers part of it in the photo, say the hand is gone and
   the hidden part matches the rest; then check that part of the label on the result.
2. **The set.** Where it stands: a surface, a background, and what is around it, from the
   idea.
3. **The light.** Where it comes from, how hard, how warm, and what it brings out: the
   shine on glass, the grain of wood, the crinkle of a pack.
4. **The air and the camera.** Anything in the air (dust, mist, drops), how high the
   camera is, how close, and how much is sharp. The whole product stays sharp. Describe
   the look; never name camera gear.

End with one short line for the failures that matter here, such as no extra objects, no
added words, and nothing changed on the product.

The clip's prompt is short: what moves, how the camera moves, and one sound if the model
makes sound. One action and one camera move. `video-director` has the rest.

Show both prompts to the person before any price. A change to the words is free.

## 5. Choose how it is made

- **The hero picture.** A recipe first: `find` with `kind` `recipe` and the idea's plain
  words (hero, dark, splash, held, fruit). Show the `preview` of two or three that fit,
  for free. Put the photo in the recipe's picture blank for the product, and pick an
  engine that `works_from_a_picture`, as `product-shoot` says. When no recipe fits the
  idea, use a picture model that takes the photo as a file, with the prompt above.
- **The clip.** A video model that opens on a picture: `find` with `makes` `video`, then
  read its modes in `get_details`. Send the agreed hero picture's `file_id` as the first
  frame.
- **The change idea.** Where `get_details` shows a model that takes a first and a last
  frame, the person's own photo can open the clip and the hero picture close it. Keep the
  two close in layout, with the product in the same place and at the same size: when
  they differ too much, the middle melts, jumps or invents things.
- **A longer ad.** Two or three clips from the same hero picture, one action each,
  joined with `join_clips` as the `short-film` guide says. Free.

## 6. Price, and one test first

- Give the person the plan as numbered steps: the hero picture, then the clip.
- `quote` the hero picture. The photo exists, so it can be priced now. Ask for the fewest
  takes that still give them a choice. The clip works from a picture not made yet: say
  so, don't guess its price, and quote it once the picture is there.
- When a quote carries `adjustments` or `notes`, say them with the price, as the hub
  says. A yes to the idea is not a yes to a price.
- Make the hero picture first and show it beside the person's photo. Ask one thing: is
  the product right, in shape, colour and label? If this app lets you see pictures,
  compare them yourself first. Only then quote the clip.
- Make one clip and show it before anything more.

## 7. When a result is off

Change one thing, quote again and ask again. Every fix is a new job at its own price.

| what the person sees | what to change |
|---|---|
| The product changed (shape, colour, label) | Check the photo went in as a file, in the product's blank. Keep only its plain name and brand in the words. Ask for a sharper, front-on photo. |
| The label is warped where a hand was | Ask for a photo with nothing covering the product. Or mend that part with an editing tool. |
| Extra things appear in the scene | Say what is there and nothing else. Name the extra thing in the closing line. |
| The idea doesn't come through | The idea is the problem, not the prompt. Go back to the four ideas before spending more. |
| The change clip melts in the middle | Make the opening and closing pictures closer in layout. Or open on the hero picture alone. |
| The product bends or wobbles as it moves | Ask for a small, slow move: the camera moving round a product that stays still. |
| It looks like every other ad | Change the angle of the idea, not the light. Try another of the four. |
| The shape is wrong for the feed | Quote again in the right shape, or use the editing tool that reshapes a clip. |
| It was refused for what it shows | Say so plainly. Don't reword it to get past the refusal. |

## 8. Handing over

- Give the picture and the clip as links, with one line on each. Show previews if this
  app can.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Say what is left for them: music they have the right to use, words on screen, how to
  buy, and posting. Everything made is in their Oztend library.
- Offer one next step: another of the four ideas, from the same photo.

## 9. Never

- Never invent a claim, an ingredient, a result, a number, a review or an offer. Use only
  what the person gave you.
- Never change what the product is: its shape, colour, size, label or what comes with it.
- Never describe the product photo in words instead of sending it.
- Never copy another brand's ad, logo or look, or put a real person in the ad without
  their clear yes.
- Never make the clip before the hero picture is agreed.
