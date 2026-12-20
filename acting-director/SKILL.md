---
name: acting-director
description: Use when the people in a clip must act well, such as a look, a reaction, a silence, two people talking, a line said like a person and not read out, a voice or accent that must stay the same, or a performer singing. Covers a card for each character with a voice built from its parts, the scene's spine and a beat map, a target for every look, eyes then head then shoulders, reactions and listeners, timing each line to the clip, two speakers at most, accents, masks and creatures, the basics of a singing performance, and the acting faults with their fixes. Not for the camera and the words of one shot (use video-director), several timed shots in one clip (use shot-sheet), bodies in action such as fights, falls and dance (use motion-director), keeping faces and things the same (use character-lock and stop-the-morph), the song and how a video follows it (use music-video), or a take that went wrong in other ways (use fix-a-take).
metadata:
  version: "2.1.0"
  updated: "2026-12-20"
---

# Acting director

A model can't play a feeling. Write "she is sad" and you get a stock sad face; write "great
acting" and you get nothing. What a model can draw is what a body does: where the eyes go, what
the hands find, when the breath catches, who speaks and who listens. This guide turns what the
audience should feel into that behaviour, and times every line so it sounds like a person.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two voices.
If it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own the rest of a
scene: the shot's camera and words (`video-director`), several timed shots in one clip
(`shot-sheet`), where everyone stands (`scene-staging`), bodies in action (`motion-director`),
faces and things that must not change (`character-lock`, `stop-the-morph`), a whole drama
episode or drama ad (`drama-director`).

## 1. Three jobs, and what to ask

Three jobs: **a card** for each character (section 9); **a scene**, with its spine, a beat
map, the lines timed and the acting written into the shot (sections 2 to 8, worked in 11);
and **a performance that rang false**, with the cause in one line and the fixed prompt (12).
If the chat holds a prompt with its own layout, write the acting inside it; never reformat it.

A one-line ask is enough to start. You need four things. Ask one at a time, only for what is
missing; choose the rest yourself and say what you chose.

1. **Who is in it**: each person's picture (a saved character in `get_my_context`, their own
   photo, or one made with `character-lock`). The picture carries the face; words, behaviour.
2. **What happens**, in their own words.
3. **What the audience should feel by the end**: one word, never written in the prompt.
4. **Who speaks, and what they say**, word for word. If you change a word, say which and why.

Then read `get_details` for the model: whether it makes sound, how its field's help marks a
spoken line, whether it takes reference sound clips. No sound means silent acting: say so
before planning any lines.

## 2. The spine and the beats

- **The spine**: one line on what each person wants from the other, and who gets it. If no one
  wants anything, the scene has no pulse. Mend that before a single line is written.
- **For each beat, decide quietly** (never as a block in the prompt): what they want, what is
  in the way, what they do about it, what they show and what leaks through, the cue that
  changes them, the state they hand to the next beat. Only what can be seen goes in.
- **Subtext**: at least once a scene, the words say one thing and the hands or eyes another.
- **Stillness is strong**: the one with the most power moves least. **Earn the loud moment**:
  a quiet person's one outburst lands because they never shout; then they come back down.
- **The end stays alive.** To the last frame someone breathes, listens or shifts. A settled,
  held ending only when this clip will be cut straight into the next one, and then say so.
- **The beat map** (when, who, line, verb, eyes on, the listener) goes to the person before
  anything is quoted.

## 3. Feelings, as the body shows them

Swap every feeling word, and every word that only praises acting, for something a camera
could see. Most good screen acting is held in: the face keeps still and the feeling leaks
through one or two places.

| Instead of | Write what happens |
|---|---|
| Grief held back | He keeps folding the same shirt. His mouth opens to speak and closes again. |
| Anger held in | She sets the cup down without a sound. Her answer comes quieter than before. |
| Fear | She stops mid-step. Everything stops but her eyes, which go to the door and back. |
| Shame | He answers to the floor; one hand finds the back of his neck. |
| Love she won't say | She doesn't look at him, but straightens his collar as she passes. |
| Surprise | He stops chewing. |
| Tired | He sits on the edge of the bed, one shoe off, and doesn't reach for the other. |

- **The closer the shot, the smaller the move.** In a wide shot a reaction is the body: a step
  back, the head dropping, the weight shifting. In a close shot it is the face: the inner ends
  of the brows, the lower lids, the corners of the eyes and mouth, the chin, the jaw, a swallow,
  the breath. Acting reads in close shots: keep wides for where people are, never for faces.
- **One or two small changes per person per shot**, each at its moment. Don't plan every blink.
- **Describe the situation, not the size of the feeling.** "Furious" comes out as mugging; "she
  reads the message twice and puts the phone face down" comes out as a person.
