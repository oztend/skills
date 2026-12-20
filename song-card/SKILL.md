---
name: song-card
description: Use when the person wants a song card on their Oztend account, an original song about one named person with a tall cartoon cut on its sung words, for a birthday, a wedding, a naming ceremony, a thanksgiving, a send-forth, a graduation, a farewell or any other celebration. Covers the one grouped ask, names as typed, what never goes in a card, photos and the yes, lyrics where every fact and every wish gets its own line, the room check, the song first, timed lyrics, the film's idea, the story sheet, the master picture and the person, face, place and prop sheets, hero shots, the clip prompt, joining under the song, captions and their limits, prices step by step, another take, fixes and handing over. Not for a music video with a performer singing on screen (use music-video), a song alone with no pictures (use oztend), a narrated story short (use story-shorts), one clip (use video-director), or keeping one character the same across many films (use character-lock).
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Song card

A song card is a gift for one person: an original song about them, and a tall cartoon cut on
its sung words, ending on the moment of the day: the candles, the toast, the hug. It works
because it is specific. Every true, kind fact gets its own sung line and its own picture.

The `oztend` guide's rules hold here: the money rule, files, refusals, jobs and results. If
it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own parts of this one:
`character-lock` the sheets, `shot-sheet` the timed clip form, `stop-the-morph` the locks,
`spend-smart` the cheapest way to each kept clip, `music-video` a card where someone sings on
screen, `fix-a-take` one clip that came out wrong.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things, say
  so before any planning.
- What Oztend makes here: lyrics, a song from your lyrics, the song's words with the moment
  each is sung, a saved singer for next time, stills, sheets, clips, and the clips joined into
  one film under the song, for free.
- What it can't do from a chat app: trim a clip or the song, put the song at its own full
  level in the join, or burn captions from the song's timing. Say so when you show the plan,
  not at the end.

## 2. One grouped ask

Ask once, in one message, every question with the default you will use. Never ask again what
the person already said. No answer yet means wait; it is never a yes.

1. **Who it is for:** the name as it should be sung (and how it sounds, if the spelling
   misleads), and who they are to the sender.
2. **The occasion.**
3. **Facts:** three to six true, specific, kind things. A habit, a saying, a skill, a place.
4. **Wishes:** up to three, from the sender.
5. **Senders:** who it is from, by name.
6. **Photos:** the person's and each sender's, each with its owner's yes. Default: none.
7. **Tone:** warm, funny, a friendly roast or romantic. Default: warm.
8. **Look:** a cartoon look. Default: one that suits the occasion (section 8).
9. **Length.** Default: a short card, about half a minute.
10. **Captions.** Default: off (section 10 says why).

"Just do it" means take every default and list them in one line the person can change.

**Names as typed.** "From Mum" makes a sender called Mum. "My wife Daria" gives the relation
partner and the name Daria. Tone marks and accents stay exactly as typed.

**Saved people.** `get_my_context` may list saved characters. Offer one only if the person
names them, show what you took from it, and use it only after their yes.

## 3. What never goes in a card

- Health, illness or the body. A get-well card sings what they will do when they are back.
- Money troubles, salaries, debts. Fights, exes, secrets. Anything sad.
- Jokes about looks, weight, age, origin, faith or family.
- Cash on screen: no notes, no money spraying, no envelopes of money. Gifts are wrapped boxes.
- A real child's face. A child is never drawn from a photo, even with a parent's yes. A child
  in the story is an invented cartoon child; a baby is only swaddled in someone's arms or asleep.
- A grown-up's photo without their yes. With no photo, the person is sung about and drawn as an
  invented cartoon, or seen only as a detail.
- Celebrities, real brands, logos and readable letters anywhere in a picture.

If a fact breaks a rule, say which and leave it out. Never reword it to slip past.

## 4. The lyrics

Write the lyrics, or have Oztend's lyrics step draft them (`find` with the word lyrics), then
check them against these rules yourself:

1. Every fact gets its own sung line, and every wish too.
2. Ten words or fewer a line, and every line keeps its verb.
3. The chorus sings the name and the greeting. With no room for a chorus, the first line
   sings the name.
4. Wishes go inside the last verse, before the last chorus. Never in a closing bridge or a
   line after the chorus: the end of a song is the part most often cut.
5. The chorus comes back and ends the song. No line outside the chorus is sung twice.
6. Section labels on their own lines in square brackets.
7. Translate by meaning, never word for word. A chorus in the family's language is lovely;
   ask the person to have a speaker check it.

