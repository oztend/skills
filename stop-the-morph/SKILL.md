---
name: stop-the-morph
description: Use when something in a clip must keep its shape, count, owner or place, such as a face that slides into another face, an extra arm or leg, a prop that changes or doubles, two look-alike people who merge or swap clothes, a crowd that clones, a painted figure that comes alive, damage that spreads, or a clip that has already morphed. Covers the list of everything on screen with one fixed name and a count for each, the risk scan before writing, lock lines tied to what should be seen, who holds what and in which hand, screen sides inside the clip, object states from first frame to last, staging that removes a risk, testing a lock fairly, and the fix ladder when it morphs anyway. Not for keeping a face the same across many pictures and clips (use character-lock), the floor plan and the sides across cuts (use scene-staging), how bodies move (use motion-director), effects and transformations (use effects-director), or other faults in a take (use fix-a-take).
metadata:
  version: "1.0.0"
  updated: "2026-12-19"
---

# Stop the morph

A morph is the model changing its mind part-way through a clip. A face slides into the next
face, one staff becomes two, a goat grows a fifth leg, a painted bird flies off the wall. It
happens wherever the pictures and the words left something open. This guide closes those gaps
before anything is made, and closes them one at a time when they open anyway.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two voices.
If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid run is its own quote
and its own yes. `character-lock` keeps a face the same across pictures and clips;
`scene-staging` keeps the floor plan and the sides across cuts; this guide keeps everything the
same inside one clip.

## Where morphs come from

- **A design with no picture.** The model redraws it every take, sometimes every frame.
- **A part with a look-alike beside it.** Two arms, a staff beside a spear, twins, two drums.
- **Fast or crowded movement.** The start and the end are drawn; the middle is guessed.
- **Contact and cover.** Where bodies overlap or a thing is hidden for a moment, it can come
  back changed.
- **The last seconds.** Once the action is done, the model starts inventing.

Close a risk in this order: **a picture, then simpler staging, then words.** Words are the
weakest of the three.

## 1. The on-screen list

Before writing, list everything that will be seen. The list stays in your notes; what goes
into the prompt is its content, said plainly where it matters.

| For each | Write down |
|---|---|
| A fixed name | One name, used word for word every time: "Zainab", "the blue clay jar". A second name for the same thing ("the potter", "the woman") can read as a second person |
| Its picture | The file that shows it, or "no picture, words only". With a picture, say only its job, never what it shows |
| A count | Anything that could multiply: people, legs, arms, jars, drums, wheels |
| Its risk parts | Any part with a twin close by; a thin or loose part (straps, fringes, ropes); a part big enough to swallow the one next to it |
| Rest pose and facing | How it stands when nothing happens, and which way it faces |
| Owner and hand | Who holds or wears it, in which hand, with what grip |
| Side and depth | Left or right of the frame, near or far, and what it stands, sits or leans on |
| Its state | How it starts (full, open, lit, wet, whole) and every change, with the moment and the cause |

A list for a clip of a potter and her apprentice:

- **Zainab**, @Image1. One woman, seated at the wheel, facing the right of the frame. Left of
  the frame, near.
- **Musa**, @Image2. One boy, standing, right of the frame, a step behind the wheel.
- **the blue clay jar**, @Image3. Exactly one; two handles. Zainab's, both hands. Starts
  half-built and wet; by the end it is whole and still wet.
- **the wheel**: in the place picture; the only wheel in the room.

