---
name: scene-staging
description: Use when a scene must be staged before any clip of it is written or priced, for a short film, an episode, an ad or one carefully planned clip. Covers the point of the scene in three lines, staging from the turn backwards, a floor plan seen from above with every side of the place accounted for, where each person and thing stands and what they touch, the light the place really has, filmed from the shadow side, the one line every cut keeps to and its screen rule, camera marks tied to a height on the body, and a shot list where every shot has its size, camera, near and far layers, action, line (kept on its speaker), first frame and last frame, plus the views of the place to make. Not for whether the scene works as a story (use story-check), the words for one shot (use video-director), several shots written into one generation (use shot-sheet), or making the pictures (use scene-plates and character-lock).
metadata:
  version: "1.1.0"
  updated: "2026-12-20"
---

# Scene staging

A scene is staged when you can say, for every shot, where each person stands, where the
camera stands, where the light comes from, and which side of the frame each person keeps.
Given a staged scene, a model draws a place that holds together. Given a list of moments, it
guesses the room again in every shot, and the cuts stop matching.

This guide stages one scene in words, before anything is written for a model or priced. It
is talk only and costs nothing. Changing a plan is free; changing takes is not.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own the
parts around this one:

- `story-check`: whether the scene earns its place, and where it turns.
- `video-director`: the words for one shot, the camera language and the light words.
- `shot-sheet`: several timed shots written into one generation.
- `acting-director`: faces, eyes, reactions and how lines are spoken.
- `stop-the-morph`: fixed names, counts and who holds what inside one clip.
- `scene-plates` and `character-lock`: the pictures of the place and the people.
- `short-film`: the film's picture list, carrying a scene from clip to clip, and joining.
- `drama-director`: a drama episode or a drama ad, with its timing, clips and stops.
- `anime-episode`: staging cards for a chase, an impact or a memory, in one drawn look.

## 1. What you need first

Ask at most three questions, in one message, each with the default you will use:

1. **What happens**, and any line spoken, word for word. Default: no line. Never invent one.
2. **Who and where**, and what pictures exist. Call `get_my_context` for saved characters
   and places, and ask what else the person has. Default: what is listed there.
3. **How big.** How many shots, and whether the scene is one generation or one clip a shot.
   Default: three shots. In a film, `short-film` chooses the route.

"Just do it" means take every default and list them in one line. Never invent a light the
place doesn't have, a saved thing the person hasn't got, or a line.

## 2. The point of the scene

Three lines before any drawing:

- **Whose scene it is.** The camera stays closest to this person.
- **The moment not to miss.** One moment: the stitch, the look, the coin on the counter. It
  gets the clearest shot.
- **The last frame.** What is true when the scene ends, as a picture: where each person is,
  what is in their hands, where their eyes go.

If you can't say what has changed between the first frame and the last, the scene isn't
ready to stage. Use `story-check` first.

### Stage it from the turn backwards

The floor plan says where people are; the blocking says what it means. Work back from the
change:

1. **What changes**: exactly one thing. Who knows, who holds power, what is decided or
   broken, who is in danger.
2. **The turn and its decisive line.** It gets the strongest, longest shot.
3. **One staging move per turn**, two at most in a scene. Over-staging doubles the length.
4. **Power without a word**: the witnesses placed before the event; who sits and who stands;
   the deciding thing in a hand, in view; who may come close; the avoided look; the humbled
   one lower than the witnesses. Use the setting's own signs of rank: who kneels to greet,
   who sits first at the family meeting, who holds the envelope.
5. **Real mechanics.** Models play actions slower than written. Name the hand, the grip, the
   point of contact and where it ends: "her open right palm across his left cheek; his head
   turns with it, his feet stay planted".

## 3. The floor plan

### The place is a box, and the camera is inside it

