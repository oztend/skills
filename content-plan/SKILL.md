---
name: content-plan
description: Use when the person wants a run of short posts planned for their brand or product over a week or a month, and made on their Oztend account one post at a time. Covers the brand card, the customer's own words, a plan with a hook, beats, a next step and the footage for each post, mixing formats, two hooks to test, restyling the person's own clips, where words sit on a tall screen, the post text, a log, and learning from the posts that did well. Each post is quoted and agreed on its own, and nothing is posted for the person. Not for one creator-style ad (use ugc-ad), one story ad in parts (use commercial), a set of product pictures (use product-shoot), thumbnails (use thumbnails), or one quick clip (use oztend).
metadata:
  version: "1.0.0"
  updated: "2026-12-19"
---

# Content plan

A good feed is planned, not made in a rush each morning. This guide writes down the
brand once, gathers how customers really talk, plans a week of posts, then makes each
post on the person's Oztend account one at a time, with the post text ready to paste.
The person posts. Oztend never does.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Each kind of post
has its own guide (section 4); this one plans the run, writes the words around the posts
and keeps the log. `spend-smart` has the spend plan and how to spend less per kept post.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so; the plan and the post text are still free.
- What Oztend makes here: each post's clips and pictures, a restyle of a clip the person
  filmed, captions on a clip, a clip reshaped for another screen, and clips joined with
  `join_clips`, which is free.
- What it does not do: post, schedule, trim a clip, or cut out pauses and filler words.
  On the website, Campaign Director plans campaigns and keeps posts on a calendar; the
  person can use it there. From this chat you can't reach it, and you never post.
- **The money rule, for a whole week.** The plan is talk, and free. Every post is made
  only after its own quote, its own price said, and the person's yes to that price. A
  budget the person gives ("keep it under this much a week") is a ceiling to plan inside,
  never a yes. "Go ahead with the week" is a yes to the plan, not to any price. There is
  no daily allowance that starts posts by itself.

## 2. The brand card

Write it once and reuse it for the whole chat. Look in `get_my_context` first: saved
products, characters, influencers, voices and places fill much of it. A saved brand comes
back by its name only, so ask for its colours, its logo file and the words it uses and
avoids. Ask one question at a time for what is missing, at most three before you show the
card.

| field | what goes in it |
|---|---|
| Brand | The name, and what it sells in one line |
| For | Who buys it: age, place, what their day looks like |
| Goal | Followers, messages, sales or sign-ups. One comes first |
| Tone | Three words the person chooses |
| Where | The apps they post on, which set the shapes |
| Never | What must never be on screen: people, rivals, claims, topics |
| Language | The language or languages of the posts |
| Saved | The products, characters, influencers, voices and places that already exist |

Show the card back in a few lines, and change anything they correct.

## 3. The customer's own words

The best hooks are sentences customers already said. Ask the person for a few, from
places they are allowed to read: their own reviews, comments on their own posts, buyers'
messages, or public reviews they have read themselves. Never collect anything from other
people's profiles, and never gather names or contact details.

Sort what they give into a small map:

| the trouble | the wish | the doubt |
|---|---|---|
| "My hands crack every harmattan." | "Soft hands by Sunday service." | "Will it leave grease on my phone?" |

Each line becomes a hook, a line in a script, or a post that answers the doubt. With no
words to hand, ask five questions instead: who buys it, and what were they doing just
before they needed it? What did they try first? What nearly stops them buying? What do
they say after? What would they tell a friend?

If the person has studied ads in their market, an angle that many brands keep running is
an angle the market answers. Take the angle only, and write it from this product's own
facts. Never copy another brand's words or pictures.

## 4. The plan

A week by default; a month is four weeks, each one planned, shown and agreed in turn.
Each post is one row:

| day | format | hook | three beats | next step | made from | code |
|---|---|---|---|---|---|---|

- **Hook**: readable in one glance, ten words or fewer, from the customer-words map where
  possible.
