---
name: spend-smart
description: Use when the person wants the same result for fewer credits, asks which way is cheaper, plans a project with several paid steps, or is about to pay for a bigger or sharper version of a take. Covers thinking in the cost of a kept result rather than the price of one run, where credits leak (spare takes, footage nobody sees, paying a model for what a free tool does), a quality bar for each shot, settling each decision where it is cheapest, the cheapest test that still tells you something, drafting first or going straight to the final decided from the quotes, choosing the finish by what the take shows, mending before making again, many versions of one ad, offering routes once, the traps a quote doesn't show, a spend plan before and a receipt after, and trying a model you haven't used. Not for the money rule itself, refusals or files (use oztend), mending what is wrong inside a take (use fix-a-take), or planning and writing shots (use video-director).
metadata:
  version: "1.1.0"
  updated: "2026-12-20"
---

# Spend smart

One run is rarely what costs too much. Paying for it four times is. What a result really
costs is the price of one try times the number of tries until one is kept. So there are two
ways to save: a cheaper try, and fewer tries. Most of the waste is in the second.

This guide decides which steps to pay for, in what order and at what size, so that each
kept result costs as little as it can at the quality it needs. It never lowers that quality
quietly, and it never makes the person's result shorter, smaller or fewer than they agreed
to, to save credits.

The `oztend` guide's rules hold here: quote first, say what it is and its price, start only
after a yes, a new `retry_key` for each job. If it isn't loaded, read it with `get_guide`,
topic `oztend`. Mending a take is `fix-a-take`'s job and writing a shot is
`video-director`'s. This guide decides what to spend on them.

## 1. Before you start

- Don't ask for a budget. `get_account` gives the balance and this app's limits, and each
  quote's `affordable` says whether that job fits.
- Ask only what changes the spending, and only if the person hasn't said: where it will be
  seen, and which shot or picture matters most.
- Size is the biggest lever on price. Match it to where the result will be seen: a phone
  feed rarely needs the largest size on a model's list; a big screen or a paid placement
  may. Say the size you chose and why, in one line the person can change.
- A picture shown in a small window, letterboxed, or under a heavy look (thick grain, a strong
  filter, a posterised or photocopied style) shows nothing a larger size adds. Choose the
  smaller one there.

## 2. Where credits leak

Eight places, the costliest first:

1. **Exploring at full size.** Trying ideas at the final size and length, when a small
   test would have answered the same question. A still costs a small part of what a clip
   costs: settle ideas in stills, never in video.
2. **Footage nobody sees.** The price follows the seconds made, not the seconds shown. A
   clip made long and mostly cut away costs many times its screen time. Make each shot
   about twice the time it fills on screen, enough to choose the cut, never many times it.
3. **Spare takes.** "To choose from" and "just in case" are not reasons. One take a shot;
   suggest another only for a fault on `fix-a-take`'s list. A take that might look nicer is
   not a fault: another is the person's call, at its own price.
4. **Paying for the next step before this one is right.** A clip made from a still nobody
   checked. A finish bought before anyone looked at the take.
5. **A line that harms what must not change.** Spray across a label, a hand across a face,
   a spin that hides the shoes being sold. Every take carries the damage. Keep liquids,
   mist and hands off a label, and say the label stays exactly as in the picture.
6. **The whole thing again to fix one part.** A new take where a trim, an edit or one new
   shot would do (section 8).
7. **Paying a model for what a free tool does.** A push-in, a pan, a shake or a closer
   framing of a clip: the website's Video Editor makes them free (Quick move, Reframe).
   Joining clips (`join_clips`), `check_clip` and `cut_frame` are free too.
8. **The wrong route for the job.** A ready-made recipe where one hand-built step does the
   same, or many hand-built steps where a recipe does it in one. When both fit, quote both.

One leak is closed by design: `start` runs exactly what its quote priced. Read the quote's
`adjustments` and `notes` all the same. They say what Oztend chose for you, and a size or a
length set there is part of what the person pays for.

