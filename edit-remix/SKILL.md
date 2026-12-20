---
name: edit-remix
description: Use when the person wants a new edit that moves like a reel they love, made from their own reel or one they have the right to use, with their own subject (a photo of them, a product, a place or their footage). Covers the rights line, reading the reference for free with check_clip and cut_frame, the cuts a cut finder misses, the energy map, the trick line and its three tests, shot jobs and the meaning layer, what is locked and what is free, routing each shot to the cheapest Oztend route that carries it, the slot rule, quoting every job with one test shot first, joining, finishing on the website or in Recut Studio, and checking the energy against the reference. Not for one clip (use video-director), a story told in clips (use short-film), cuts planned to a song from scratch (use music-video), effects over a talking clip (use presenter-reel), mending one clip (use fix-a-take), or copying another creator's video.
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Edit remix

A remix is a new edit that moves the way a reference moves: its rhythm, its cuts, its
words on screen, its look, its relationship with the music. It shows the person's own
subject. It is never a copy shot for shot of someone else's video and never the same
people in it. Copy the craft, not the content.

The `oztend` guide's rules hold here: the money rule, refusals, files, jobs and results. If
it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own parts of this:

| Part of the work | Guide |
|---|---|
| A person's pictures, a place's pictures | `character-lock`, `scene-plates` |
| The camera for each shot, by feeling | `camera-director` |
| The words for one shot, or several timed shots in one clip | `video-director`, `shot-sheet` |
| Keeping people and things the same inside a clip | `stop-the-morph` |
| A clip that came out wrong | `fix-a-take` |
| Where the credits go furthest | `spend-smart` |
| Joining in full, carrying things from clip to clip | `short-film` |

## 1. The rights line

Ask once, plainly, where the reference comes from, and go on only with one of these:

- the person's own reel;
- a client's or employer's reel they are making work for, with that client's yes;
- a collaborator's reel, with that person's yes;
- a template or edit whose licence lets them change and reuse it.

Never fetch, download or measure another creator's post. If the person points at one,
say it kindly: a way of cutting can be learned, but another person's video can't be taken.
Offer two ways on: their own best reel as the reference, or a description of the edit in
their words, which you write out as a reference (section 4) without anyone's video.

The reference's song is the person's to reuse only if they own it or have permission.
Otherwise the remix uses their own track or a song made on Oztend.

## 2. Ask little

Ask one question at a time, and at most three before you show a plan:

1. **The reference.** The file, added as the hub's Files section says (`upload_file`,
   `add_chat_file`, or `import_from_link` for a public link to their own file).
2. **The subject.** A photo of them, a saved character from `get_my_context`, a product,
   a place, or their own footage.
3. **The locks.** What must stay ("keep my song", "my outfit", "the shop's colours").
   Each lock is scoped to one thing or one stretch of time.

Choose the rest and say it in one line the person can change: the reference's own shape,
about its own length, a look that follows the reference.

## 3. Read it, free

Planning and reading cost nothing. Nothing is quoted until the plan is agreed.

1. `check_clip` on the reference: `seconds`, `cuts_at_seconds`, `longest_shot_seconds`,
   `has_sound`. Each cut starts a shot.
2. `cut_frame` at the middle of each shot, and just before and after any doubtful cut.
   Each frame is kept as a picture of theirs, so take the ones you need. If this app can
   see pictures, look; if not, ask the person what each shot shows.
3. **Count what the check misses.** It finds clean cuts. It can miss: whips and smears of
   a few frames on the beat; cuts inside a flash, a blur or a burn; a cut through a black
   frame; jump cuts in the same place; one-frame inserts; strobes; bursts of very short
   shots. And it can add false cuts on grain, flicker, a flash or words popping on. A cut
   is a new framing. For a fast stretch, ask the person to count the cuts by eye, muted,
   tapping at each one.
4. **Words on screen.** For each: when it comes in, when it is fully shown, when it leaves,
   how it moves, whether it sits behind the person, whether it crosses a cut.
5. **Sound.** Ask the person to tap the beat and count. Note where the cuts sit (a hair
   before the beat reads as on it), the share of cuts on a beat, any splice in the song,
   and the extra sounds (whoosh, hit, click).
6. **The energy map.** One line a second: cuts, flashes, hits, words, on a beat or not.
7. **The look and the pace.** Clean or styled; grain, contrast, a colour cast. Real speed,
   slow motion, stepped, freeze, ramp, burst.

## 4. The trick line

Write one sentence: the trick of this edit is a device, on a timing, so that a feeling
happens. Test it three ways, and rewrite it until all three are yes:

- Could a stranger rebuild the idea from it?
- Does it say what changes over time?
- Would the remix be wrong without it?

Then name the three signature devices, the ones the edit would miss most. Read the trick
line and the devices back to the person. The trick line is what the remix must keep.
Everything else can change.

## 5. Jobs, meaning and locks

- **A job for every shot:** hook, identity, action, accent, reveal, consequence,
  transition, breath, payoff, closure. List the reference's jobs in order, from shots you
  actually looked at.
- **The meaning layer.** For every graphic and word on screen, write what it means against
  the words, the beat or the story, and what it will mean in the remix. A shape kept
  without its meaning reads as random. The person's own words over a song with lyrics read
  as fragments: let one carry the meaning.
- **The three reference roles.** One reference usually gives the movement and montage, the
  music and the type. If the person names a second reference for one of them, write which.
- **Locked and free.** List each lock and what it covers; everything else is free to change.

## 6. Plan each shot

For each shot of the remix, take the first route that can carry it:

1. **A flash, a colour plate, a title.** Made in the edit, never by a model. Recut Studio
   makes colour plates and keeps flashes; words go on in the person's phone editor.
2. **The person's own footage** fills the job. Use it.
3. **A held frame.** A still moment cut from a clip already made, or one still laid in the
   person's phone editor with a slow move (free there). On Oztend a still must become a
   clip before the Video Editor's free moves can touch it, and that clip is priced.
4. **A specific movement the person can act out.** Their own clip as the movement, onto
   their picture: Ditto Studio's Motion mode where offered, or a model that takes the moves
   to copy (`find`, `makes` `video`, the word motion).
5. **A drawn or styled look.** A keyframe still first (section 7), then a clip from it.
6. **Anything else.** A new clip from the stills, written with `video-director`, or several
   shots in one clip with `shot-sheet`.

**Real faces.** Lifelike people go to a model that holds a real face from pictures (HappyWan
on References, Ditto Studio, or Kling from a checked still). Seedance turns down lifelike
faces: use it for drawn looks, products and places.

**Words never go in a model's prompt.** Letters a model draws come out wrong. Plan every
word on screen for after the clips, and keep "no on-screen text" in every clip prompt.

**The slot rule.** Make each shot about twice as long as it plays on screen, never shorter
than two seconds and never longer than four: a shot that plays one second is made as two,
one that plays two is made as four. People in a made clip move more slowly than written,
and moments slide. Put the moment that matters early, and choose the best stretch after.
Where a model makes several timed shots in one clip, the same rule sets each shot's slot.

**The count.** Add up the made seconds. About twice the seconds on screen is right. Ten
times is waste. One take a shot; no spare takes "to choose from".

Show the plan as one row a shot: the time on screen, its job, what we see, the route, the
pictures it points at, the made length. Then the trick line, and what is not possible (a
trim, words on screen, sound effects on cues: section 8). Wait for a yes to the plan.

## 7. Make it, quoted

- **Stills first.** Iterate on stills, never on clips: a still costs a sliver of a clip.
  1. One keyframe: the look of the reference's frame plus the person's photo, each picture
     with one job said out loud (the photo gives the face and clothes; the frame gives the
     look and the framing). Never describe the person's picture in words.
  2. Judge it with the person against both.
  3. Make every other still from the accepted keyframe, the photo, and the place picture,
     so the look can't drift from still to still.
  4. Each place gets its own picture first, with `scene-plates`. Look at it: an empty
     place can come back with a person in it. Make it again before any clip if so.
- **Quote every job** as the hub says. A yes to the plan is not a yes to a price. Ask once
  for the ready quotes, start only what was agreed.
- **One test shot first:** the hardest shot of the plan, at the smallest size or draft
  `get_details` offers. Watch it with the person before quoting the rest.
- **Wait for every clip** before choosing where each one starts. A late clip may hold the
  best moment.
- **Check every clip, free.** `check_clip` for its length and cuts; `cut_frame` every half
  second or so at the hard moments: hands, faces, things held, stray letters.

## 8. Put it together

**From a chat app.** `join_clips` with the clips' `file_id`s in order, and the person's song
as `music`. Free. Follow with `check_join`. Say the limit plainly: joined clips play whole,
with hard cuts. There is no trim, so the shortest shot is the shortest clip a model makes.
For a fast style, the person cuts each clip to its screen time in their phone editor,
adds the pieces to their files, and you join those.

**On the website.** The Video Editor adds free moves on the joined film: Crash zoom on the
hits, Push in on the payoff, a short Handheld for a shake, Reframe closer. Captions go on
last, after every other change; the words are read once at a price, then every caption is
free.

**Recut Studio, where it is open on the person's account.** One screen for the whole remix:
the video they like (theirs, with the rights tick), their photos with a role each, a free
read into shots, pictures and clips each priced first, then free edits: move a cut, words
on a shot, how each shot comes in (a cut, or a fade through black or white), the sound,
and cut on its beat. It keeps the reference's own cut times. Say so if it isn't on their
account.

**Sound effects on cues and words that animate** are not on Oztend yet: they go on in the
person's phone editor. Say so in the plan, never at the end.

## 9. Check the energy and fix

1. Count the remix the way you counted the reference: shots, cuts a second, longest shot,
   flashes, hits, the share of cuts on a beat, words on screen.
2. The remix should reach at least about six-tenths of the reference on every measure that
   matters. Below half it stops feeling like the style.
3. Watch the reference and the remix one after the other with the person. Does the trick
   line happen? Is the still beat still there?
4. **Fix in this order.** Free first: re-order, a free move, a different start point in the
   phone editor, captions. Then material already made. Then one paid remake, only for a
   fault: the wrong face or clothes, broken letters or logo, broken hands or bodies, a
   missing beat. "A better take" is not a fault. Remake the failed shot alone, at twice its
   slot, with `fix-a-take`, quoted, with a yes.

## 10. Handing over

Say in plain words what was made by a model and what was done in the edit. Give the spend
from `check_jobs`, and how many made seconds reached the screen. Never say the person
accepted anything they didn't. Offer one next step: a second version with the same plan,
or a new reference.

## Never

- Never read, download or rebuild another creator's video, or put their face, footage,
  words or song in the remix.
- Never start a job without its quote and the person's yes to that price.
- Never describe the person's picture in words; point at the picture.
- Never put words for the screen in a model's prompt.
- Never send a lifelike face to a model that turns it down.
- Never make spare takes or re-roll a shot that has no fault.
- Never promise a trim, an animated word or a sound on a cue that Oztend can't make.
