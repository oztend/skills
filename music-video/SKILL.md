---
name: music-video
description: Use when the person wants a music video on their Oztend account, from a song they bring or one made for them, with a performer singing it or with pictures cut to the music. Covers the few questions to ask, the song first, getting the song ready (its words with the moment each is sung, the voice apart from the music, a piece for each section, the exact-lyrics check), the three routes (one model makes the whole video, singing shots that each carry their own piece of the song, or silent shots joined under the song), writing a singing shot where the song leads (no times, the lyric lines as anchors, a lyric map with a partner and a want for every line), the plan by sections, checks in order, joining, fixes and handing over. Not for a song alone with no pictures (use oztend), one shot with no song (use video-director), an ad with someone talking (use ugc-ad), or a narrated explainer (use faceless-explainer).
metadata:
  version: "2.0.0"
  updated: "2026-12-19"
---

# Music video

A music video is pictures made to a song. Here the song leads: its voice moves the singer's
mouth, its beat moves the body, its sections decide where the shots change. The song is
the person's own or one made on Oztend.

The `oztend` guide's rules hold here: the money rule, refusals, files, jobs and results. If
it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides do one part each:
`acting-director` the acting in a singing shot, `video-director` the camera and every shot
with no singing, `character-lock` the performer's picture, `scene-plates` the places,
`short-film` the join in full, `spend-smart` the cheapest way to each kept clip. This guide
adds what is particular to a song.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so before any planning.
- What Oztend makes here: a song and its lyrics; for a song made here, its words with the
  moment each is sung, and its voice apart from its music; stills; clips; singing clips
  made from a picture and a piece of the song; a whole video made from a song by one model;
  and the clips joined into one film, for free.
- What it can't do from a chat app: cut the song file into pieces, trim a clip, put the
  person's own titles on screen, or post. Say so when you show the plan, not at the end.

## 2. Ask little

Ask one question at a time, and at most three before you show a plan. Never ask again what
the person already told you. No answer yet means wait; it is never a yes.

1. **The song.** Theirs, or one to make. If theirs, add the sound file as the hub's Files
   section says. If it is someone else's song, ask once whether they have the right to use
   it, and go on only after a clear yes. If it is to be made: what it is about, and how it
   should feel.
2. **Who or what is in it.** A performer (their photo, or a saved character from
   `get_my_context` with its `file_id`), or no performer: places, a story, shapes and
   colour.
3. **Which route** (section 5). Ask after one line on each.

Choose the rest yourself and say it in one line the person can change: a tall shape for
phone feeds (wide if they name a wide-screen site), a look that follows the song's mood,
the language of this chat.

## 3. The song comes first

Everything is cut to the song, so nothing else is made until the person likes it.

- The person's own lyrics come first. If you write them, show them and wait for a yes.
  Words cost nothing to change.
- Give the song a plain shape: verse, chorus, verse, chorus, a bridge, the chorus again.
  The chorus comes back word for word.
- Keep lines short, about the same size and easy to sing. Each line shows one thing.
- Write each line the way it is sung and keep that spelling. Later the lines anchor the
  singing shots, letter for letter.
- Describe the sound in plain words: the kind of music, the mood, how fast it feels, the
  instruments, the kind of voice. Never by an artist's or a song's name.
- `find` with the word song. Oztend's own song step takes a description, or lyrics with a
  title and a style; its lyrics step can write the words first. Otherwise a music model:
  `get_details` says whether it takes lyrics, a description or both.
- Let the person hear it. If several takes come back, they pick one. That take's `file_id`
  is the song from then on, and its `result_id` is what later song steps carry on from.

## 4. Get the song ready