- **Strong eye words make glowing eyes.** Never "burning" or "piercing": say where they look.
- **A hard state** (out of breath, in pain, cold, afraid): pick two to four things it changes:
  the breathing, a shake in the hands or jaw, a slow answer, a grip too tight or too weak,
  unsteady feet, leaning on something, a voice that thins, a swallow before the line.
- **Habits are seasoning.** A card has two to four; use one or two in a clip, and never the
  same one in two clips running.

## 4. Eyes, then head, then shoulders

- **A turn starts with the eyes**, then the head follows, then the shoulders. A big turn starts
  in the feet. A body turning all at once looks like a puppet.
- **Every person has a target for their eyes, and a reason**, beat by beat: "he watches her
  hands, not her face". Eyes with no job drift to the lens.
- **A target in the shot is named. One outside it is a direction**: "her eyes go past the right
  edge of the frame, to the height of a face". A named thing out of shot may get drawn in.
- **Eyes stay open.** "Her lids relax" gives closed eyes for the whole line: say where the open
  eyes look, and put the softness in the brow and mouth. Body and eyes are separate facts.
- **Never put the camera or the lens in a sentence about a face or a look.** Every such line
  pulls the eyes into the lens, even one that says not to look there. Get profiles and
  three-quarter views from where people stand. Talking to the viewer on purpose is `ugc-ad`'s.
- **Two people**: who is on the left of the frame, who is on the right, the same on every cut.
  The full plan of who stands where is `scene-staging`'s.

## 5. Reactions and listeners

- **Cause first, then the reaction, a little late**: "Only after the door slams does she
  flinch." A reaction before its cause is the commonest false note.
- **A reaction has steps**: they notice, take it in, respond, then recover or decide. Comedy
  jumps to the response; a held-in person stays longest on taking it in. Someone who already
  knows reacts with recognition, not surprise. Not everyone reacts to every word.
- **The listener acts.** One reaction for each line: a nod, a look away, a hand going still, a
  breath held. Their mouth stays closed; they may breathe, smile or start to speak, but never
  shape the speaker's words.
- **Groups**: each person their own reaction at their own moment, never all at once unless they
  share one cue. Background people get a place, a pose and a small task each, in their own
  sentences. They don't stare at the lead or move together.
- **Name everyone present in every shot.** Someone left out of a shot's words tends to vanish.
- **Reactions carry over.** A set jaw or a held look goes into the next shot. A new angle never
  resets a face the audience has already seen change.
- **Keep the line on its speaker** when the model makes the voice and the lips together: the
  lips must be seen to match. Cut to a listener for half a second to a second only on a
  reaction the scene needs. On a clip voiced afterwards, or silent, the listener's face is
  often the better shot. Thirty ready reactions are a kit at https://oztend.com/academy.

## 6. Who speaks

- **Two speakers in a clip at most.** Three or more turn to mush: move the rest on.
- **One mouth at a time**: "Only Bisi's lips move on her line; Dayo listens with his mouth
  closed." Point at people by their picture and one fixed name, spelled the same every time
  (section 11). Never re-describe a face, hair or clothes the picture shows.
- **Masks**: the person speaks with no mouth movement; the mask stays still; the chin, the head
  and the shoulders carry the line.
- **Creatures**: every voice has one mouth. Keep the person's lips closed while the creature
  sounds, and describe its voice as real sounds in layers, from the chest out.
- **A silent thought** has no quotes and closed lips. A hug or a slap is contact, and contact
  is `motion-director`'s.

## 7. Lines: words, timing, delivery

- **Every line has a verb.** Speaking, a person wants something from the other: to warn, to
  tease, to beg, to test, to stall. Write the want beside the line, with an action. "Don't
  open that," to warn: she steps between him and the door. The same words, to tease: she
  smiles and slides the box towards him.
- **Short lines, one thought each.** Cut any line that tells the other what they both know.
  Real mouths take a breath first, restart once ("I... no."), let an ending trail: once a
  scene, not every line.
- **How to write it**: who says it, how and to whom, then the line in quotes, word for word,
  in its own language, named: `Dayo (carefully, to her hands, in English): "Mummy, the visa
  came."` The note goes before the quote; after it, it may be read aloud. If the field's help
  marks speech another way, follow that exactly.
- **Each line once**, and say how many: "Two lines are spoken, one by Dayo, one by Bisi." A
  line written twice may be said twice. Quotes go only around words that are spoken.
- **A short gap between two speakers' lines**, or they merge or one gets lost. After their
  line, the speaker keeps living: a breath, a look down, a listen. Never "freezes".
- **Never pin a movement to a word in quotes** ("as she says 'go'"): the words may appear on screen.
  Give the order or the moment instead.