## 3. A bar for every shot

Settle what a shot must achieve first; its price comes second. The bar is set by where
it will be seen and what it is for, never by the balance.

| Bar | What it is | How to spend |
|---|---|---|
| Star | The shot the piece rests on: the product's hero shot, the face that carries the story, the opening of a paid ad | Spend for the best result. Save around it, not on it. |
| Standard | Most shots. They must be clean and right, not the finest possible. | The cheapest route that passes the check |
| Sketch | Tests, stand-ins, a run-through, an idea check | The cheapest thing that answers the question |

- Give each shot its bar in the plan, in one word. If you can't tell, ask. A shot that a
  face or a product has to carry is a Star.
- A cheaper model is a trade. Name the saving and the loss, and let the person
  choose. Never switch models quietly to make a plan look cheaper.
- Test cheap, keep at the bar. A sketch shows what works; the version kept is made at that
  shot's own bar. Never hand a sketch over as the finished thing.
- When the balance can't reach the bar, say so plainly and offer the choices: fewer shots,
  fewer versions, a shorter piece, or the same model at a smaller size, before a weaker
  model. The person chooses. You never trim their result for them.

## 4. Settle each thing where it is cheapest

Each decision has a cheapest place to be settled. Settle it there, and pay for the next step
only once it is right.

1. **Words**, free: the idea, the shot list, the lengths, the script, the prompts.
2. **The look, in a still**: the character, the place, the product (`character-lock`,
   `scene-plates`, `product-shoot`).
3. **The opening picture**: one first frame for each shot, with the framing, the light and
   any writing right.
4. **The movement, small**: a test from that first frame (section 5).
5. **The finish**: the kept take made bigger or sharper (section 7).
6. **Repair**: a good take mended (section 8).

- A wrong face or a smudged label is a picture fix. Found in a finished clip it means a new
  take, and a new take may not even fix it.
- Spend more care on what everything else reuses: the character's reference, the product
  picture, the set's plate. Every later step leans on them.
- Never pay for movement before the still is right. Never pay for a finish before the
  movement is right.

## 5. The cheapest test that still tells you something

A small test can show the camera's path, the framing, the timing, whether the action reads,
who stands where, whether the speech fits the length, and whether the product survives the
move. It can't show skin, fine texture, small writing or sharpness. Judge it only on what
it can show, and tell the person that too.

- **Make the test a shot the film needs,** the hardest one, small. A test clip that no cut
  will ever use pays for an answer and nothing else.
- **Test from the picture you will keep.** A small take that opens on the approved first
  frame, or uses the same references, predicts the bigger one well. A small take from words
  alone tests the words, not the picture: the bigger run will be a different shot.
- **Ways to test small**, as `get_details` lists them for the model:
  - its own draft, where it has one (section 6);
  - a smaller Size from its list, on the same model, from the same first frame;
  - a cheaper model, to test the idea or the wording only. Its take can't stand in for a
    Star shot made on the model that will make the keeper.
- Test at the real length when the question is the timing, or when the fault comes late in
  the clip.
- On a model with a Repeat number box, keep the number of a test you liked, with the same
  words and files, when you make it bigger. It may come back close. Treat it as a new take
  until you have seen it.
- One test at a time, with a `count` of one. If the person wants to choose between
  versions, make them at test size, never at the final size.

## 6. Draft first, or straight to the final

Seedance 2.5 can draft. Its Draft first box makes a quick small version of the real shot.
Its mode for finishing a draft (`get_details` names it) takes that draft in its Draft
field and makes the same take at its finishing size: the same movement, the same timing.

- The draft goes in as an earlier result: `get_details` lists the field under
  `earlier_results`, with `kept_days` for how long a draft can still be finished. The
  `result_id` comes from `check_jobs`.
- The finish has one size. Anything larger is a straight run, and a straight run is a new
  take.