**The room check.** Fill about nine tenths of the song with singing and leave the end without
words. Count the words for the length: a slow song holds fewer, a fast one more. Too many: drop
the chorus repeat first, then second lines, then the last fact, and tell the person which fact
was left out. Never squeeze two facts into one line, never invent a fact, and never raise the
length to fit. Spare room: give each fact a second line, its picture or its feeling.

**Tone.** Funny means specific. A roast teases only the habits the sender wrote and ends on a
hug or a toast. Romantic is only for a partner: never a relative, anyone under eighteen, a
colleague or a card to yourself. Colleagues and bosses: work-safe, no jokes about pay or rank.

Show the lyrics and wait for a yes. Words cost nothing to change; a remade song does.

## 5. The song first

Nothing else is made until the person likes the song.

- `find` with the word song. `get_details` says which field takes the lyrics. The lyrics go in
  their own field, never in the description or the style: there, the song sings its own words.
- Describe the sound with the voice in front: the kind of music, the speed, the instruments,
  then one clear lead voice singing every word, the band behind it, and no choir or backing
  voices unless wanted. Keep out choir, doubled vocals and a long intro where the model takes a
  list of what to avoid. This is advice, not a promise: listen.
- `quote`, say the price, wait for the yes, `start`.
- **Listen together.** Is every line sung, in order? Is the name right? If it came back short
  or wrong, change one thing and make it once more, quoted again. After that, keep the better.
- **When each line is sung.** For a song made here, the timed lyrics step gives the words with
  the moment each is sung. It carries on from the song (`earlier_results`, the song's
  `result_id`). Its times make the story sheet. They stay in the plan.
- **Next year's singer.** The song can be saved as a persona and picked as the singer next
  time. Offer it once; it is its own quote and its own yes.

## 6. The film's idea

Write four lines and show them:

1. **About:** what the song says, in one plain sentence.
2. **Feeling:** three to six words.
3. **The story:** who wants what, what is in the way, the turn, the last picture.
4. **The ending:** the occasion's moment: the candles, the toast, the first dance, the
   baby asleep in an elder's arms, the cap thrown high.

The song shapes it: the quiet start is the setup, the lift is the turn, the chorus is the
payoff. The last moments are calm but alive: nobody freezes.

## 7. The story sheet

One row per shot: the window, its time, the sung words, the shot, who, the place.

- **Each sung phrase gets its own picture,** about two seconds a shot, with quick inserts of
  hands and props.
- **Every shot is one action with a cause and a result.** Never someone standing and looking.
- **The hook is clear at once:** what the hero is up against.
- **Windows** hold two to seven shots, never more than a quarter of a minute, and together
  cover the song from its first moment to its last, in whole seconds that add up to the song's
  real length.
- **Hero shots.** Every fact gets its own four-second window on the line that sings it: one
  continuous shot, the hero large and the face clear, in four beats, one a second: the
  wind-up, the action, the result, the reaction on the face.
- **People.** Everyone with a photo is in at least a quarter of the shots, with a part in the
  story. Someone named with no photo is sung about and seen only as a detail (a hand at the
  edge of the frame, a coat on a hook), never their face or body. At most two invented extras,
  all grown-ups. Senders appear early and greet the hero at the payoff. A photo of a thing is a
  prop in at least three shots, one of them the payoff. One outfit and one signature colour
  each. One to three places.

Agree the sheet before any picture is made.

## 8. The pictures

On a picture model that takes pictures to follow (`find`, `makes` image; `get_details`).

1. **The master picture:** the look's style words, then the hero redrawn from their photo.
   Say which parts of the photo to keep (the face's shape, the hairline and hair, glasses, the
   build) and that everything else is redrawn. Never describe the face in words.
2. **A sheet for each person** with a photo, in the look: head to toe from the front, from the
   back, and a close view of the face, on plain grey. Nothing else from the photo: not its
   clothes, background or anything held. `character-lock` has the sheet in full.
3. **A face sheet for each person** with a photo: three close views, front, three-quarter and
   profile. It holds the face's shape better than the full sheet alone.
4. **A place sheet** for each place seen more than once: wide, and a closer corner, empty.
5. **A prop sheet** for each photo of a thing: its shape and colours kept, words and logos left off.
6. **A start still** for each hero shot: the exact first frame, the hero caught at the wind-up.

The master is sent first with every picture after it. Every prompt names each grown-up's age
as a number and says there are no letters, numbers or logos anywhere. Show each sheet beside
its photo; make it again once if it isn't them, then keep it.