- **Three beats**: what happens after the hook, one line each.
- **Next step**: what the viewer should do, said softly.
- **Made from**: the person's own footage, a saved product or character, or new clips.
- **Code**: a word or code that changes per post, said in the next step ("ask for
  SUNDAY"), so the person can tell which post brought people in.

Mix the formats so the feed doesn't repeat itself. Each has a guide that makes it:

| format | made with |
|---|---|
| A creator talking about the product | `ugc-ad` |
| The person's own clip, restyled | section 6 |
| The product at work, one striking moment | `product-concept-director` |
| A set of pictures or slides | `product-shoot` |
| A common question answered, with a voice and no face | `faceless-explainer` |
| A short story ad | `commercial` |
| A cover picture for a longer video | `thumbnails` |

**Two hooks per post** where the post is worth testing: the same body, two openings.
`ugc-ad` shows how to make both for little more than one ("two hooks, one body").

Show the plan as a table. Approval of the plan approves the plan and nothing more.

## 5. Make each post

- One post at a time. For each: read its guide, `quote` it, tell the person what it is
  and its price, wait for the yes, `start` with a new `retry_key`. A post whose files are
  not made yet can't be priced yet: say so, and quote it once they exist.
- Put the ready quotes for a day in one message if the person likes, each with what it is
  and its price, and ask once. Start only the ones they agree to.
- Check every result against its row: the hook in the first two seconds, the product
  right, the length (`check_clip`), the words on screen spelled right and in the safe
  area (section 7).
- A real defect earns one new take, quoted and agreed like any other. If that fails too,
  stop and tell the person what is wrong instead of spending on in a loop; `fix-a-take`
  has the mending.

## 6. Restyle the person's own clip

- Only the person's own footage, or clips they have the right to use. Another creator's
  post is never the source, and never fed in as a style to copy. A style the person
  admires is written in words: its rhythm, its colour, its energy. Never its content.
- A clip where someone speaks keeps their own voice only where its sound is put back:
  HappyHorse - Video Edit or Wan 2.7 - Video Edit with Audio setting Original (`find` with
  `makes` `video` and the word edit), or the Video Editor and Ditto Studio on the website.
  Other modes that take a clip to change, such as Seedance 2.5's, make new sound or none:
  use them for clips with no speech. The person's clip is the master.
- Say what stays: the speaker's face and words exactly, every action, the timing, the
  framing. Say what may change: the place, the light, the colour, the look, only
  inside the movement that is already there. No new shots, no new angles.
- An edit keeps the clip's own timing. Pauses, filler words and slow openings are cut in
  the person's own editor before the clip comes in, with the strongest line first.
- Footage longer than the model takes: the person cuts it at a sentence break. Restyle
  each piece with the same words and pictures, open each later piece on its first spoken
  word with no new opening, then join them with `join_clips`.
- Giving a model one clip only as a style guide and another as the content is not proven
  on Oztend. If the person wants to try it with a style clip they own, test a short piece
  first and say it may not hold.

## 7. Words on screen

- Captions: `find` the word captions for the step that adds them to a clip, and keep one
  caption look for the whole week. Read them against the spoken words before handing over.
- **The safe area.** On a tall screen the app lays its buttons, the account name and the
  post text over the top and bottom of the picture. Keep words, faces and the product in
  the middle: as a habit, clear of about the top eighth and the bottom fifth. Each app
  differs and changes its layout, so check the app's own guide.
- Another shape for another app: reshape the clip (`find` the word reframe), don't make
  it again.

## 8. The post text

For each post:

- **A title**: the hook said another way, short.
- **A caption** of one to three lines: the hook again, one true detail, the next step
  with the post's code.
- **Three to five tags** that name the product, the place or the problem. No tag soup.

Habits for ad text, wherever it runs:
- Put the point in the first few words. Apps show only the start of a caption before
  "more", and a headline has room for a few words only. Each app sets its own limits and
  changes them: check the app's ad guide for today's.
- Write two openings for an ad's text too, to test.
- Never ask the viewer about something personal ("Are you overweight?"), never promise
  income, never show a health before and after. Apps refuse those, and they are unkind.
- No invented results, numbers, reviews, follower counts or "sold out".

Then run every caption through the read-aloud check in `ugc-ad`. If the person has
written posts before, borrow their words and their rhythm.

Say once, with the first post: where an app asks for a label on AI-made posts, the
person turns it on; and a made-up presenter is never posted as a real customer.

## 9. The log, and what won

Keep a log in the chat, one row per post, and show it at the end of each day of making:

| post | made with | charged | status | code |
|---|---|---|---|---|

- **Charged** is `credits_charged` from `check_jobs`, and `credits_given_back` for
  anything that failed. Don't add figures up unless asked.
- **Status**: planned, made, agreed, posted by the person, or failed.

At the end of the week, ask the person which posts did best, by their own app's numbers
and their codes. For each winner, write one line on why it won: the hook, the angle or
the format. Next week's plan opens with those lines. Make each winner again in other
formats (a picture set, a creator ad, a story ad) and drop what didn't work. Next week is
a new plan, a new yes, and every post its own quote.

## 10. Never

- Never post, schedule, or sign in to an app for the person.
- Never treat a budget, a cap, a plan or "do the week" as a yes to a price. Every post
  starts only after the person's yes to its own quote.
- Never use another creator's post as a source or a style to copy, or copy a
  competitor's words or pictures.
- Never collect people's names, contacts or profiles, and never send messages for the
  person.
- Never invent a review, a result, a number or a follower count, or present a made-up
  presenter as a real customer.
- Never put a real person on screen without their clear yes.