**The count, one rule for every voice.** A line takes its words ÷ 3 in seconds, plus 0.3 s,
and never goes faster than 3.5 words a second. With the breaths and gaps, a whole scene
averages about 2.5 words a second. Check it against the first take; in a language with long
words, time one line aloud.

- A breath before the first line, nobody speaking on the first frame; 0.1-0.3 s between two
  speakers' lines; about 1 s after a reaction. The last line ends 2 s before the clip does,
  so it isn't cut off and the clip ends on a reaction.
- Heavy, grieving or menacing lines run slower: about half as much time again. A quarrel
  feels fast because its lines are short and cut into each other, not because the words are
  rushed: keep the count and shorten the lines.
- A clip of about ten seconds holds about 18 words. Three or four lines in one clip is a lot;
  past that, lines get merged, dropped or doubled.
- **If it doesn't fit, cut words or split the clip.** Never ask for faster speech: rushed lines
  sound robotic. Show the sum beside the beat map. With times (`shot-sheet`), each line gets
  its own window. A voice made first sets the clock: time the clip to its real length.

**Lips that match**: the speaker near and large in the frame, turned no more than three-quarter
away; the lips shut neatly as the final word ends. No lines in slow motion. A laugh comes after
the line, not inside it. A line said in effort lands its words on the movements.

## 8. The voice

Mood words give a stock voice. Build it from its parts, one choice each: **age**; **pitch**
(deep to high); **tone** (warm, thin, thick, hollow, nasal, from the chest); **texture** (husky,
rough, breathy, dry, cracked, smooth); **pace** against the count, and where they pause;
**breath** (heard before lines, short breaths through the nose, out of breath). Then **the
accent**, locked ("a Lagos accent, the same in every line"), **what shapes the voice now**
(cold, whispering, running, through a mask), and "natural speech with real breaths".

- **Words that make effects**: "demonic", "evil", "epic", "trailer voice", "robotic". Describe
  the sound instead: low, rough, slow, a dry breath.
- **No two voices alike.** No two in a cast share pitch, tone and pace. If two collide, change
  two of those for one of them, and tell the person.
- **An accent that drifts** (often towards a general American sound): name it in the voice line
  of every clip. If it still drifts, describe how it sounds (the rhythm, which syllables carry
  the weight, how the vowels sit) rather than repeating the place.
- **The same voice in every clip**: the voice line goes in unchanged wherever they speak; a
  reworded voice is a new voice. If `get_details` lists reference sound clips, a saved voice's
  `file_id` from `get_my_context` can go there as their sample, the same one every time.

## 9. A card for each character

One short card per person, before their first clip, headed by their picture and fixed name.
Behaviour and voice only: the picture carries the face, the hair and the build.

> **@Image1, Auntie Bisi**, who runs a tailoring shop on a busy street.
> Who she is: talks while her hands work; never asks for help; shows love by fixing things
> (a hem, a collar, a plate of food); hides worry behind a joke.
> Eyes: on the cloth, the needle, the tape; on a face only once she has decided something.
> Voice: early sixties; low; warm and a little husky; slower than the count when it matters;
> a short breath through the nose before she disagrees; a Lagos accent, the same in every
> line; natural speech with real breaths.
> Body: sits square at the machine; stands in two moves, a hand on the table; turns eyes
> first, then head, then shoulders. Habits (one or two a clip): bites the thread off;
> smooths a seam flat with her thumb. Never (for you): raises her voice, cries in front of
> him. Loud moment: once, she slaps the tape on the table, then picks it up and measures on.

- **In a prompt**: the voice line, unchanged, in every clip where she speaks; from the rest,
  only what this moment needs. The "never" line is for you: write its opposite as what she
  does ("she stays seated"), never as a "no" line, since a thing named in a ban tends to appear.
- Never give a character a personality from their looks, their skin or their sex.

## 10. Singing

How a video follows a song, and which route makes a performer sing to a file, is
`music-video`'s. The performance inside a singing shot is this guide's:

- **The sound drives the mouth.** Never write mouth or jaw shapes. The whole face sings (jaw,
  cheeks, brows, neck, breath) because of what the line means.
- **A partner and a want for every line**: who they sing it to and what they want from them,
  changing from line to line.
- **One body direction** in physical terms: where the weight sits, where the force goes, how it
  meets the beat. Cut any choice every music video has (the slow sway, eyes closed throughout).
- **One mouth.** Only the singer's lips move; in a duet each sung phrase belongs to one
  performer. Without the track, never invent its timings; say so when lips can't match a song.

## 11. A worked scene

Auntie Bisi (@Image1) sews in her shop (@Image3). Her son Dayo (@Image2) comes to say he is
leaving the country. Spine: Dayo wants her blessing; Bisi wants him not to see she is hurt.
Neither says it; she gives him a shirt instead.

