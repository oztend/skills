---
name: product-shoot
description: Use when the person wants a set of pictures of their product made from their own product photo on their Oztend account, such as a clean cut-out for a shop listing, styled scenes, the product in someone's hand, or advert layouts with a headline. Covers the few questions to ask, planning the set by what it is for, choosing looks from free previews, keeping the product the same in every picture, pricing the set, one test picture before the rest, fixing pictures that are off, and handing over. Not for a film or a talking ad (use ugc-ad), a narrated film (use faceless-explainer), pictures of a person with no product, a product that has no photo yet, or one quick picture with no set (use oztend).
metadata:
  version: "1.1.0"
  updated: "2026-12-06"
---

# Product shoot

A product shoot turns one photo of the person's product into a set of pictures they can
use: a clean cut-out, styled scenes, the product in use, advert layouts. This guide says
how to plan the set with the person and make it on their Oztend account.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`.
This guide adds only what is particular to a product shoot.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so before any planning.
- This guide needs a real photo of the product. The photo is the truth about the product,
  and every picture is made from it.
- What Oztend makes here: pictures from recipes, each a finished look with blanks to fill,
  and changes to a picture: the background out, sharper and larger, new light, or a
  change the person describes.
- What it does not do from a chat app: put the pictures on a shop or a feed. The person
  does that.

## 2. Ask little

Ask one question at a time, and at most three before you show a plan. Give short choices
where you can. Never ask again what the person already told you. No answer yet means
wait; it is never a yes.

You must know:

1. **The photo.** If they say "my product", look in `get_my_context` first: a saved
   product may carry a `file_id` you can use as it is. Otherwise add the photo the way
   the hub's Files section says. A good photo shows the whole product, sharp, evenly lit,
   with the label to the camera. If theirs is poor, say so now. A better photo is the
   cheapest fix there is.
2. **What the pictures are for.** A shop listing, a social feed, an advert, or some of
   each.
3. **The feel.** Clean and bright, warm and natural, bold and colourful, dark and rich,
   or "you choose".

Choose the rest yourself and say what you chose, in one line the person can change: four
pictures to begin with, a shape that suits where they will be shown, and the product's
name and brand as printed on it. Ask for the name only if you can't read it.

## 3. Plan the set

Plan a small set where each picture has a job. Not many takes of one idea.

| the pictures are for | a good first set |
|---|---|
| A shop listing | The clean cut-out on white. A close look at one detail. The product in a hand or in use. One picture that points out what it does. |
| A social feed | Three or four styled scenes in one look, or one recipe that makes a whole set from one photo. |
| An advert | The product alone, large and striking. A layout with the person's headline. One with a person. |

- Change something on purpose in each picture: the angle, the place or the light. Keep
  one colour mood across the set, so it reads as one shoot.
- A picture that points out features uses only what the person told you. Ask for them.
  Don't read them off the pack and guess.
- A headline is the person's own words. Offer one only if they ask.

## 4. Find the looks

`find` matches whole plain words, so try more than one form (holds, held). More matching
words rank higher, and `most` gives a longer list.

- `find` with `kind` `recipe` and plain words: what the product is, where it sits and the
  feel. Words such as bottle, stone, studio, held, hand, poster, headline, set or grid
  each bring different looks.
- `get_details` gives each recipe's `preview`, a sample of its look. Show the person two
  or three for each picture in the plan and let them choose. This costs nothing, so do
  it before any price.
- Read the recipe's `blanks`. The picture blank whose label asks for the product's photo
  is where the photo goes. Pass over a recipe that has no picture blank for the product:
  it would draw the product from words.
- Look first for a recipe that makes a set: its `get_details` lists `shots`, each a
  different planned picture of the same product in one look (a studio set, a set of
  slides, a set of adverts). Try `find` with shoot, set, studio, banner, slides or
  advert. One such recipe can be the whole plan for one purpose. If `find` brings none,
  plan the set from single recipes as above.
- For the clean cut-out, and for a sharper or relit picture, use an editing tool: `find`
  with `kind` `tool`.
- Use a picture model only when no recipe fits, or the person wants full control.

## 5. Price the set

Give the person the plan as a numbered list: each picture, its look and where it will be
used.

- `quote` each picture. The product photo exists, so every recipe can be priced before
  anything starts. A change to a picture not made yet (its cut-out, its new light) is
  priced once that picture is there. Say so, and don't guess its price.
- Always send a `shape`, one of those `get_details` lists. When a quote carries
  `adjustments`, say them with the price, as the hub says.
- `count` makes several takes of the same request in one quote, as the hub says. Use it
  when the person wants to choose between takes. A different scene is a different quote.
- On a recipe that makes a set, `count` is not takes of one picture: it makes the first
  `shots` in order, each a different picture. Send `shots` to pick which. The quote
  names the `shots` it priced; give the person that list with the price.
- A yes to the plan is not a yes to a price. Each start still needs the person's yes to
  that quote's price. Keep it light: put the quotes in one message, each with what it is
  and its price, and ask once. Start only the ones they agreed to.

## 6. One picture first

Make one picture first: the one that matters most to the person. Show it and ask one
thing: is the product right, in shape, colour and label? If this app lets you see
pictures, compare it with their photo yourself before you ask. Make the rest when they
say it is right.

With a recipe that makes a set, quote the first picture by its own `shots` id. For the
rest, send the other ids in `shots`. Don't use `count` for the rest: it starts again
from the first shot, and the person would pay for that picture twice.

## 7. Keep the product the same

- The same product `file_id` goes into every quote. Never describe the photo in words
  instead.
- A text blank for the product takes its plain name, and the brand as printed. Leave a
  blank that isn't required empty when the person has no view; the recipe then chooses.
- Pick an engine that `works_from_a_picture`. When the picture carries a headline, pick
  one that is `good_with_words` too.
- Work from the person's own photo each time, not from a picture made earlier. A made
  picture is one step further from the real product.
- To change a picture the person likes, use an editing tool on that picture's `file_id`.
  Don't make it again from the start.
- Read the label on every result. If the lettering is wrong, say so. Don't pass it on as
  finished.

## 8. When a picture is off

Change one thing, quote again and ask again. Every fix is a new job at its own price.

| what the person sees | what to change |
|---|---|
| The product changed (shape, colour, label) | Check the photo went into the product's picture blank. Pick an engine that works from a picture. Leave more of the other blanks empty. Ask for a sharper, front-on photo. |
| The lettering on the pack is garbled | Pick an engine that is good with words. Use a closer, sharper photo. Or mend it with the editing tool that changes a picture as described. |
| The product is too small in the scene | Choose a recipe whose preview shows the product large. |
| The headline is misspelt | A shorter headline, and an engine that is good with words. |
| The cut-out has rough edges | Cut out the person's own photo, not a made picture. Ask for a photo against a plain background. |
| The colour of the product drifted | Use the editing tool for light and colour, which keeps everything in the picture. Name the true colour. |
| It isn't sharp enough to zoom or print | Use the editing tool that makes a picture sharper and larger. |
| The shape is wrong | Quote again with the shape wanted. |

## 9. Handing over

- Give the pictures as links, grouped by what they are for, with one line on each. Show
  previews if this app can.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Say what is left for the person: choosing their favourites and putting them on their
  shop or feed. Shops have their own rules for listing pictures, and those are theirs to
  check. Everything made is in their Oztend library.
- Offer one next step, not a list. The same set for their next product is the usual one.

## 10. Never

- Never change what the product is: its colour, its size, what comes with it or what it
  does. A buyer should get what the picture shows.
- Never add a claim, a rating, an award, a seal or another brand's logo the person didn't
  give you and can't back.
- Never use a real person's face as the model without their clear yes. A recipe can make
  someone up.
- Never describe the product photo in words instead of sending it.
- Never make the whole set before one picture is agreed.
