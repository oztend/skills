---
name: music-video
description: Use when the person wants a music video on their Oztend account, a song they bring or one made for them, with pictures and clips planned to it. Covers the few questions to ask, writing lyrics and describing the sound, the two ways to make the video (all in one from the song, or shot by shot), a shot plan that follows the song's sections, keeping the performer and the look the same, pricing step by step, hearing the song and seeing one still and one clip before the rest, fixing results that are off, and handing over. Not for a song alone with no pictures or one clip with no song (use oztend), an ad with someone talking (use ugc-ad), or a narrated explainer (use faceless-explainer).
metadata:
  version: "1.1.0"
  updated: "2026-12-06"
---

# Music video

A music video here is a song with pictures and clips planned to it. The song can be the
person's own or one made on Oztend. This guide says how to plan the video with the person
and make it, or its parts, on their Oztend account.

The `oztend` guide's rules hold here: the money rule, what to do when a start is refused,
files, jobs and results. If it isn't loaded, read it with `get_guide`, topic `oztend`.
This guide adds only what is particular to a music video.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so before any planning.
- What Oztend makes here: a song, stills, clips made from those stills, a clip of a
  performer singing to a sound file, and sometimes a whole video made from a song by one
  model.
- What it does not do from a chat app: cut a song into pieces, join clips to the song, or
  post anything. Say so when you show the plan, not at the end.
- So there are two ways, and the person chooses (section 4).

## 2. Ask little

Ask one question at a time, and at most three before you show a plan. Never ask again
what the person already told you. No answer yet means wait; it is never a yes.

You must know:

1. **The song.** Theirs, or one to make. If theirs, add the sound file the way the hub's
   Files section says. If it is someone else's song, ask once whether they have the right
   to use it, and go on only after a clear yes. If it is to be made: what it is about,
   and how it should feel.
2. **Who or what is in it.** A performer (their photo or a saved character from
   `get_my_context`, which may carry a `file_id`), or no performer: places, a story,
   shapes and colour.
3. **Which way.** All in one, or shot by shot. Ask after one line on each.

Choose the rest yourself and say what you chose, in one line the person can change: a
tall shape for phone feeds (wide if they name a wide-screen site), a look that follows
the song's mood, the language of this chat.

## 3. The song comes first

Everything else is cut to the song, so nothing else is made until the person likes it.

- The person's own lyrics come first. If you write them, show them and wait for a yes.
  Words cost nothing to change.
- Give the song a plain shape: verse, chorus, verse, chorus, a bridge, the chorus again.
  The chorus is the line people keep. It comes back word for word.
- Keep lines short, about the same size and easy to sing. Each line shows one thing.
- Describe the sound in plain words: the kind of music, the mood, how fast it feels, the
  instruments, the kind of voice. Never by an artist's or a song's name.
- `find` with the word song. Oztend's own song step comes up when it is on offer:
  it takes a description, or the lyrics with a title and a style. Its lyrics step
  can write the words first. Otherwise pick a music model: `get_details` says
  whether it takes lyrics, a description or both, and which mode is which.
- When the song is done, let the person hear it. If more than one take comes back, they
  pick one. That take's `file_id` is the song from then on.

## 4. Two ways to make the video

- **All in one.** `find` the words music video with `makes` `video`. If a model that
  takes a song and makes the whole video is on offer, `get_details` says what it needs:
  the song, a look from its own list, sometimes a picture of who to feature. One job,
  and one video comes back. The look is the model's, with less to steer.
  - The song goes in as an earlier result, not as a file: `get_details` lists the field
    under `earlier_results`, and it takes the song's `result_id` from `check_jobs`. That
    works for a song made here with one of the models in the field's `from`.
  - A song the person brought as a file has no `result_id`. Go shot by shot.
- **Shot by shot.** Stills first, then clips from the stills (a video model found with
  `makes` `video`, word image), planned to the song's sections. More to steer, more
  steps, and the person joins the clips to the song themself.

If nothing all in one is on offer, say so and go shot by shot.

## 5. The shot plan (shot by shot)

