---
name: acting-director
description: Use when the person wants the people in a clip to act well, such as a look, a reaction, a pause, two people in a scene, or a line spoken like a person and not a reading. Covers turning feelings into behaviour, giving the eyes a job, one move per thought, holds and pauses, the listener's reaction, who speaks and how, fitting a line to the clip, and a short card for each character. Not for planning the shots and the camera (use video-director), a story told in several clips (use short-film), a clip that already came out wrong (use fix-a-take), or keeping a face the same (use character-lock).
metadata:
  version: "1.0.0"
  updated: "2026-12-18"
---

# Acting director

A model can't play a feeling. Write "she is sad" and you get a stock sad face; write
"realistic acting" and you get nothing. What a model can draw is what a body does. This
guide turns what the audience should feel into behaviour: where the eyes go, one move
for each thought, the pause, who speaks and how, and what the listener does meanwhile.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. The
`video-director` guide writes the shot (subject, action, place, light, camera, sound).
This guide writes the acting inside the action and the speech. Use both for a scene.

## 1. Before you write

You must know four things. Ask one at a time, and only for what is missing.

1. **Who is in it.** Each person's picture: a saved character in `get_my_context`, the
   person's own photo, or one made first with `character-lock`. The picture carries the
   face. Your words carry the behaviour.
2. **What happens**, in the person's own words.
3. **What the audience should feel by the end of it.** One word is enough. You won't
   write that word in the prompt; you write what causes it.
4. **Who speaks, and what they say.** Keep their lines word for word. If you change a
   word, say which and why.

Then read `get_details` for the model. It says whether the model makes sound and
speech, and the lengths on offer. If it makes no sound, the acting is silent: say so
before planning any lines. Add nothing about a model from memory.

## 2. Behaviour, not feelings

Swap every feeling word for something a camera could see. Small is better: one clear
action reads; three at once looks like over-acting.

| Instead of | Write what the body does |
|---|---|
| Sad | She looks down at her hands and turns her ring, slowly. She breathes out. |
| Angry | He sets the cup down too hard. His jaw sets. He doesn't look at her. |
| Nervous | She smooths her sleeve twice and glances at the door. |
| Happy | He laughs before the joke is over, then covers his mouth. |
| Afraid | She stops mid-step and holds her breath. Only her eyes move. |
| In love | He watches her talk and forgets the tea in his hand. |
| Guilty | He answers too quickly, then rubs the back of his neck. |
| Proud | She stands a little taller and lets the silence sit before she speaks. |
| Tired | He sits on the edge of the bed, one shoe off, and doesn't reach for the other. |

Leave out words that only praise acting ("realistic", "powerful"): nothing to draw.

## 3. Give the eyes a job

Eyes with nothing to do stare into the lens. It is the most common fault, and it ends
a scene at once.

- Give every person something to look at: "he watches her hands, not her face", "she
  keeps checking the door", "the boy can't stop looking at the cake".
- **The head leads, the eyes follow and settle.** A real person turns the head, then the
  eyes land on something and stay. Eyes sliding to the corners on their own look odd.
- Looking away is acting too. The moment someone stops looking says as much as a line.
- Never write "facing the camera" or "looking at the viewer" unless they talk to camera
  on purpose. Put them three-quarter on, or shoot over the other person's shoulder.
- **Eyelines between two people:** write the sides. "She is on the left, looking right
  at him. He is on the right, looking down at the table." Keep the same sides in every
  shot of the scene, so the cut doesn't flip them.

## 4. One move per thought, then a hold

A person thinks, moves, then goes still. The stillness is where we see them think.

- One movement for each thought, then a hold: "She reads the letter. She stops. She
  folds it in half and holds it to her chest." Then nothing, for a beat.
- Write the pause where it goes: "A beat." "She waits." "He doesn't answer."
- Give a clip three parts: people already in place at the start, the one beat in the
  middle, and a held look at the end. The hold is where the cut goes, and the next
  shot's first frame.
- Start people where the action begins: already seated, already in the doorway. Sitting
  down, standing up and stairs are where bodies warp.
- Two or three small actions a clip at most. More looks like fidgeting, whatever the
  person is meant to feel.

## 5. Reactions

The person listening is often the best shot in the scene. A face taking a blow, with no
words at all, can carry a whole film.

- Write what the listener does while the other talks: a slow nod, a look away, a hand
  tightening on the table, a breath held.
- **Nothing reacts before its cause.** "Only after the door slams does she flinch."
  "He hears his name, and a beat later he looks up." The reaction comes a little late,
  as it does in life.
- One cue, one visible reaction. Three reactions to one line is over-acting.

## 6. Two people in a scene

- Place them before anything happens: who is left, who is right, how far apart, what is
  between them. "The woman on the left, the man on the right, the kitchen table between
  them."
- Make them easy to tell apart at a glance: a different colour, build or something on
  the head. Two alike merge or swap.