- **When each line is sung.** For a song made here, Music Studio's Timed lyrics gives the
  words with the moment each is sung. It carries on from the song (`earlier_results`, the
  song's `result_id`). Use it to plan where each section starts and ends, how long each
  piece of song and each shot must be, so the lengths add up. Those times stay in the
  plan. They never go into a prompt. For a song the person brought, ask them where each
  section starts.
- **The voice apart.** For a song made here, Get Stems splits off the voice. For any song
  file, Seed Audio 1.5 - Track Separation does it. A singing clip sometimes follows the
  voice alone better (section 10).
- **A piece for each section.** A model that sings to a sound file takes a short piece;
  `get_details` says how long. Oztend can't cut a sound file from here, so the person cuts
  each piece in their own editor and adds it (`upload_file`). Cut in the rest between two
  lines, never inside a word, and end to end, so the pieces add back up to the song.
- **The exact-lyrics check.** Before writing a singing shot, show the lines its piece holds
  and ask one thing: "Are these exactly the words sung in this piece?" Use their correction
  as they give it.

## 5. Three routes

| Route | How | Trade |
|---|---|---|
| One model, the whole video | Video for a song takes a song made here (its `result_id`). PixVerse VibeMV - Music Video takes the song file itself, a look from its list, and a picture of who to feature if wanted. | One job, quick. The look is the model's and there is little to steer. There is no smaller test of it: say so before the yes. |
| Singing shots, the song leads | Each shot is made from a picture and its own piece of the song, on a model that sings to a sound file (`find`, `makes` `video`, word audio): Infinitalk - From Audio, LTX 2.5 Fast - Audio to Video, Wan 2.2 - Speech to Video. A stretch with no voice is made the same way from its own piece, on one that takes music. Joined in order, with no `music`. | A performer singing on screen, the song at its own level. The person cuts every piece, and there are more steps. |
| Pictures to the music | Silent clips from stills on any video model, made as `video-director` says. Joined with the whole song as `music`, `music_level` `loud`. | No singing on screen. Even at `loud` the song plays softer than the song file itself; the person can raise it in their own editor. |

- Don't put singing clips and silent clips in one join with the song as `music`: each
  clip's own sound and the song under it won't line up. If the person wants both, the
  final cut is theirs, in their own editor.
- Some video models take reference sound clips. Whether they sing a given song in time
  with the mouth isn't proven on Oztend yet, so don't offer them as a singing route. If the
  person wants to try one, it is a test at its own price, and say it may not keep time.

## 6. Writing a singing shot: the song leads

The sound file carries the timing, the voice and the beat. The words carry who sings, to
whom, and what happens on which line. The performance itself (the sound drives the mouth,
a partner and a want for every line, one body direction, the every-music-video test, one
mouth) is `acting-director`'s, in its Singing section: read it before you write. Read
`get_details` too: what the model is given, and what its What to make field is for. What
a singing prompt adds:

- **No times anywhere.** No seconds, no beat counts, no speed, no key, no description of
  the voice. The file has all of that, and written times fight it. Times from Timed lyrics
  stay in the plan.
- **The lyric lines are the anchors.** Tie every action and every camera change to a
  quoted line: "On 'but the river ran on', she looks down at the street." Each lyric word
  is spelled one way all through the prompt, as the person confirmed it.
- **The one mouth, in a line of its own**: "Only Amara sings. The drummer and the crowd
  keep their mouths closed. No other voice, no words on screen."
- **The camera.** One size and one move, the move given a cause and tied to a line, as
  `video-director` says. Keep the face towards the camera, no more than a quarter turn
  away, and big enough to see the mouth. Point at the singer's picture by the name its
  field's help gives; never describe what the picture shows.
- **Alive to the last frame.** After the last line the singer stays with the partner:
  breathing, listening, a small movement. End on a held moment only when the next shot
  cuts straight in on the next line, and say so.

Plan the shot as a lyric map, one row a line, in place of a timed list:

| Line | Sung to | What she wants | Body and camera |
|---|---|---|---|
| "you said the river would wait" | the lens | to make us believe her | weight back on her heels; a medium close-up at eye level |
| "but the river ran on" | the street below | to let it go | her eyes drop; her shoulders fall into the beat |
| "so I run on too" | the lens again | to dare us | she turns back, and the camera moves in as she turns |

Written out:

> Amara from the picture sings on a flat rooftop at dusk, the city's lights coming on
> behind her. Only Amara sings; no other voice, no words on screen. On "you said the river
> would wait" she sings to the lens, wanting us to believe her, her weight back on her
> heels. On "but the river ran on" her eyes drop to the street below and her shoulders fall
> into the beat, letting it go. On "so I run on too" she turns back to the lens to dare us,
> and the camera moves in towards her face because she turned. A medium close-up at eye
> level, the last warm light on her left cheek. After the last word she keeps breathing,
> eyes still on us.

## 7. The plan by sections

Give each section of the song a job, and write the plan as rows: the section, its lines,
its length from the timings, the route, what is seen, and which picture it starts from.

| Section | Its job in the video |
|---|---|
| Opening | The place and the mood. The performer far off, or not there yet. |
| Verses | The story moves. One new thing in each verse. |
| Chorus | The strongest pictures, the performer close. The same look each time it returns. |
| Bridge | A change: another place, another light or colour. |
| Ending | Come to rest. Go back to the opening picture. |

- The chorus returns, so its clips can too. A clip may be listed more than once in a
  join, but in a song-led film only where the same words are sung again.
- In silent shots, ask for steady, even movement, so a cut can fall anywhere on the beat.
- Each shot's length comes from its piece of song, or from the timings for silent shots.
  Check they add up to the song before anything is quoted.

## 8. Price, and check as you go

Give the plan as numbered steps, in the order they will be made.

- `quote` every step whose files already exist. A step that works from a file not made yet
  (a clip from a still, a piece the person hasn't cut) can't be quoted yet. Say so, don't
  guess its price, and quote it when the file is there.
- When a quote carries `adjustments` or `notes`, say them with the price, as the hub says.
- A yes to the plan is not a yes to a price. Put the quotes that are ready in one message,
  each with what it is and its price, and ask once. Start only what they agreed to.

The checks, in order. Show each before going on.

1. The song.
2. One model, the whole video: that video is the one job left.
3. Otherwise one still, of the chorus. Is this the performer, and is this the look?
4. One clip of the chorus. For singing shots this is the hardest test: does the mouth keep
   time with the words?
5. The rest of the stills, then the rest of the clips.
6. The film, joined: `join_clips` with the clips in the order they play, and the song as
   `music` only for pictures to the music. Follow it with `check_join`, as `short-film`
   says. It is free. Watch it through once: does each line land on its shot?

## 9. Keep the performer and the look the same

- The performer's picture goes in as a file, the same `file_id` every time.
- With no photo, the agreed chorus still is the performer from then on. Send its `file_id`
  with every later still and clip that takes a picture.
- Write one look line and use it unchanged in every prompt: the colours, the light, the
  place, the feel. Rewording it is how shots drift apart.
- Make clips from the agreed stills, in the video's shape, on one model for the stills and
  one for the clips.

## 10. When a result is off

Change one thing, quote again and ask again. Every fix is a new job at its own price.

| What the person sees or hears | What to change |
|---|---|
| The song isn't the feel they wanted | Change the words that describe the sound. Keep the lyrics. |
| Lines are sung wrong or dropped | Shorter lines and simpler words. Fewer lines in each part. |
| The lips don't keep time | A still with the face towards the camera and large. A piece cut in the rests. Or make the clip from the voice alone, and the person lays the full song back under it in their editor. |
| Someone else mouths the words | Name the one singer, and say everyone else keeps their mouth closed. |
| The face goes dead or stares, or it looks like every other music video | A partner and a want for every line, and the every-music-video test (`acting-director`, Singing). |
| Words appear on screen | "No words on screen." On PixVerse VibeMV - Music Video, leave its Lyrics on screen box empty. |
| The joined film drifts from the song | Pieces cut end to end, in the rests. The person nudges a cut in their own editor. |
| The performer's face changes | The same performer file every time; clips made from the agreed stills. |
| The look drifts between shots | The look line, unchanged. One model, one shape. |
| The whole-video route isn't the look | Another look from its list, or a picture of who to feature. Or go shot by shot. |
| Too many clips to pay for | Use the chorus clips again. Fewer, longer shots in the verses. |
| It was refused for what it shows | Say so plainly. Don't reword it to get past the refusal. |

## 11. Handing over

- Give the film as a link, or the video from the whole-video route, and the song.
- Shot by shot without a join: the plan again with a link beside each row. That is the
  person's guide for the cut.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Say what is left for the person: any titles, the final trims, and posting. Everything
  made is in their Oztend library.
- If they ask who owns the song or where they may release it, point them to Oztend's
  terms on oztend.com. Don't answer from memory.

## 12. Never

- Never name a real artist, band or song as the sound to copy.
- Never use a real singer's voice, or anyone's face, without their clear yes.
- Never build on a song the person has no right to use.
- Never write a time, a beat count or the mouth's moves into a singing prompt.
- Never make stills or clips before the song is agreed, or the rest before the first.
- Never promise lip sync from a route that isn't proven to give it.