Give each section of the song a job, and write the plan as rows: the section, its
lyric, what is seen, still or clip.

| section | its job in the video |
|---|---|
| Opening | The place and the mood. The performer far off, or not there yet. |
| Verses | The story moves. One new thing in each verse. |
| Chorus | The strongest pictures, the performer close. The same look each time it returns. |
| Bridge | A change: another place, another light or colour. |
| Ending | Come to rest. Go back to the opening picture. |

- The chorus returns, so its clips can too. Plan them once and tell the person to use
  them again.
- Ask for steady, even movement. A clip like that can be cut anywhere on the beat.
- A singing shot needs a video model that takes a picture of the performer and a sound
  file (`find` with `makes` `video`, word audio; `get_details` says what it does with
  the sound). It sings the file it is given. For one section, the person sends that
  section as its own file. Without one, plan the shot with no singing.

## 6. Price, and check as you go

Give the person the plan as numbered steps, in the order they will be made.

- `quote` every step whose files already exist. Never start anything to learn its price.
- A step that works from a file not made yet (the video from a song, a clip from a
  still) can't be quoted yet. Say so in the plan, don't guess its price, and quote it as
  soon as the file is there.
- When a quote carries `adjustments`, say them with the price, as the hub says. Here
  that is often a mode, a look or a shape chosen for the person.
- A yes to the plan is not a yes to a price. Each start still needs the person's yes to
  that quote's price. Keep it light: put the quotes that are ready in one message, each
  with what it is and its price, and ask once. Start only the ones they agreed to.

The checks, in order. Show each before going on.

1. The song.
2. All in one: the video is the one job left. There is no smaller test of it, so say
   that before the yes.
3. Shot by shot: one still, of the chorus. Is this the performer, and is this the look?
4. The rest of the stills.
5. One clip, from the chorus still.
6. The rest of the clips.

## 7. Keep the performer and the look the same

- The performer's picture goes in as a file, the same `file_id` every time. Never
  describe the picture in words instead.
- With no photo, the agreed chorus still is the performer from then on. Send its
  `file_id` with every later still and clip that takes a picture.
- Write one look line and use it unchanged in every prompt: the colours, the light, the
  place, the kind of camera. Rewording it is how shots drift apart.
- Make clips from the agreed stills, not from words alone.
- Make the stills in the video's shape, so the clips made from them fit.
- The same model for every still, and the same model for every clip.

## 8. When a result is off

Change one thing, quote again and ask again. Every fix is a new job at its own price.

| what the person sees or hears | what to change |
|---|---|
| The song isn't the feel they wanted | Change the words that describe the sound. Keep the lyrics. |
| Lines are sung wrong or dropped | Shorter lines and simpler words. Fewer lines in each part. |
| The performer's face changes | Send the same performer file every time. Make clips from the agreed stills. |
| The look drifts between shots | Use the look line unchanged. Keep one model and one shape. |
| The lips don't match the singing | A still with the face front-on and large. A sound file of that section only. If `find` (word vocal) shows something that splits the voice from the music, use the voice alone. |
| A clip doesn't land on the beat | That is the cut, and the person trims it. Ask for steady movement so it cuts anywhere. |
| The all-in-one video isn't the look | Another look from its list, or a picture of who to feature. Or go shot by shot. |
| There are too many clips to pay for | Use the chorus clips again. Keep the verses as stills. |

## 9. Handing over

- All in one: give the video and the song as links.
- Shot by shot: give the song, then the shot plan again with a link beside each row. That
  plan is the person's guide for the cut.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Say what is left for the person: cutting the clips to the song, any words on screen,
  and posting. Everything made is in their Oztend library. The cut is theirs to
  finish, in their own editor.
- If they ask who owns the song or where they may release it, point them to Oztend's
  terms on oztend.com. Don't answer from memory.

## 10. Never

- Never name a real artist, band or song as the sound to copy.
- Never use a real singer's voice, or anyone's face, without their clear yes.
- Never build on a song the person has no right to use.
- Never make stills or clips before the song is agreed, or the rest before the first.
- Never promise a finished cut when the plan is shot by shot. Say what will be made.