- Drafts are for new shots, not for its Edit or Extend modes.

Decide from the quotes, not by habit:

- Quote one draft, and one straight final at the size and length wanted. A finish needs
  its draft before it can be quoted, so until then plan with the straight final's quote at
  the same size and length, and quote the finish itself before it starts.
- The sum, over the tries a shot is likely to take: drafting costs that many drafts plus
  one finish; going straight costs that many finals. Drafting wins once the tries are more
  than the finish's price divided by the gap between a final and a draft.
- In plain words: a shot that tends to land first time (an approved first frame, wording
  already proven) goes straight. A shot you expect to take more than a try or two is
  drafted first.
- Tell the person both routes with their quoted prices, and which one you suggest and why,
  in a line. Never turn a guess at the number of tries into a price.

A model with no draft: test from the first frame at a smaller size, then finish the take
you kept by upscaling it (section 7). That keeps the very take. Running the same words
again at full size makes a different one.

## 7. Choose the finish by what the take shows

When a small take is right, look at it closely before choosing how to finish it.

**Look first.** `cut_frame` the clip at the start, the middle and the end, and look at the
face, the hands and any writing at full size (`get_file` gives a preview). If this app
can't open pictures, ask the person to pause there and zoom in. If it is broken in the
take, no finish will mend it: go to section 8.

| What the take shows | Finish | Why |
|---|---|---|
| Right but soft; large shapes, a wide view, a product with big lettering | Upscale the take itself: Video Upscale, Topaz - Video Upscale, or the Enhance / Upscale tool | It keeps the take exactly, every frame and the sound |
| A face close up, or small writing that must be read | Make the take at a middle size from its first frame, then upscale that one; or finish its draft | An upscale can't bring back detail the small take never had |
| A Seedance 2.5 draft whose exact performance must be kept | Finish the draft | The same take, drawn again at the finishing size |
| A size larger than a draft's finish | A straight run at that size | A new take: it may differ |

- An upscale is priced on the clip it works on, so quote it once the take is done.
  Video Upscale keeps the shape and cuts nothing off.
- The Enhance / Upscale tool has a "What to keep exactly" blank: choose faces or the
  product when the shot is about one.
- For pictures, an upscaler with a Creativity or Generative setting draws detail anew, and
  on a face that changes the person. Keep those for products and lettering; for a face,
  choose a plain upscale.
- After any finish, `check_clip` the result: the length and the size (`seconds`, `width`,
  `height`) are what was paid for, it has sound if it should, and it doesn't open on a
  blank frame. Then hand it over.

## 8. Mend before making again

A good take with one fault is mended, not made again. `fix-a-take` has the ladder: cut
around it, fix what the model was given, edit the take, change the shot, and only then a
new take of that shot. The money side of it:

- Cutting a fault off the start or the end is free, in the person's own editor. It comes
  first.
- An edit is not always cheaper. On a short clip it can cost more than a new take. When
  both could work, quote both and let the person choose by the price.
- A clip that is right but the wrong shape for another screen is reshaped, not remade: the
  Reframe Video Edit tool, or VEED - Reframe for a wide clip of someone speaking that must
  come back tall.
- Make it again only if the root fault is in the performance or the camera. Then make
  that shot only, and test it small first. Give it about twice the time it must fill: a
  gesture often plays slower than written, so a re-run cut tight fails the same way.

## 9. Many versions of one ad

Ads and posts run on other sums. The unit is a usable version, not a perfect shot, and
no one can tell beforehand which version will win.

- Test the opening first, and cheapest: the first moments decide whether anyone watches.
  Write several openings in words, which is free, make them at test size, keep the ones
  the person picks.
- Each version changes one thing: the opening, the voice, the place or the person. Then
  you learn what worked.
- Make again only for a defect (a broken hand, a warped product, a wrong word), never for
  taste. A version that is clean and correct ships.