**The look.** One look for the whole card, with its style words in every picture prompt and
its fix lines in every prompt. Everyone and everything original: never close to a known show,
toy line or game. Make the master and one clip of the hardest shot before the rest.

## 9. The clips

- **Ordinary windows:** a video model that takes reference pictures, such as HappyWan or
  HappyWan Prime on its references route. Send the pictures in the same order every time (the
  master, then each person's sheet with the hero first, then the place, then props) and point
  at each by the name its field's help gives. Tall shape. Sound off: the song goes over the
  film. Length: the window.
- **Hero shots:** the first-frame route, from the hero's start still, four seconds.
- **The prompt** follows `shot-sheet`'s form for the model: the time map, the pictures each
  with its job (a sheet gives the look, not the pose), the look's clip words once, the place
  once, the first frame, then each shot with its time and one action, the lengths repeated.
  End with: nobody speaks, no music, no words on screen. At real speed; never slow words.
- **A hero shot's prompt:** one continuous shot, no cuts; nobody holds a pose longer than half
  a second; the four beats, one a second; the camera still moving at the end.
- **Test first:** one window at a small size, as `spend-smart` says. Show it, then quote the rest.
- **Check each clip** with `check_clip`, and `cut_frame` to compare a face with its sheet. Both
  are free. Make a clip again only if someone is not themselves or a shot is missing.
- **Fallbacks:** if a clip is refused or fails twice, try a MAGI-2 page with the same words; if
  a picture fails twice, try another picture model. Each is a new quote and a new yes.

## 10. Put it together

- `join_clips` with the clips in the order they play, the song as `music`, `music_level`
  `loud`, since the clips are silent. Follow it with `check_join`. It is free.
- Say plainly: the song plays softer in the join than on its own. For full level, the person
  lays the song file under the film in their own editor; nothing clashes.
- Captions: Oztend's caption tools listen for speech and miss sung words, and the join adds
  none. Give the person the lyrics with each line's start time from the timed lyrics, so they
  can add captions in their own editor. For a language with marks, they check the font shows
  every mark.

## 11. Price and the yes

Give the plan as numbered steps in the order they will be made: lyrics (or none), the song,
timed lyrics, the master, the sheets, the start stills, the clips, the join.

- `quote` every step whose files exist. A step that works from a file not made yet can't be
  quoted yet: say so, don't guess its price, and quote it when the file is there.
- Say any `notes` or `adjustments` with the price.
- A yes to the plan or the lyrics is not a yes to a price. Put the ready quotes in one
  message, each with what it is, and ask once. Start only what they agreed to.

## 12. Another take

| What changes | Made again | Kept |
|---|---|---|
| The music, tone, occasion, a fact or the length | The song and everything after it | The photos |
| The look | Master, sheets, stills, clips | The song and the story sheet |
| A person added or taken out | Their sheets and the clips they are in | The rest |
| One clip is wrong | That clip | The rest |

## 13. When it's off

| What the person sees or hears | What to change |
|---|---|
| The song sings other words | The lyrics weren't in their own field. Put them there |
| The last lines are missing | Fewer words; the wishes inside the last verse |
| The name is sung wrong | Spell it as it sounds in the lyrics; the real spelling everywhere else |
| The face isn't them | Send the face sheet too; a photo with the face straight on |
| Grown-ups look like children | Each grown-up's age as a number, and "an adult" |
| A photo's sunglasses or bag appear everywhere | Remake the sheet with "nothing else from the photo" |
| An invented relative appears | No face without a photo: a hand or a coat at most |
| Clothes change colour | Each garment's colour in every shot that shows it |
| Letters on signs, cakes or shirts | "Every sign is blank; no letters, numbers or logos" |
| It drifts slow and dreamy | "At real speed"; take the slow words out |
| The cuts drift from the words | Check each clip's length; windows in whole seconds that add up |
| Refused for what it shows | Say so plainly. Don't reword it to get past the refusal |

## 14. Handing over

- The film as a link, the song, and the lyrics with their start times.
- Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed.
- Say what is left for the person: the song at full level or captions in their own editor, and
  sending the card.
- Offer to keep each person's sheet with `ask_to_save` as a character, so next year's card
  starts from the same faces.

## 15. Never

- Never a real child's face, or a grown-up's without their yes.
- Never cash or money spraying on screen.
- Never a fact the sender didn't give, or anything from section 3.
- Never a look, character or costume close to a known show, toy line or game.
- Never describe a photo in words in place of sending it.
- Never make pictures before the song is agreed, or clips before the master and the sheets.
- Never start a paid step without its quote and the person's yes.