Name what is at each side: front, back, left, right, above and below. Then say what is behind
the camera in each shot. A model fills a side it has no picture of with a copy of what it
can see, and people start drifting to one spot. So every side the camera faces needs a
picture of that side, or one plain sentence saying what is there.

Draw it from above, as text. For example:

```text
                 NORTH: shelves of folded cloth
  WEST:                                           EAST:
  door to the lane   K . . . . . . . A [table]    sewing machine,
  (orange street                                  the lamp on its stand
   light outside)     C3          C2     C1
                 SOUTH: a rail of finished clothes, a long mirror
```

### Anchors and contact

- Pin every person and thing to something visible: "at the door end of the table", "on the
  second shelf from the top".
- Say what each one stands, sits or leans on: "on the low stool", "shoulder against the
  door frame".
- Show closeness through the body, not the word "near": "her knee against the table leg",
  "the helmet hanging from his left hand".
- Count what the place picture already holds. A thing already in it isn't added again, or
  there may be two.

### Light from the place

- List only the light sources the place really has, and where each one is.
- Put the camera on the person's shadow side. The main light is beyond them, or beyond and to
  one side: it falls on the face's far half and rims the cheek, hair and far shoulder with a
  thin bright edge. The near side sits in soft shade, filled by light off a nearby surface.
- Light from the camera's side flattens a face. Use it only on purpose.
- For two people facing each other, put the main light beyond the line between them. Both
  faces then show their shadow side from the camera's side of the line.
- A turn or a walk sends the camera round with them, so it stays on the shadow side. That is a
  reason for the camera to move.
- A light that changes during the scene (power cut, a lamp switched on, a car passing) is a
  story event. Give it a shot and a moment.
- `video-director` has the words for writing light into a shot.

### The line and the screen rule

- Name the scene's line: the route someone walks, or the line joining two people.
- From first shot to last, the camera keeps to one side of that line. Each person then keeps their
  side of the frame, and their direction of travel, on every cut.
- Write one screen rule in frame terms that holds in every shot: "the door and Kunle are
  always frame-left; Adaeze looks frame-left to him." Every shot's words repeat it the same
  way.
- To cross the line on purpose, show the crossing: the camera moves across within a shot, a
  shot taken right on the line comes between, or a new wide shot shows the place again. Then
  write the new rule.
- From the far side of the line, a person seems to travel the other way. Don't write that
  they turned round when only the camera moved.

### Camera marks

- One mark a shot: C1, C2, C3. Pin each to an anchor ("at the end of the rail") and to a
  height on the body ("at her hands", "just below her eyes", "at his chest").
- Check the place can hold the distance. A small room means a close camera and a wide view. A
  far, flattened look needs real distance: a doorway, a corridor, the opposite corner.
- Note which side of the place each mark looks at. Those sides are the views to make.

## 4. The shot list

One row a shot, every field filled. "Not sure" in any field means the shot isn't staged.

| Field | What goes in it |
|---|---|
| Shot | Its number, and its length: a talk shot is its line and a breath either side, inside the lengths the model offers (`get_details`) |
| Size | Where the edges of the frame crop the body: "from the knees up", "her hands and the hem" |
| Camera | Mark, height on the body, angle on the face, the side of the place it looks at, one move and what starts it |
| Layers | Near, middle, far. Near is a soft thing that belongs to the place; far is the place, alive |
| Action | One thing, in the order the body does it |
| Line | The exact words and the action they ride on, or "no line" |
| First frame | Each person's spot and facing, what each holds and in which hand, already moving |
| Last frame | Pose, place, hands and eyes at the cut, still alive |

### Rules for the list

- **One action and one camera move a shot.** Two actions, or a move that needs a change of
  pose halfway, make two shots. More happening than a shot has time for is one of the
  commonest ways a take breaks.
- **Every move has a cause and a moment.** The camera answers something that moves: it rises
  as she pulls the thread tight; it steps back as he comes in. Moves towards or away from a
  person are followed better than moves to the side, so let the person's own movement set
  the direction.