- **Only one mouth moves.** Say who speaks and that the other keeps their mouth closed and
  listens: "Only the woman speaks. The man keeps his mouth closed; he looks at the table
  and nods once at the end." Point at people by what the model can see ("the woman from
  the first picture", "the man in the grey coat"), never by a name it can't.
- One speaker a shot is the safe way; two at most, the second line short. For a
  back-and-forth, film over one shoulder and answer from the other side in the next shot.
- Contact (a hug, a slap, a handshake) is where limbs fuse. Show just before and just
  after, and let the sound carry it.
- A third face in focus blends with the others. Keep anyone else soft in the background.

## 7. Speech

- **Every line has a verb.** Speaking, a person wants something from the other one. Write
  that want as a verb: to warn, to tease, to beg, to test, to comfort, to stall. Put an
  action beside it.

| Verb | The same line, played that way |
|---|---|
| To warn | "Don't open that." She steps between him and the door. |
| To tease | "Don't open that." She smiles and slides the box towards him. |
| To beg | "Don't open that." Her voice drops; she reaches for his wrist. |
| To test | "Don't open that." She watches his face to see what he'll do. |

- Write the line word for word, in quotes, with who says it and how, in the language it
  is spoken in.
- **Describe the voice as a body:** age, how deep, how fast, how much breath, which accent.
  Add "natural speech with real breaths", so it sounds like a person, not a reading.
- **Fit the line to the clip.** Count about two words a second for ordinary talk; fewer
  for slow, heavy or careful speech; a few more for a quick quarrel. Leave the first and
  last moments of the clip free: nobody speaks on the first frame, and people hold after.
  Allow for each pause and one breath. Read the length from `get_details`.
- **If it doesn't fit, cut words, or split it into two shots.** Never ask for faster
  speech: rushed lines sound robotic.
- Lips match best with the face towards the camera, no more than a quarter turn away, and
  close enough to see the mouth.
- Fewer lines, more face. A silent beat written as a face (the jaw drops, the shoulders
  sink) often says more than the line it replaces.
- The same voice in every shot: if `get_details` shows the model takes a sound file for
  a voice, a saved voice's `file_id` from `get_my_context` is its sample. Send the same
  one each time.

## 8. A card for each character

Write one short card for each person and put it, unchanged, in every shot they are in.
It keeps them the same person from shot to shot. Head it with how the prompt points at
them, not a name: the model can't see a name.

> The woman from the first picture, who runs a busy food stall.
> Who she is: quick, warm, never still. Talks while her hands keep working.
> Eyes: on the pot and the customers' hands, rarely on their faces.
> Voice: low and husky, unhurried, a laugh at the end of her sentences.
> Body: leans on the counter, chin up, always holding a spoon or a cloth.
> Habits: taps the counter twice before she names a price; wipes her hands on her apron.
> Never: shouts, sits down, looks at the camera.

The card is behaviour and voice only. The picture carries the face, the hair and the build.

## 9. Put it into the shot

Write the shot in the `video-director` order, with the acting inside the action and the
speech. For example:

> The woman from the first picture is already seated at the kitchen table, on the left.
> She turns an envelope over in her hands and doesn't look up. The man from the second
> picture stands by the door on the right, soft in the background. He says quietly, to
> stall her: "I can explain." She stops turning the envelope. A beat. She looks up and
> right, to his face, and holds it. Only he speaks; her mouth stays closed. Warm evening
> light from the window behind her. A medium close-up on her at eye level, three-quarter
> on. The camera pushes in slowly. Sound: a clock ticking, the fridge humming, no music.

- Test one clip first, the one with the hardest acting. Quote it, say the price, start
  only after the person's yes, and ask one thing: "Does she feel right, or shall I
  change how she plays it?"
- Then the rest, each its own quote and its own yes, with the same cards and voices.

## 10. When the acting goes wrong

Change one thing, the one the person pointed at, and quote again.

| What you see | The fix |
|---|---|
| Staring into the lens | Give the eyes a target. Three-quarter on, or over a shoulder |
| A robotic or rushed voice | Cut words. Add a pause and a breath. Describe the voice as a body |
| Both mouths move | Name the one speaker; the other keeps their mouth closed and listens |
| Over-acting | Swap the feeling word for one small action |
| Fidgeting | One move per thought, then a hold |
| A blank face | Give the line a verb and the hands something to do |
| The reaction comes too soon | "Only after he says it does she..." |
| The lips don't match | Fewer words, the face towards the camera, a closer frame |
| Everyone frozen | One action they are already in the middle of as the shot opens |

For anything else in a clip that came out wrong, use the `fix-a-take` guide.

## 11. Never

- Never write a feeling on its own. Write what the body does.
- Never describe a person's face in words. Send their picture.
- Never ask for faster speech to fit a line. Cut words.
- Never promise speech from a model when `get_details` shows no sound.
- Never change the person's lines without saying which and why.
- Never make a real person say or do something without their clear yes.
- Never start anything the person hasn't agreed to at its price.