- Reshape an approved version for other screens rather than making it again (section 8).
- Make each version from the original, never from another version: copies of copies drift.
- Make the winner at its bar.
- For one person saying a few lines, quote a ready-made recipe against a hand-built route
  (a still, a voice, a talking clip) and pick whichever clears the bar for less. The
  craft is in `ugc-ad`.

## 10. Routes, offered once

- When more than one route fits, give each as what it makes and what it costs, the free one
  said to be free, your suggestion first with its reason in a line.
- Once the person picks a route, keep to it for this chat; don't ask again which route.
- A chosen route is not a yes to a price. Every job on it is still quoted, and starts only
  on the person's yes to that price.

## 11. Traps a quote doesn't show

- **A timeout is not a failure.** After a timeout or an unclear answer, call `start` again
  with the same `quote_id` and the same `retry_key`, as the `oztend` guide says. A new key
  can make the job twice.
- **A setting can multiply the price.** A top quality tier, a high-detail pack, a larger
  polygon count, a longer length, more takes. Quote again after any change, and say what
  the change added.
- **A set is many jobs.** An angle tool makes one view a run, so ten views are ten jobs; a
  set of versions is a job each. Say how many jobs the set is before the first one.
- **An old quote.** A quote holds its price only for a short while. Past it, quote again.
- **A request is not a go-ahead.** A plan shown, lyrics agreed or facts given are never a
  yes to a price.

## 12. The spend plan and the receipt

**Before a project with several paid steps**, write a spend plan, one row a step:

| # | Step | Model and settings | Bar | Price | Why this route |
|---|---|---|---|---|---|
| 1 | Zainab holding the zobo bottle, the still every clip opens on | the picture model, its shape and size | Star | from its quote | Every later step leans on it |
| 2 | Shot 1, a small test from that still | Seedance 2.5, Draft first | Sketch | from its quote | The pour is hard; it may take tries |
| 3 | Shot 1, the finish of the kept draft | its finishing mode | Star | quoted once the draft is there | The same take, at full size |

- A step whose input doesn't exist yet can't be quoted yet. Say so in its row, don't guess
  its price, and quote it as soon as the input is there.
- Say which steps most often need a second try. Each try is its own price again.
- Give a total only when the person asks: the sum of the quotes, exactly, with the steps
  not yet quoted named as left out.
- Mark where you will stop and show them: after the still, after the first test.
- A yes to the plan is not a yes to any price. Each step is still quoted and agreed.

**Before each paid step**, one line: what it is, which model and size, the price from the
quote, and why this route. "A small test of shot 1 on Seedance 2.5 from the approved still,
as a draft: [credits from the quote] credits. If it's right, we finish this exact take.
Shall I start it?"

**At the end**, a receipt, read from `get_spending` or from `check_jobs`: each charge
beside its quote, what was given back, and what was kept. If you quoted the straight route
at the start, show it beside what was spent. Then say what to reuse next time: the stills,
the first frames, the voice, the wording that worked.

## 13. A model you haven't used

- Read its `get_details`: what it takes, its sizes and lengths, whether it has a draft or
  a Repeat number.
- Quote it on the person's real job beside the model you would otherwise use.
- With the person's yes to its price, one test at test size from the same first frame,
  judged by the same check as the other.
- Judge it by the kept result: its price and how often it lands, for this kind of shot.
  Then it is a Star model, a Standard one, one for tests only, or not one for this job.
- Take what `get_details` says as the whole truth about it. Add nothing from memory.

## 14. Never

- Never start a step the person hasn't agreed to at its price, however small.
- Never make a result shorter, smaller or fewer than the person agreed to, to save credits.
- Never move to a cheaper model, size or route without saying what it gives up.
- Never hand a test over as the final.
- Never offer spare takes to choose from. Another take for taste is the person's call, at its
  own price.
- Never pay for a finish before looking at the take.
- Never turn a guess into a price, and never repeat another site's prices or offers.
- Never switch models or reword a refused job to get it through. A refusal is a stop.
