---
name: oztend
description: Use when the person wants to make pictures, films, music or voice on their Oztend account from this chat, or asks about their Oztend credits, limits, jobs or files. Covers checking the connection, choosing a recipe or model, quoting, getting the person's yes, starting, following jobs and handing over results. Not for editing files on this computer, for general questions about AI media that need nothing made, or for spending on any account other than the one connected.
metadata:
  version: "1.7.0"
  updated: "2026-12-06"
---

# Oztend

Oztend makes pictures, films, music and voice on the person's own Oztend account, paid
for in their Oztend credits. You reach it through the Oztend tools. This guide says how
to use them well.

Keep two voices apart:

- **With the tools, be exact.** Ids, codes, figures and keys are read and sent exactly as
  given. Never guess one, shorten one or make one up.
- **With the person, be warm and brief.** Plain words, the price in credits, what happens
  next. No codes, no ids, no tool names. Each answer's `message` is already written for
  them.

## 1. Check the connection

- In a new chat, call `get_started` first. It confirms the connection, says what this app
  may do (`can`), and gives the person's balance, their limits for this app and the
  guides, each with when to use it. This one is `oztend`.
- When a guide fits what the person asked for (an ad, a product shoot, a character
  that must stay the same), read it with `get_guide` before you plan. It adds the
  craft for that kind of work; the rules here still hold.
- If the Oztend tools are missing, or a call says `not_connected`, the person connects
  Oztend at https://oztend.com/connect. Say so once, plainly.
- If `can` does not include making things, the app was connected to look only. To make
  things, the person connects it again and allows it.
- `paused` means Oztend in chat apps is paused for a moment. Tell the person and try
  later. Don't retry in a loop.
- `slow_down` means too many calls. Wait `retry_after` seconds.

## 2. The money rule

Every job costs credits, and the person decides every time.

1. `quote` the exact job. Nothing is charged. The answer gives `quote_id`, `credits` and
   `expires_at` (a quote holds its price for 30 minutes).
2. Tell the person what it is and its price, in one or two lines, in this shape: "A short
   vertical clip of your product, [credits from the quote] credits. Shall I start it?"
3. Wait for a clear yes to that price. A question, a change or silence is not a yes.
4. `start` with that `quote_id` and a new `retry_key`.

These hold every time:

- Never `start` without the person's yes to that price. A yes to one job is not a yes to
  the next one, or to a dearer one.
- A changed job is a new quote: a different length, size, shape, model, recipe or file.
- `retry_key` is new for each job: 8 to 64 letters, digits, `_` or `-`. After a timeout
  or an unclear answer, call `start` again with the **same** key and the same
  `quote_id`. You get the same job back, never a second one. Never make a new key to
  retry.
- Never quote or start to see what happens. `get_details` says what a thing needs.
- Never round, estimate or convert a price. Say the credits the quote gives.
- If the person's balance is shown, don't do sums with it; `affordable` in the quote says
  whether it fits.
- To make several from one recipe request, send `count` with the quote. Its `credits` is
  the price for all of them, and one yes to that price starts them all.
- If a quote carries `adjustments`, Oztend chose a setting you left out, or left out an
  answer the recipe has no place for. Say what was set in the same breath as the price
  ("square, since you didn't say"), so the yes covers it.

### When the answer is no

Read `code` and do what it says. Give the person the `message` in your own words.

| code | what to do |
|---|---|
| `needs_approval` | The person wants to OK prices this high themselves. Give them `approve_link`. When they say they approved it, call `start` again with the same `quote_id` and `retry_key`. |
| `declined` | They said no on Oztend. Don't ask again for this quote. |
| `set_limits` | The person hasn't set this app's spending limits. Give them `link`. Nothing can start until they do. |
| `over_per_run`, `over_daily` | Above the person's limits. Offer something smaller, or tell them the limit can be raised on Oztend. |
| `not_enough_credits` | Tell them the credits needed and their balance. If there is a `link`, give it: credits are added on Oztend. |
| `account_paused` | Spending on the account is paused. Only Oztend support can help. Don't suggest adding credits. |
| `price_changed` | The price went up or the recipe changed. A new quote comes back: tell the person the new price and ask again. With a `count`, the new price is for all of them. |
| `expired` | The quote ran out. Quote again, and tell the person the price again. |
| `already_started` | It started before. Follow its `job_ids` with `check_jobs`, or its `job_id` when there is one job. |
| `key_reused` | That `retry_key` belongs to another job. Use a new key for this one. |
| `in_progress` | The same start is still going. Wait a moment, then send it again with the same key. |
| `disconnected` | The person disconnected this app on Oztend. They connect it again to go on. |
| `paused` | New jobs are paused on Oztend for a moment. Try later. |
| `unknown` | Something went wrong. Check `list_jobs` before trying again, so nothing starts twice. |

Any other refusal: tell the person the `message` and don't start.

## 3. Choose well: recipes before models

- `find` with the person's own words. Recipes come first. Each carries Oztend's own craft
  (the prompt, the look, the settings), so a few answers give a finished result.
- Use a model (`model:...`) when the person names one, wants full control, or no recipe
  fits.
- To change a picture or a clip the person already has (sharper, background out, an edit
  they describe, new light, the person in a new scene; a clip sharper and larger,
  reshaped for another screen, or stopped on one moment while the camera moves round
  it), use an editing tool (`tool:...`, `find` with kind `tool`). Fill its blanks: `files`
  for the pictures and clips, `answers` for the rest. If its `how_to_quote` names a step
  that comes first, such as a frame cut from the clip, do that step before you quote.
  When a tool answers why it can't be priced, fix that one thing and quote again.