In the prompt, tie each name to its picture the first time ("Zainab, the woman in @Image1"),
then use the same name every time. People with no picture are roles ("a customer at the
door"), each in their own sentence. Name each picture as its field's help says.

## 2. Counts

- **Say how many, as what is seen:** "exactly two people in the yard", "the goat has four
  legs", "one drum, on the left".
- **Count what you want; never name what must stay out.** "No other people" puts people in
  mind. The count alone does the work.
- **Small groups stay counted.** A group you can place one person at a time holds; a large
  crowd comes out loose, so let it be heard more than seen.
- **A thing already in the place picture** must not be added again, or there will be two:
  write "the only table".

## 3. The risk scan

Read down your list against this table before you write a word.

| Risk on the list | What tends to happen | What to do |
|---|---|---|
| A person, creature, machine or handled prop with no picture | Redrawn each take | Make its picture first; words only for passing extras |
| An unusual body: six legs, two legs on a beast | Pulled to the common shape | A picture showing the count in every view, and the count in words |
| A sheet whose views disagree | The fault comes back in every take | Count legs, arms and wheels in each view; remake the sheet first |
| Words that describe a part differently from its picture | The part follows the words | Take the words out and point at the picture |
| A part beside its look-alike | The two merge or swap | A part lock; the whole thing in frame; keep the move near it small |
| An oversized part: a huge collar, wide shoulders | It swallows the head or arm beside it | Say the neighbour stays in view for the whole shot |
| Thin or loose parts: a cape, ropes, fringes | Change shape frame to frame | A picture of it; one way it moves: "the cape swings as one heavy piece" |
| A fast swing or throw | The tool changes shape on the way | Give the swing its own moment; keep the tool in view, side-on |
| A prop held late in the shot | It drifts or doubles once its job is done | Holder, hand and place stated to the last frame |
| Two people alike in build or clothes | They trade faces, hair or clothes | Different colours and shapes; each garment owned; kept apart |
| People told to stand far apart | They drift close | Something between them: a stall, a lane, a low wall |
| A sideways move | Becomes a move the way the body faces | Turn the body first, or move the camera instead |
| A turn of the head alone | Becomes a turn of the whole body | Name what stays still: the shoulders, the hands, the feet |
| A small reaction | Comes out bigger | Pin the body still, or cut to a close-up for it |
| A crowd in a reveal | Forms rows and stands still | Clusters, gaps, arrivals one by one, busy from the first frame |
| A small contact: a strap, a fingertip on a string | Goes missing | Fill more of the frame with it, or let it have a shot to itself |
| Painted, printed or carved figures | Come alive | Say they are flat paint, or carved stone, and never move |
| A prop whose picture is sent before it is due | It is there from the first frame | Send it only from the shot it appears in, or say when it enters |
| An area that must stay empty: the sky, a dark corner | Fills | Say what it is: "the sky stays clear and empty" |
| A signboard or mural seen from a second angle | Doesn't match how it looked the first time | Show it from one angle only |
| Damage during the shot | Grows beyond what was asked for | Say exactly what breaks; everything else keeps its shape |
| A long limb or tail near a group, late in a long shot | Reaches over the people | Keep them apart, or end the shot before the reach |
| A symmetrical place: a corridor, an arch | Pulls the subject to the centre | A view from one side, looking along it at an angle |

## 4. Lock lines

A lock says once, in plain words, what must stay as it is, as what should be seen. Any "never"
sits inside the lock, tied to the thing it protects; it never stands alone as a ban. Write one
lock for each real risk from the scan, after the action, and stop there: a wall of rules
muddles some models more than it helps. Lines that must agree count as one.

With a picture, a lock points at it and adds only what the picture can't carry: counts,
weight, size against a person, who holds it, where it is, its state. It never describes the
look. Shapes worth having, written fresh each time:

- **The design holds.** "The blue clay jar keeps the exact shape of @Image3 for the whole shot:
  exactly one jar with two handles, heavy with wet clay, about the height of Zainab's forearm."
- **A part holds.** "The drummer's strap stays exactly as in @Image4, over his left shoulder,
  for the whole shot; it is never a second drumstick, and there is exactly one stick, in his
  right hand."
- **Two people stay two.** "The yellow wrap is only Kehinde's and the green cap is only
  Taiwo's; neither ever takes the other's clothes, hair or face."
- **Owner and hand.** "The short stick stays in Musa's left hand to the last frame."
- **Sides.** "Kehinde stays on the left of the frame and Taiwo on the right for the whole
  shot."
- **What points where.** "The hose points at the wall the whole time, away from the children."
- **What stays still.** "Only her head turns; her shoulders stay square to the wheel and her
  hands stay on the clay."
- **How far a move goes,** in body units: "the elephant lowers its trunk a hand's width, no
  further, so only the tip touches the water."
- **Paint stays paint.** "The lions on the mural are flat paint on the wall and never move."
- **Empty stays empty.** "The sky stays clear and empty."
- **The background keeps living.** "Everyone in the market keeps moving in their own way to the
  last frame: weighing, talking, turning, each a moment apart from the others."
- **Strain adds, never replaces.** "After the fall her face, hair and clothes are the same;
  dust on her knees and a torn hem are all that is new."

## 5. Who holds what

- Every handled thing has a count, an owner, a hand and a grip, said when it first appears.
- It changes hands only at a written moment, and the one receiving grips before the one giving
  lets go.
- Once its job is done, a held thing can drift or double: keep its holder and place stated to
  the last frame.
- Two things that look alike share no describing words: "the long staff", "the short stick".
- In a sentence with two people of one kind, use names, not "he" or "she".

## 6. Screen sides inside the clip

- Say who is on the left and who is on the right of the frame, near or far, at the start.
- A change of sides is an event with its moment: "halfway through, Taiwo steps past Kehinde
  to the left of the frame".
- Use the frame's left and right for places on screen, and the body's own left and right for
  hands and attachments. Never mix the two in one sentence.
- Sides across cuts, and the line the camera keeps to: `scene-staging`.

## 7. Object states

- A state changes only by a visible action at a stated moment: the lamp is lit when her hand
  turns the key, not before.
- What breaks stays broken, what gets wet stays wet, what is spilled stays spilled, to the last
  frame.
- Say the change that is allowed and keep the rest: "the pot cracks along one side; its shape
  and colour stay as they were".
- In a clip of several shots, each shot opens on the state the one before left: `shot-sheet`
  places that line.

## 8. Staging beats wording

When a lock fails once, change the staging before you change the words again.

- **Size in frame.** Someone doing something hard is large in the frame with hands and feet in
  view.
- **View.** Limbs stay separate in side and three-quarter views; anyone lying down or bent over reads
  best in profile.
- **One fast thing at a time.** Everything else slower, or after it.
- **Riskier shots, simpler camera.** Crowds, hands, liquids, fast moves, mirrors and
  transformations get a still frame or one steady move, and one light.
- **Focus.** Everything sharp for contact, hands and several people.
- **Look-alikes** get different colours and shapes, and a couple of body widths between them
  except at the moment of contact.
- **The last seconds** are written as carefully as the first: nothing new starts, people go on
  living.
- **The sheet's pose becomes the default pose.** Open near it, and have held things drawn on
  the sheet the way the film needs them (`character-lock`).

## 9. Pictures do most of the work

- **One picture, one job,** said in a line: "@Image1 is Zainab: her face, hair and clothes,
  not the room."
- **Check every sheet before any clip.** The same number of legs, arms and wheels in every
  view. A fault in a picture comes back in every take.
- **Words and pictures agree.** A word that disagrees with a picture wins, and the part
  changes. With a picture, leave its look out of the words altogether.
- **A group** holds better on a few clearly different pictures than on many.
- **No picture for something meant to be tiny, far off or hidden:** a picture makes it large
  and whole.
- **A picture drawn in another style** carries that style in. Make new pictures in the look of
  the film.

## 10. Test a lock fairly

On a model with a **Repeat number** (`get_details` lists it), keep the number and change one
line, as `video-director` says: whatever changed came from that line. That is the fairest test
of a lock or a staging change. Each run is still its own quote and its own yes.

**MAGI-2.** MAGI-2 - Text to Video, MAGI-2 - Image to Video and MAGI-2 - Reference to Video
all carry a Repeat number, which suits careful single takes where things must hold. Write in
plain sentences, a paragraph for each beat, with the locks after the action. Reference to Video
asks what each reference is for: give each one its job by name, never a description of what it
shows. Lengths and how many files: `get_details`.

## 11. When it morphs anyway

1. **Find where it starts.** `check_clip` is free and says where the clip cuts. Then
   `cut_frame` a moment before the change and at it. If this app can't open pictures, ask the
   person what they see at that second.
2. **Name the trigger,** as a guess: a contact, something passing in front, quick movement, a
   crowd, the final seconds.
3. **Climb one rung a run:**
   1. The part that changed has no picture: add one.
   2. A move set it off: make it smaller or slower, split it into its steps, or end the shot
      before it.
   3. A part turned into its look-alike: add a part lock that names what it became.
   4. Change the staging: the view, the size in frame, the spacing, the colours, a still
      camera.
   5. Make it two shots, or keep the good part: a short bad stretch at the start or end is
      trimmed in the person's own editor for free.
   6. Last, change the design: a part that keeps merging gets a new shape or colour, in a new
      picture.
4. **One change a run,** on the same Repeat number where the model has one, so you know what
   worked. Two failed wordings: stop changing words and change the staging or the picture.
5. The rest of the mending, and when to stop: `fix-a-take`.

## Never

- Never describe a reference picture in words. Point at it and give it a job.
- Never call one thing by two names.
- Never keep something out by naming it. Count what you want instead.
- Never stack locks for things that aren't at risk.
- Never change two things in one run while hunting a morph.
- Never reword a refused job to get past the refusal.
