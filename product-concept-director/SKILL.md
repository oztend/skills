---
name: product-concept-director
description: Use when the person has a photo of their product, or the cover or screen of a digital product, and wants ideas for an ad before anything is made on their Oztend account. Covers the facts and the real size, four truly different ad ideas from those facts, each with what it tests, the hero picture's prompt with the right surfaces and the clip's, an unreal idea done fully, the three cases for words on the picture, a clash check before any price, choosing how each is made, one test first, fixing what is off, and honest ads. Not for a set of product pictures planned by where they will be used (use product-shoot), an ad with someone talking to the camera (use ugc-ad), a story ad in several parts (use commercial), picture ads with headline versions (use static-ads), an ad remade (use video-ad-remake), clothing or merch not made yet (use merch-sheets), a brand or a logo (use brand-identity-director), or one quick picture (use oztend).
metadata:
  version: "2.1.0"
  updated: "2026-12-20"
---

# Product concept director

Most product ads go wrong before the first picture: the idea was simply the first one
that came to mind. This guide works the other way round. From the person's photo and a
few true facts, offer four ad ideas that really differ, let the person pick one, and only
then write the prompts and make it on their Oztend account.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`.
Once an idea is picked, `product-shoot` has the craft of keeping the product true across
a set, `video-director` the craft of writing a clip, and `fix-a-take` the mending of one.
No brand yet, or no logo: use `brand-identity-director`.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so; the ideas are still free to talk through.
- A set of pictures for a shop or a feed: `product-shoot`. Someone talking to the camera:
  `ugc-ad`. A story ad in parts: `commercial`. Finished picture ads with their words and
  headline versions: `static-ads`. An ad they admire, or their own, remade:
  `video-ad-remake`. A post that did well, in a new version: `format-remix`. Their logo on
  bags, signs and packs: `brand-applications`. Merch not made yet: `merch-sheets`.
- Oztend's Academy (oztend.com/academy) has paid kits that fit here: Static ad kit, Product
  photo kit, Glass, metal and gloss, Food and drink that sells, Video ad hooks and Product
  demo playbook (a demo with no face, with a voice-over). If the person gives you one,
  follow its plan exactly; this guide's rules still hold. If not, mention the one that fits
  once, plainly, never as a push.
- This guide needs something real to work from: a photo of the product, or for a digital
  product its real cover or screen (§10). It is the truth, and every picture is made
  from it.
- What Oztend makes here: a hero picture of the product from its photo, and a short clip
  from that picture. Clips can be joined into one ad with `join_clips`, for free.
- What it does not do from here: trim a clip, change its speed, grade its colour, put
  words over a clip, or post the ad. Say so with the ideas, not at the end.

## 2. The photo and the facts

Ask one question at a time, and only for what is missing. No answer yet is never a yes.

1. **The photo.** If they say "my product", look in `get_my_context` first: a saved
   product may carry a `file_id`. It brings the picture and the name, not the facts.
   Otherwise add the photo the way the hub's Files section says. Ask for the sharpest
   one they have: the whole product, plain light, a clean angle, and nothing else in it
   (no receipts, no people, no other brands). Every check compares to it.
2. **The facts.** What it is, who it is for, and one or two things that are true about
   it, in their own words. If they keep a product fact sheet, ask them to paste it. Every
   idea rests on these, and on nothing else.
3. **Its real size.** In their words or numbers (the Products page box is Dimensions or
   size). A volume or a weight is not a size: a bottle's millilitres don't say how tall
   it is. If they don't know, say the size you will assume.
4. **Where the ad will run.** That sets the shape: tall for phone feeds, square or wide
   elsewhere.
5. **Their brand,** if the ad carries it: the colours as hex codes and the logo as a
   picture. The connector can't read them from the Brands page, so ask.

Ask once, too, for any words to avoid, any claim they may not make, and what they want
people to do (the call to action). Note them before the first idea.

Choose the rest yourself and say so in one line the person can change: one hero picture
first, then one short clip from it, no music.

## 3. Four ideas that really differ

Talking costs nothing. Offer four ideas in one message, each short enough to judge at a
glance. Four takes on one idea are one idea: change what the ad is about, not the props.
If a competitor's product could be swapped into an idea and nothing breaks, the idea is
too general: tie it to this product's facts.

Draft more than four in your head, one from each angle below and others (problem then
answer, a feature up close, the old way beside the new, the maker's story, a bold line, the
unboxing, behind the scenes; praise or a deadline only from real facts). Rank them on how
well they fit the buyer, how much they belong to this product, how much they differ, and
the proof behind them. Show the best four, never two from one angle.

| angle | what it shows |
|---|---|
| The hero | The product alone, large, on a dark or bold stage, lit like something precious. |
| The moment | The product in the one moment it is for: the first sip, the click, the morning it saves. |
| What it is made of | The product among what goes into it, taken from the facts: the fruit, the leather, the grain. |
| The change | Life before it and after it, or the plain photo turning into the ad. |
| The turn | The product turning once on a plain stage and coming back to face us: a loop for a shop page. |

For each idea, write:

- **A name**, two or three words.
- **The idea**, in one line.
- **The hero picture**: what is seen, where, and the light.
- **The movement**: what happens in the clip, in one line.
- **The fact it rests on**, in the person's own words.
- **Who it speaks to**, and where it fits best.
- **What it tests**, as one question ("does the moment sell better than the hero?").

Then ask which one, or which parts of two. If an idea needs an ingredient, a result, a
number or a promise the facts don't hold, drop it and say why.

**An unreal idea is done fully** (a bottle on a cloud, a shoe in a river of light): one main
unreal thing and two to four smaller ones that serve it, while the product itself stays
photographic and exact. Half-hearted strangeness reads as a mistake. It suits bold brands;
for an everyday or homely one, say it may not fit.

## 4. What each picture is for

Send the product photo first. When more pictures go with it, give each one job in a short
line, in the order sent, and point at each by the name its field's help gives (often
@Image1, @Image2):

> @Image1 is the product, exact: its shape, colour, label and lettering. @Image2 is the
> logo, exact, printed small on the box lid. @Image3 gives the light and colour only, not
> its objects or its layout.

- A style picture may be the person's own past ad or a mood picture. Never another
  brand's product or ad: the model copies its products and marks.
- When a picture and the words disagree, say which one wins.

## 5. Write the prompts

Once an idea is picked, write the hero picture's prompt in five parts, in plain sentences.

1. **The product, exact.** Point at the photo: "The exact product in @Image1: the same
   shape, colour, label and lettering." Never describe the product in place of the
   photo. If a hand or a stand covers part of it in the photo, say the hand is gone and
   the hidden part matches the rest; then check that part of the label on the result.
2. **Its size and its hands.** Give the size against something beside it at the same
   distance from the camera: a hand, a cup, a phone. Held, the fingers wrap behind it,
   the thumb sits in front, the label still faces us, and its weight shows in the wrist.
   Never grow the product to fill the frame; bring the camera closer instead.
3. **The set.** Where it stands: a surface, a background, and what is around it, from the
   idea.
4. **The light and the surface.** Where the light comes from, how hard and how warm, and
   what it does to the product's surface (the table below).
5. **The air and the camera.** Anything in the air (dust, mist, drops), how high the
   camera is, how close, and how much is sharp. The whole product stays sharp. Describe
   the look; never name camera gear.

End with one short line for the failures that matter here, such as no extra objects, no
added words, and nothing changed on the product.

| surface | say what it does | reject a result where |
|---|---|---|
| Clear glass | What is seen through it, bent; a thicker base; thin bright edges | It is a solid block with nothing seen through it |
| Frosted glass or plastic | A soft glow through it, soft highlights | It looks chalky, or crystal clear |
| Shiny metal | What it reflects: the room, a window, a strip of light | It looks like flat grey paint, or white glare all over |
| Brushed metal | Fine lines one way, long soft highlights | It is a mirror, or deeply scratched |
| Paper label | It wraps round the curve, the print crisp | It sits flat on a round bottle, like a floating sticker |
| Card or kraft box | Fibres, crisp folds | It shines like plastic |
| Fabric | The weave close up, folds that fall from the seams | It looks rubbery, the creases painted on |
| Leather | Grain, stitching, its thickness at the edge | It looks like smooth plastic |
| Liquid | How thick it is (pours like water or like honey); its top level with the ground | Drops hang still with nothing moving |
| Food | Moisture, crumbs, steam only when hot | It looks plastic, or too perfect |
| A black product | Shaped highlights along its edges, a deep black | The black turns grey and flat |
| A white product on white | A soft shadow where it sits, a faint edge | It vanishes into the background |

The clip's prompt is short: what moves, how the camera moves and why, and one sound if
the model makes sound. One action and one camera move. `video-director` has the rest.

Show both prompts to the person before any price. A change to the words is free.

## 6. Words on the picture

- The words are the person's own. Offer two or three short choices only when they ask.
- One message per picture: a headline of a few words, at most one supporting line, and
  the call to action they gave (the Products page's Primary CTA, the Brands page's
  Default CTAs). Prices, dates and phone numbers only as they gave them, and current.
- **Exact words in the picture:** every word in quotes, spelled exactly, with where it
  goes. A recipe with a place for words (Advert set has Headline, Supporting line and
  Button words), or an engine that is `good_with_words`.
- **Words added later** in their editor: ask for one calm, even-toned area that belongs to
  the scene (a plain wall, a clear sky, a smooth tabletop), never "empty space" or "white
  space", which paints a flat band. Banner shoot leaves such room.
- **No words at all:** say nothing about words, beyond "nothing added to the product".
- Read every letter of the result. A misspelt word fails the picture: mend it with the
  editing tool that changes a picture as described, or Edit text in the website's Image
  Editor.
- Write in the language their buyers read. Don't translate a line without asking.

## 7. Check for clashes before any price

Read the prompt once for words that fight each other. Each clash costs a take; fixing it
in the words costs nothing.

- **Light:** studio light and low evening sun together; hard noon sun and soft cloudy
  light; sharp daytime shadows in a night scene.
- **Camera:** from above and at eye level; very close and the whole room; the background
  soft and everything sharp.
- **Set:** a plain white background and a kitchen behind; resting on the table and
  floating.
- **Product:** held in a hand and "nothing else in the frame"; a size the facts don't
  support.
- **Words:** a headline asked for and "no text"; more words than the space holds.
- **Recipe:** an answer that argues with the recipe's own look in its `preview`.

## 8. Choose how it is made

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
  two close in layout, the product sitting where it sat and as large as it was: when
  they differ too much, the middle melts, jumps or invents things.
- **The turn.** A model that takes a first and a last frame, with the same front picture
  as both, and a photo of the back as a reference if it takes one; or Pixelcut - Looping
  Video with Movement Full spin. The back is invented unless they send a photo of it.
  Test one before promising it.
- **A longer ad.** Two or three clips from the same hero picture, one action each,
  joined with `join_clips` as the `short-film` guide says. Free.

## 9. Price, and one test first

- Give the person the plan as numbered steps: the hero picture, then the clip.
- `quote` the hero picture, one take (`spend-smart` says when more pay). The clip works
  from a picture not made yet: say so, don't guess its price, and quote it once the
  picture is there.
- When a quote carries `adjustments` or `notes`, say them with the price, as the hub
  says. A yes to the idea is not a yes to a price.
- Make the hero picture first and show it beside the person's photo. Ask one thing: is
  the product right, in shape, colour, size and label? If this app lets you see
  pictures, compare them yourself first. Only then quote the clip, one, and show it.

## 10. Digital products

An e-book, a course, a template, an app, a song release, a ticket, a membership.

- The "photo" is something real: the cover, a real screenshot, the event's own poster.
  Never invent what is inside: pages, lessons, screens, prices or results.
- The angles still work. The hero: the cover as an object, a printed book on a desk or a
  phone showing it. The moment: the buyer using it, such as a tailor in Aba following a
  pattern guide on her phone at her sewing table. What it is made of: only the real
  chapters or tools from the facts. The change: never a result or an earning.
- Models redraw what is on a screen and garble small words. Show the cover rather than a
  busy page, keep screens large and simple, and check every word. Or leave the screen
  plain, and the person puts their real screenshot in with their own editor.
- In a clip, keep screens dim or soft: moving screens fill with invented words.

## 11. When a result is off

Change one thing, quote again and ask again. Every fix is a new job at its own price. In
an edit, say what stays: "keep the composition, product, framing and scene identical; only
change the light". Make every version from the original, never from another version.

| what the person sees | what to change |
|---|---|
| The product changed (shape, colour, label) | Check the photo went in as a file, in the product's blank. Keep only its plain name and brand in the words. Ask for a sharper, front-on photo. |
| The label is warped where a hand was | Ask for a photo with nothing covering the product. Or mend that part with an editing tool. |
| It is the wrong size in the hand or the scene | Give its real size against something beside it, at the same distance. Take out words that make it big. |
| Glass, metal or fabric looks fake | Say what the surface does: what is seen through it, what it reflects, the weave (the table in §5). |
| Extra things appear in the scene | Say what is there and nothing else. Name the extra thing in the closing line. |
| Words are misspelt | Fewer words, exact in quotes, an engine good with words. Or mend just the words. |
| Two lights or two places at once | The clash check (§7): keep one. |
| The idea doesn't come through | The idea is the problem, not the prompt. Go back to the four ideas before spending more. |
| The change clip melts in the middle | Make the opening and closing pictures closer in layout. Or open on the hero picture alone. |
| The product bends or wobbles as it moves | Ask for a small move: the camera circling a quarter of the way round a product that stays still, across the whole clip. |
| It looks like every other ad | Change the angle of the idea, not the light. Try another of the four. |
| The shape is wrong for the feed | Quote again in the right shape, or use the editing tool that reshapes a clip. |
| It was refused for what it shows | Say so plainly. Don't reword it to get past the refusal. |

## 12. Handing over

- Give the picture and the clip as links, one line each, with previews if this app can.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Say what is left for them: music they have the right to use, words over a clip, how to
  buy, and posting. Everything made is in their Oztend library.
- Offer one next step: another of the four ideas, from the same photo.

## 13. Honest ads

An ad holds only what the person gave you and can back. Watch for these traps, in the
ideas, in the words on the picture and in a voice line:

- Reviews, ratings, testimonials, customer counts, awards, seals, certifications or
  "as seen on" logos they didn't give you.
- Scarcity or a deadline that isn't real: "only a few left", "ends tonight", a countdown.
- Delivery, returns, guarantees, discounts and prices other than as they state them now.
- Beauty and wellness: how it looks and feels, never what it cures or treats, and no
  made-up before and after as proof.
- On a pack or label: a registration number, ingredients, net weight, batch and expiry come
  from the person or stay as blank boxes. Never invent a registration, a seal or a health
  claim.
- Earnings or results promised for a course, a trading tool or a business tool.
- A made-up person shown as a real customer. Say a picture is AI-made where the platform
  or the law asks.

Rules differ by country. For food, medicine, alcohol, money or children's products, the
person checks their own country's advertising rules.

## Never

- Never change what the product is: its shape, colour, size, label or what comes with it.
- Never describe the product photo in words instead of sending it.
- Never copy another brand's ad, logo or look, or put a real person in the ad without
  their clear yes.
- Never make the clip before the hero picture is agreed.