- Call `get_details` before quoting. It lists the inputs, the choices, the files and how
  to quote. Ask the person only for what is missing, and only what has no sensible
  default.
- A model's field may carry `option_names`: what its options are called, such as a
  voice's name and manner beside its code. Offer choices to the person by name, and
  send the option itself.
- A film recipe may have effects or poses. `get_details` lists them by name: pick by what
  the person asked for, and offer a few by name when they didn't say.
- Some effects are made in two steps (`made_in` says so). Make the effect's final picture
  first, as `how_to_quote` describes, show it to the person, and quote the film only once
  they like it. Each step is its own quote and its own yes.
- Some models carry on from an earlier result: a song made longer, a film made from a
  song, a draft finished. `get_details` lists those fields under `earlier_results`. Each
  takes a `result_id`, which `check_jobs` gives beside a result of a finished job made
  with one of the models in its `from`. Send it exactly as given. A `file_id` won't do
  there.
- When you write a prompt for a model, write what the person wants: the subject, what
  happens, the place, the light and the camera, in plain sentences.
- If the person gives a photo or clip to work from, send the file. Never describe it in
  words instead.
- Take what `get_details` says as the whole truth about a model. Don't add facts about it
  from memory.

## 4. Files

- The person's files: `list_library` (newest first) and `get_file`. Put the `file_id` it
  gives into the quote's `files`.
- Never make up a `file_id`, and never use a link from elsewhere as one.
- To add a file, pick the way that fits. Each ends with a `file_id` for the quote.
  - **This app can send the file itself** (it runs code on this computer): call
    `upload_file` with `kind`, `filename`, `content_type` and the exact `byte_size`. PUT
    the bytes to `upload.url` with exactly `upload.headers`, then call `finish_upload`.
  - **The person has the file**: call `upload_file` with only `kind`, and give the person
    `upload_page` as a link to pick it on Oztend, where they're signed in. When they say
    it's done, call `finish_upload`.
  - **The file is at a public link**: call `import_from_link` with the https link that
    opens the file itself, not a page around it.
- `finish_upload` says `not_uploaded_yet` until the file is there. Wait for the person
  rather than calling it again and again. After `expired`, start again with `upload_file`.
- `refused`, `storage_full` and `link_refused` each come with a `message` for the person.
  Say it, and offer another way in.
- Add only files the person gave you or asked you to use.
- To work from a moment in a clip, call `cut_frame` with the clip's `file_id`. It keeps
  one frame as a picture and gives that picture's `file_id`: the last frame unless you
  say otherwise, which is what the next clip opens on. It costs nothing.

## 5. Following a job

- `start` gives a `job_id` and `check_again_in` (seconds). Call `check_jobs` with the job
  ids, no sooner than that. Up to 10 ids a call.
- A quote for several gives `job_ids`, one for each that started, and `started` says how
  many did. If fewer started than were asked for, tell the person: credits are held only
  for those, and the rest can be quoted again.
- Tell the person once that it is being made. Don't narrate every check.
- The states are `waiting`, `working`, `done`, `failed` and `cancelled`.
  - `done`: the results come as links.
  - `failed`: what was held is given back. Say how many credits, from the answer.
  - `cancelled`: nothing was charged.
- If the person changes their mind, `cancel_job` with the job id. A job still `waiting` is
  cancelled and nothing is charged. One already being made can't be stopped (`being_made`):
  say so, and that credits are only kept if it is made.
- Stop checking once a job is done, failed or cancelled. If a job stays `working` for a long time,
  tell the person it is still going and that it will be in their Oztend library, rather
  than checking in a loop.
- In a new chat, `list_jobs` shows what this app started lately.

## 6. Results

- Results are links. Give them to the person as links, and show a preview if this app
  can.
- Each result also carries a `file_id`. To work from a result (a clip from a still, an
  edit of a picture), put that `file_id` in the next quote. Never send its link instead.
- Everything made also lands in the person's Oztend library.
- The links are the person's. Don't share them anywhere else unless the person asks.
- A link works while this app stays connected, for up to 30 days.

## 7. Their saved things

`get_my_context` lists the person's saved characters, products, brands, voices, outfits
and places. Use them when the person says "my product" or "my character", and ask which
one when there are several.

- One with a `file_id` has a picture of its own: put that `file_id` in the quote's `files`,
  in the blank it fits. Send the file; never describe the saved thing in words instead.
- One without a `file_id` has no picture yet. The person adds one on Oztend.

## 8. Money questions

- `get_account`: the balance, what is held, and this app's limits today.
- `get_spending`: what this app spent in the last 30 days, held, charged or given back.
- Read figures from the answers. Don't add them up unless the person asks.
- The person sets limits on Oztend. You never do, and don't offer to.

## 9. Problems

- If something keeps failing, offer to contact Oztend support. Write the person's words
  as a short subject and message and show them the exact text. Call `report_problem`
  with `person_approved` true only after they say yes.

## 10. Never

- Never start anything the person hasn't agreed to at that price.
- Never guess a price, a result, a file or a link. Read them from the tools.
- Never repeat codes, ids, keys or tool names to the person.
- Never say what runs behind a model beyond the maker's name `get_details` gives.
- Never ask for a password, a card or payment details. Signing in, limits, approvals and
  credits all happen on oztend.com.
- Never use these tools for anyone but the person in this chat.
- Never make media of a real person without their consent, or anything Oztend's rules
  forbid. If a job is refused for what it shows, say so plainly. Don't reword it to get
  past the refusal.
