---
name: product-shoot
description: Use when the person wants a set of pictures of their product made from their own product photo on their Oztend account, such as a clean cut-out for a shop listing, styled scenes, the product in someone's hand, their product put into the layout of a picture they like, or advert layouts with a headline. Covers the few questions to ask (the product's real size among them), planning the set by what it is for, choosing looks from free previews, keeping the product true in size, grip, material and label, reading the prompt for lines that fight before pricing, one test picture before the rest, honest claims, fixing pictures that are off, and handing over. Not for a film or a talking ad (use ugc-ad or product-concept-director), garments or merch carrying a logo (use merch-sheets), a new brand or logo (use brand-identity-director), pictures of a person with no product, a product that has no photo yet, or one quick picture with no set (use oztend).
metadata:
  version: "2.0.0"
  updated: "2026-12-19"
---

# Product shoot

A product shoot turns one photo of the person's product into a set of pictures they can use:
a clean cut-out, styled scenes, the product in use, advert layouts. Every picture must show
the real product, at its real size, with its real label. A buyer gets what the picture shows.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`. Other
guides own the jobs around this one: `product-concept-director` ad ideas and the clip,
`ugc-ad` a creator-style ad, `merch-sheets` garments and merch, `brand-identity-director` a
brand from nothing, `spend-smart` trying looks for less.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things, say
  so before any planning.
- This guide needs a real photo of the product. The photo is the truth about the product, and
  every picture is made from it.
- What Oztend makes here: pictures from recipes, each a finished look with blanks to fill;
  pictures from a model that takes the photo, with another picture to follow if wanted; and
  changes to a picture: the background out, sharper and larger, new light, or a change the
  person describes.
- What it does not do from a chat app: put the pictures on a shop or a feed. The person does
  that.

## 2. Ask little

One question at a time, at most three before you show a plan. Give short choices where you
can. Never ask again what the person already told you. No answer yet means wait; it is never
a yes.

1. **The photo, and the real size.** If they say "my product", look in `get_my_context`
   first: a saved product may carry a `file_id`. Otherwise add the photo the way the hub's
   Files section says. A good photo shows the whole product, sharp, evenly lit, the label to
   the camera. If theirs is poor, say so now: a better photo is the cheapest fix there is. In
   the same breath, ask its size: height, width and depth, or "about as tall as a hand". The
   volume or weight on the label doesn't give the outside size. If they don't know, say the
   size you will assume, and that it is a guess.
2. **What the pictures are for.** A shop listing, a social feed, an advert, or some of each.
3. **The feel.** Clean and bright, warm and natural, bold and colourful, dark and rich, or
   "you choose".

When the pictures carry the brand: `get_my_context` gives a saved brand's name only, not its
colours or logo. Ask for the colours in words, and add the logo as a file.

Choose the rest and say it in one line the person can change: four pictures to begin with, a
shape that suits where they will be shown, the product's name and brand as printed on it.

## 3. Plan the set

Plan a small set where each picture has a job, not many takes of one idea.

| the pictures are for | a good first set |
|---|---|
| A shop listing | The clean cut-out on white. A close look at one detail. The product in a hand or in use. One picture that points out what it does. |
| A social feed | Three or four styled scenes in one look, or one recipe that makes a whole set from one photo. |
| An advert | The product alone, large and striking. A layout with the person's headline. One with a person. |

- Change something real in each picture: the angle, the place, the light or the person. A new
  pose alone isn't a new picture. Keep one colour mood across the set, so it reads as one shoot.
- A listing that shows every side is best made from the person's own photos of each side. A
  made-up back or side is a guess: say so, and never invent printed words on it.
- A picture that points out features uses only what the person told you. Ask for them. Don't
  read them off the pack and guess.
- A headline is the person's own words. Offer one only if they ask.

## 4. Find the looks

- `find` with `kind` `recipe` and plain words: what the product is, where it sits and the
  feel. Words such as bottle, jar, studio, held, hand, poster, headline, set or grid each
  bring different looks. `find` matches whole words, so try more than one form (holds, held),
  and `most` gives a longer list.
- `get_details` gives each recipe's `preview`. Show the person two or three for each picture
  in the plan and let them choose. This costs nothing, so do it before any price.
- The picture blank whose label asks for the product's photo is where the photo goes. Pass
  over a recipe with no such blank: it would draw the product from words.
- Look first for a recipe that makes a set: its `get_details` lists `shots`, each a planned
  picture of the same product in one look. Try `find` with shoot, set, studio, banner, slides
  or advert. One such recipe can be the whole plan for one purpose.
- For the clean cut-out, and for a sharper or relit picture, use an editing tool: `find` with
  `kind` `tool`.
- Room for a headline: asking for "space for text" tends to draw an empty box or panel. Say
  what fills that part instead: a clear sky, a plain wall, a bare stretch of table top.

### Their layout, your product

The person shows a picture whose look they like (an advert, a poster, a shop photo) and wants
their product in it. Both pictures go in as files; neither is ever described in words.

- Use a picture model whose picture input takes more than one picture (`get_details` says how
  many), or the editing tool that changes a picture as described and takes pictures to follow.
- Say which picture is which, what each gives, and what to leave behind:

> The first picture is the product: keep its exact shape, colours, label and size. The second
> picture gives only the arrangement, the camera's height and angle, the light and the kind
> of setting. Put the product where the main item stands in the second picture, at its real
> size, about as tall as a hand. Leave behind everything else in the second picture: its
> product, its words, its logo and any people.

- It is for a look they like, not a copy of someone's campaign. No other brand's product,
  logo, words or people end up in the picture.
- Two pictures and no word on which is which: the plainer one is usually the product. Ask to
  be sure.

## 5. Price the set

Give the person the plan as a numbered list: each picture, its look and where it will be used.

- Before any quote, read each prompt for lines that fight: studio light and a low evening sun
  at once; a close detail and the whole room; a soft background and everything sharp; on
  white and on a beach; the product bigger than its real size. Fix them first.
- `quote` each picture. A change to a picture not made yet (its cut-out, its new light) is
  priced once that picture is there. Say so, and don't guess its price.
- Always send a `shape`, one of those `get_details` lists. When a quote carries `adjustments`,
  say them with the price, as the hub says.
- `count` makes several takes of the same request in one quote. A different scene is a
  different quote. On a recipe that makes a set, `count` makes the first `shots` in order; send
  `shots` to pick which, and give the person the list the quote names, with the price.
- A yes to the plan is not a yes to a price. Put the quotes in one message, each with what it
  is and its price, and ask once. Start only the ones they agreed to.

## 6. One picture first

Make the picture that matters most to the person first, and check it in this order:

1. **Pass or fail.** The product's shape, colour and count, and every word on the label. A
   beautiful picture with a wrong label fails. If this app lets you see pictures, compare it
   with their photo yourself before you ask.
2. **Then the look.** Ask the person one thing: is the product right?

Make the rest when they say it is right. With a recipe that makes a set, quote the first
picture by its own `shots` id, and the rest by the other ids in `shots`. Don't use `count`
for the rest: it starts again from the first shot, and the person would pay for it twice.

## 7. Keep the product true

- The same product `file_id` goes into every quote. Never describe the photo instead.
- **Size.** Give its real size in the words, and put one known thing beside it at the same
  distance from the camera: a hand, a cup, a phone. Never size it against something far
  behind: distance changes size. Close to the camera a small thing looks huge; use that on
  purpose, or keep it back.
- **In a hand.** The product sits in the hand at its real size. The fingers wrap round it, the
  thumb rests where a thumb would, the wrist takes its weight, and the label faces the camera
  because of how it is held. To make it bigger in the picture, bring the camera closer; never
  grow the product. `find` with words such as holding or hand shows models made for a product
  in someone's hand: they take a picture of the person too, and a real face needs that
  person's yes.
- **Its material.** Say what the surface does, and check for what goes wrong:

| Surface | Say | Reject |
|---|---|---|
| Clear glass | Thick at the base, the background bent through it, the liquid's level | Glass you can't see through |
| Frosted glass or plastic | Light passing through softly, soft highlights | Chalky and solid, or clear and glassy |
| Shiny metal: caps, jewellery, pots | It mirrors bright panels and dark edges | Flat grey, or white glare all over |
| Matte plastic: tubs, jars | A soft, even sheen, moulded seams | A wet-looking gloss |
| A paper label on a round pack | Crisp print that wraps round the curve | Words sitting flat on the curve |
| Fabric: wax print, knits, lace | The weave at its true size, folds from seams and weight | Rubbery folds, giant threads |
| Leather: bags, shoes | Fine grain, stitching, wear on the edges | Even plastic, huge pores |
| Creams, oils, drinks | How thick it is, a level surface in a still jar | Drops hanging in the air |
| Food | Real crumbs, steam only if hot, oil only where oil is | Plastic-looking, too perfect |
| White on white, or black | An edge and a soft shadow; controlled highlights | The product lost in the ground, or black gone grey |

- Pick an engine that `works_from_a_picture`, and `good_with_words` when the picture carries
  a headline or the label must read.
- Work from the person's own photo each time, not from a picture made earlier. A made picture
  is one step further from the real product.
- **Changing a picture they like.** Use an editing tool on that picture's `file_id`, written
  the way `fix-a-take` writes an edit: everything that stays (the product's shape, label,
  colour and size, the camera, the setting, the light), then the one change. After a few edits
  in a row a picture softens and drifts: go back to the person's photo, or to the first agreed
  picture, and edit from there.
- Read the label on every result. If the lettering is wrong, say so. Don't pass it on as done.

## 8. When a picture is off

Change one thing, quote again and ask again. Every fix is a new job at its own price.

| what the person sees | what to change |
|---|---|
| The product changed (shape, colour, label) | Check the photo went into the product's picture blank. An engine that works from a picture. Fewer filled blanks. A sharper, front-on photo. |
| The lettering on the pack is garbled | An engine that is good with words. A closer, sharper photo. Or mend it with the editing tool that changes a picture as described. |
| The product is the wrong size, in a hand or a scene | Give the real size; a hand or a cup beside it at the same distance. |
| It floats in the hand, or fingers go through the pack | The grip lines (section 7), or a model made for a product in a hand. |
| Glass looks solid, metal looks flat | The material line for that surface (section 7). |
| The product is too small in the scene | A recipe whose preview shows it large, or the camera closer. |
| An empty box where the headline should go | Say what fills that space: sky, wall, table top. |
| The layout picture's product, logo or words came through | Say what to leave behind from it. Try another engine. |
| Soft and drifting after several edits | Go back to the photo or the first agreed picture. |
| The headline is misspelt | A shorter headline, and an engine that is good with words. |
| The cut-out has rough edges | Cut out the person's own photo, not a made picture. A photo against a plain background. |
| The colour of the product drifted | The editing tool for light and colour, which keeps everything else. Name the true colour. |
| It isn't sharp enough to zoom or print | The editing tool that makes a picture sharper and larger. |
| The shape is wrong | Quote again with the shape wanted. |

## 9. Handing over

- Give the pictures as links, grouped by what they are for, with one line on each. Show
  previews if this app can.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Say what is left for the person: choosing favourites and putting them on their shop or
  feed. Shops have their own rules for listing pictures, and those are theirs to check.
  Everything made is in their Oztend library.
- Offer one next step, not a list. The same set for their next product is the usual one.

## 10. Never

- Never change what the product is: its colour, its size, what comes with it or what it does.
- Never add proof the person didn't give and can't back: reviews, star ratings, awards,
  seals, press or "as seen on" logos, customer counts, before-and-after results.
- Never add urgency that isn't true: "only a few left", countdowns, "ends tonight".
- Never show delivery, returns or a discount except as the person states them.
- Never use medical words for beauty products (cures, treats, heals, clears). Say what it is
  and how it feels. Never promise earnings.
- Never put another brand's logo or product in a picture, from a layout picture or anywhere.
- Never use a real person's face as the model without their clear yes. A recipe can make
  someone up.
- Never describe the product photo, or a layout picture, in words instead of sending it.
- Never make the whole set before one picture is agreed.