| When | Who | Line | Verb | Eyes on | The listener |
|---|---|---|---|---|---|
| 0–1.5 s | | | | Bisi: the needle and the cloth | Dayo stops in the doorway, an envelope in hand |
| 1.5–3.5 s | Dayo | "Mummy, the visa came." | to win her blessing | her hands, not her face | Bisi's foot leaves the pedal; the machine stops |
| 3.5–5 s | | | | Bisi: the shirt under the needle | Dayo runs a thumb along the envelope's edge |
| 5–8 s | Bisi | "Come and try this one." | to keep him a moment longer | the collar she is smoothing | Dayo's shoulders drop; he steps in |
| 8–10 s | | | | Bisi: the collar, the shirt held to his chest | Dayo looks down at her hands; his breath catches |

The sum: Dayo's 4 words at the count take 1.6 s, plus a breath. Bisi's 5 words take 2 s,
slowed by half again to 3 s. Her last word lands at 8 s of 10, 2 s before the end, so the
clip ends on a reaction.
The subtext: her words are about a shirt; her hands are saying goodbye.

> @Image1 is Bisi; @Image2 is Dayo; the shop is @Image3. Exactly two people in the shop.
> Bisi sits at the sewing machine on the left of the frame, already sewing, eyes on the
> needle. Dayo stands in the doorway on the right with a brown envelope. At 1.5 s, Dayo
> (carefully, to her hands, in English): "Mummy, the visa came." Bisi's foot lifts from the
> pedal and the machine stops; her eyes stay on the cloth, lips pressed together. Dayo's
> thumb runs along the envelope's edge. At 5 s, Bisi (low and slow, smoothing the collar, in
> English): "Come and try this one." Dayo's shoulders drop and he steps in. She stands and
> holds the shirt to his chest, eyes on the collar; his eyes go to her hands and his breath
> catches. Two lines are spoken, one each; only the speaker's lips move. [Camera and light in
> `video-director`'s words.] Sound: the machine's rattle, then traffic outside. No music.

Quote the clip with the hardest acting first, and start only after the person's yes to its
price. Ask one thing: "Does she feel right, or shall I change how she plays it?" Then the
rest, each its own quote and yes, with the same cards and voice lines.

## 12. When the acting rings false

Change the one thing the person pointed at, then quote again. The way to mend a take (one
change a run, the log, going back, when to stop) is `fix-a-take`'s.

| What you see or hear | The fix |
|---|---|
| Staring into the lens | A target for the eyes in every beat. Delete every camera word near a face |
| Closed or glowing eyes | Eyes open, and where they look; delete soft-lid words and "burning" or "piercing" |
| Puppet turns, the whole body at once | Eyes, then head, then shoulders; a big turn from the feet |
| A statue: nothing moves | Something they are already doing as the shot opens; the head moves with the breath |
| Over-acting, mugging, a tic | Swap the feeling word for one small action, smaller in a closer shot; write a habit once |
| A blank face | Give the line a verb and the hands something to do |
| A smile at the wrong moment, or acting lost in a wide | Say what the face does then, in that shot; in a wide, move it into the body |
| A frozen listener | One reaction for each line, mouth closed |
| The reaction comes before its cause | "Only after he says it does she..." |
| A face resets after a cut | Carry the look into the next shot's words |
| Extras stare, overact, move together or vanish | Name each one in that shot: a place, a pose, a small task, each its own sentence |
| A robotic, rushed or same-speed voice | Cut words to the count; a breath and a pause; each voice its own parts and pace |
| The voice changes part-way | The same voice line every clip; voices that differ; a reference sound clip if offered |
| The accent drifts | Name it in every voice line; then describe how it sounds |
| A monster or effects voice | Delete the effect words; describe the sound plainly |
| Both mouths move, or the wrong one | One named speaker per line; "only her lips move"; two speakers at most |
| A masked face's mouth moves | Keep the mouth still; let the chin, head and shoulders deliver the line |
| The last word is cut off | End the last line 2 s before the clip does; end on a reaction |
| A line said twice, or changed | Each line once, word for word, and the count of lines stated |
| The delivery note is read aloud | Put the note before the quote |
| Words appear on screen | Unpin any movement from a word in quotes; give the moment instead |
| The lips don't match | Fewer words; the speaker nearer and larger, no more than three-quarter turned |

## 13. Never

- Never write a feeling on its own, or describe a face in words when its picture is sent.
- Never ask for faster speech to fit a line, or promise speech `get_details` doesn't show.
- Never put the camera or the lens in a sentence about a face, or change a line unsaid.
- Never make a real person say or do something without their clear yes, and never start
  anything the person hasn't agreed to at its price.