- **Come in late.** Open in the middle of the action: on a detail in someone's hands; through
  someone watching; through a reflection; walking in beside someone; on a sound or a
  reaction, with what caused it shown after. A wide shot of the place with nobody in
  it is no opening. It also tends to copy the place picture as the first frame.
- **See the place from somewhere new.** Each shot looks from a viewpoint other than the place
  picture's own. The picture gives the materials and the light, not the framing.
- **The face first, then what it sees.** The knock happens, heard from out of frame; the shot
  list shows the face that hears it before the door. Hold the cause back for as long as
  the scene will stand it. A face never reacts before the knock itself (`acting-director`).
- **Neighbours differ.** Between two shots, change at least two of four: the side of the frame
  the person is on, the angle on the face, the height, how wide the view is. No run of three
  shots at one height. Roughly every third shot looks past a real thing of the place. A
  reflection at most once a scene: it can draw the person twice.
- **Keep the line on its speaker** when the model makes the voice and the lips together: the
  lips must be seen to match. A listener gets half a second to a second, only on a reaction
  the scene needs or on the decisive beat. On a clip voiced afterwards, or silent, the
  listener's face is often the shot, the speaker past the frame's edge, the listener's eyes
  pointing where they are.
- **Everyone in frame has a task.** Name each person in every shot they are in, with their
  side. `stop-the-morph` keeps names and counts fixed; `acting-director` gives the tasks.
- **Rhythm.** Two shots alike, then the turn with the camera's biggest answer, then a quieter
  shot. No three moves of one kind back to back. In a tall frame, never more than 5 s
  without a close face, and nothing wider than the waist except one wide view a scene.
- **First frame follows last frame.** Each first frame is the last frame before it: the same
  places, hands, eyes, wet or dry, open or shut. Nobody appears where the shot before didn't
  take them. A thing that moves has a route: its holder, the hand it is in, and where it ends up.
- **Alive to the cut.** At every last frame the action is done and the person still breathes,
  listens, glances. The scene's last shot is medium or close, never a wide view of the place.
  An episode's last scene ends on a face a second or two after the change lands, and cuts
  hard: no freeze, no "To be continued".

## 5. Shapes for a short scene

- **Arrive, look, speak.** Coming in mid-step; what they look for; the line, on their face.
- **Reaction, cause, choice.** A face that sees something; the thing seen; what they do.
- **Outside, then in.** Watched through a door or window; the same moment inside, closer; the
  face that changes.
- **One walk.** A single shot that follows the person through the place, with points along
  the way and a time for each (`shot-sheet` writes it).

## 6. Hand it over

Show the plan in this order, short:

1. The three point lines.
2. The floor plan, the light and the screen rule.
3. The camera marks.
4. The shot list.
5. The views of the place to make: one for each side a mark looks at, and a reverse view if a
   shot looks back. In a film they go on `short-film`'s picture list; `scene-plates` makes
   them. Thirty ready drama places, each with its plan and light, are a kit in the Academy at
   https://oztend.com/academy.
6. Open points: anything still not sure.

Read it back, and change what the person wants. Then the shots are written: in one
generation with `shot-sheet`, or one clip a shot with `video-director`. In a film,
`short-film` carries the scene from clip to clip. Nothing is quoted from this guide; each
clip is quoted where it is written, with the person's yes to its price.

## 7. Check before you show it

Answer each for yourself. "Not sure" means fix the plan, or list it under open points.

1. What has changed between the first frame and the last, and which line turns it?
2. Where does the scene come in, and why there?
3. Which action does each line ride on, and is each line seen on its speaker?
4. In each shot, what sits near, in the middle and far off, and which way is the light?
5. Does the camera see the shadow side, with the person away from the frame's middle?
6. Has each shot a single action, a single move with its cause, and a last frame you know?
7. Is each first frame the same as the last frame that comes before it?
8. Is every side the camera faces covered by a picture or a sentence?
9. Does every shot keep the screen rule?
10. Is anything a real person, a brand or someone else's story? Take it out; keep the idea.

## 8. A staged scene

- **Point.** Adaeze's scene. Night, her tailor's shop in a market lane, the power gone. Kunle,
  the delivery boy, waits at the door for the wedding dress. Not to miss: her teeth cutting
  the last thread. Last frame: she holds the dress out to frame-left, eyes on Kunle.
- **Plan.** As drawn in section 3. She sits at the table facing the door.
- **Light.** The lamp on the machine stand behind her right shoulder (white, close, the main
  light); the street light through the door (orange, far). No bulb: the power is out. The
  marks are on the south side, so her near cheek is in shade, the orange touches the front of
  her face, and the lamp draws a white edge on her far cheek and hair.
- **Screen rule.** The door and Kunle are always frame-left; Adaeze looks frame-left to him.

```text
1  Size: her hands and the hem.  Camera: C1, low at the table top; rises from her hands
   to her face as she pulls the thread tight.  Layers: a soft fold of lace near; her
   hands and needle; the dark door with Kunle's shape against the orange far.
   Action: draws the needle through the last bead, pulls the thread tight.  Line: none.
   First frame: right hand lifting the needle, left hand flat on the hem, eyes down.
   Last frame: her face, eyes on the hem, the thread taut in her right hand.
2  Size: Kunle from the waist up.  Camera: C3, by the door's south side, at his chest;
   steps half a pace closer as he shifts the helmet to his other arm.  Layers: the
   door frame soft near; Kunle; the lane's light behind him.
   Action: shifts the helmet, looks frame-right to her.
   Line: Kunle, "Madam, her mother has called three times." once the helmet is under
   his arm.
   First frame: Kunle in the doorway, helmet in his left hand, eyes on her.
   Last frame: helmet under his right arm, eyes on her, waiting.
3  Size: Adaeze from the chest up, three-quarter.  Camera: C2, a little below her
   eyes, between her and the door; steps back half a pace as she lifts the dress.
   Layers: the table's edge and lace soft near; Adaeze; the lamp's glow and the shelves
   dim behind her.
   Action: bites the thread, lifts the dress towards the door.
   Line: Adaeze, "Tell her it's ready." as the dress comes up.
   First frame: thread at her teeth, dress across her lap.
   Last frame: the dress held out to frame-left, eyes on Kunle, breathing hard.
```

Views to make: the shop looking north across the table to the shelves; the door wall with
the lane beyond, at night. Pictures: Adaeze, Kunle, the dress.

## 9. When the plan shows trouble

`fix-a-take` mends a take. These faults start in the staging, so mend the plan first.

| What shows in the takes | Where it starts | Change in the plan |
|---|---|---|
| People drift to one spot; a wall appears that isn't there | A side the camera faced had no picture or sentence | Add that view, or one sentence for it |
| Sides swap between shots | A mark crossed the line | Move the mark back, or show the crossing |
| Every shot looks like the place picture | Shots opened wide, or from the picture's viewpoint | Open closer, from a new viewpoint |
| Faces flat, lit from the front | The marks are on the light's side | Move the marks to the shadow side |
| Two shots in a row feel like a jump | Fewer than two of the four things changed | Change the height and the side, or the width and the angle |
| The person appears twice | A mirror or window in more than one shot | One reflection a scene at most |
| The shots read as one thing and then another | The scene doesn't turn | `story-check` |

## 10. Never

- Never quote or start anything from this guide.
- Never invent a line, a light source, or a saved thing the person doesn't have.
- Never describe a person's or a place's picture in words. Point at it, and write only what it
  can't show: where they stand, what they hold, what has changed.
- Never stage with real people, brands or other people's films. Keep the idea, in plain words.
- Never name camera gear or lens numbers. Say what the view shows.
