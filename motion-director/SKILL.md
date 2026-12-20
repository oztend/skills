---
name: motion-director
description: Use when the person wants bodies to move well in a clip, such as a fight, a chase, a fall, a jump, a dance, a crowd, a sport, or an animal or creature on the move. Covers planning each key action from the ready stance to where it ends, physics written as cause then effect, weight, contact and recoil, the contact budget for fights, how long each action takes, walks and runs, falls and slow motion, crowds that live, dance phrases, gaits for animals and creatures of every body plan, the camera for action, taking the movement from the person's own filmed take, and checking the take at six moments. Not for faces, looks and speech (use acting-director), keeping people and things the same shape inside a clip (use stop-the-morph), magic, powers and transformations (use effects-director), the camera and the words for one shot (use video-director), several timed shots in one clip (use shot-sheet), designing a creature (use creature-design), or a take that came out wrong (use fix-a-take).
metadata:
  version: "1.1.0"
  updated: "2026-12-20"
---

# Motion director

Bodies give a clip away. Feet slide, a blow lands on nothing, a fall floats down like paper, a
crowd stands like a photograph. A model draws what it can picture clearly, so this guide makes
the movement clear before the model sees it: what holds the body up, where the weight goes,
what is touched, what answers, and where it all ends.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two voices.
If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step is its own quote
and its own yes. `video-director` chooses the model and owns the camera words; `shot-sheet`
lays several shots against the clock in one clip; this guide owns what the bodies do.

## Keep it playful and our own

- Action stays sporting or playful: sparring, a staff drill, a wrestling bout, a race, a chase
  after a runaway goat, a tumble on a dance floor. Nobody bleeds and nobody is badly hurt. A
  fall ends with the person getting up, winded and dusty.
- No real fighters, athletes or dancers, and no moves, costumes or set pieces from films, games
  or comics. Invent the people and the style.
- If a job is refused for what it shows, say so plainly. Never reword it to get past.

## 1. Before you start

Ask one thing at a time, only what is missing:

1. **What happens**, start to end, in their words. Keep their verbs.
2. **Who moves.** How many, and are there pictures of them (`get_my_context`)? A character or
   creature with no picture changes shape as it moves: offer `character-lock` or
   `creature-design` first.
3. **The ground.** Sand, wet tiles, a dusty yard, stairs, a boat deck. It decides grip, sound
   and what flies up.
4. **Has the person filmed the move?** A dance or a fight phrase they act out on a phone
   carries more than any words.

Then choose how the movement is made. What is on offer changes: check with `find` and
`get_details` each time.

| The movement | The way |
|---|---|
| Plain action words can carry it: a run, a jump, one blow, a fall | Words, on a video model that takes the character's pictures (`video-director` chooses it) |
| An exact dance, a fight phrase or a stunt the person can act out | Their own take as the movement. `previs-to-prompt` says how to film it. Where offered: Ditto Studio's Motion mode, or a model that takes "the moves to copy" beside a picture (Kling 3.0 - Motion Control, Wan Animate - Move) |
| The take as a guide beside the character's pictures | A model whose `get_details` lists Reference videos |
| A path through set poses | A first frame, a last frame and, where listed, middle frames (Kling 4.0 - Video) |

## 2. Plan each key action

Only the actions that matter get this. Answer each question in a few words before writing.

1. **Why.** To reach, to dodge, to show off, to escape. The why sets the speed and the size.
2. **Ready.** What comes first: the eyes find the target, the knees bend, a breath, the weight
   loads onto one leg.
3. **What holds them up.** Which foot, hand, knee or seat carries the weight now.
4. **Which way.** What moves first, in which direction, how far, in body units: a step, an
   arm's length, to chest height.
5. **Weight.** How the weight travels: a push off the back foot, a lean that becomes a step.
6. **Touch.** Where and when contact comes: a heel on the step, a palm on the wall, staff on
   staff.
7. **What answers.** The body, the clothes, the thing touched and the ground, each in turn.
8. **Where it ends.** The new stance, what stays changed, and the small life that goes on.

Changes of support go in order: the new support is placed before the old one leaves.
Kneeling, sitting, rising, crawling and climbing are each a short list of supports, one after
another, never all at once. A pose is built from the hips and chest outwards, joints bending
only as joints do.

## 3. Physics: cause, then effect

Write each action as a chain, in order: **cause, contact, answer, what changes, what is left.**

> Kofi's staff comes down on Yaw's raised staff with a dry crack. Yaw's arms give a hand's
> width and he slides half a step back, sand spraying from his heel. A short furrow stays in
> the sand where his foot dragged.

- **Nothing moves before it is touched.** Dust lifts when the foot lands, never before. Keep
  the cause and its effect in one sentence, so neither drifts.
- **Weight, said once,** when a thing first appears, in one of four grades: light (flutters,
  drifts, settles late), everyday (moves with the hand), heavy (slow to start and slow to
  stop, two hands, the body leans into it), very heavy (the body strains first, the ground
  answers).
- **Every push pushes back.** The striker's arm rebounds, a thrower steps through to keep
  balance, a shove moves both people.
- **Thrown things arc and come down.** A jump has a real height and a real landing: knees
  bend, arms come forward, dust lifts.
- **Loose things lag, then settle.** A wrap, braids, a skirt, a bag on a shoulder swing on
  after the body stops, swing back once, and rest.
- **What changes stays changed.** A dented bucket, a furrow in the sand, dust on a shirt, a
  stool knocked over: to the last frame and into the next clip.
- **Things take thing-verbs.** A body verb said of a thing near a person ends up done by the
  person: gravel "scatters", it doesn't "spit".
- **Effects caused by movement** (dust, splashes, sparks off a blade on stone) stay small and
  come from the contact. Powers and magic: `effects-director`.

## 4. Time per action

Most broken action clips ask for more than their seconds can hold. Real actions take about this
long. These are starting points; the lengths a model offers are in `get_details`.

| Action | About how long |
|---|---|
| A glance, a flinch, a small reaction | a second or two |
| A gesture: a wave, a point, a shrug | about two seconds |
| Picking up, putting down, a throw | two to three seconds |
| Sitting down, or standing up | two to three seconds |
| A full turn of the body | four seconds or more; often better as a cut |
| One exchange in a fight, from strike to answer | about a second |
| A fall, from losing balance to lying still | two to three seconds |
| Walking | about two steps a second |
| Settling after a move | under a second |

- At most one or two events in any second. A second with three events loses two of them.
- Actions overlap as they do in life. Write them with "while" and "as": "she lands while her
  wrap is still rising". A list of actions joined by "then" is played one after another.
- A shot is one action and what it causes. Too much for the length: split it, as
  `video-director` says. Several shots in one clip: `shot-sheet` sets them against the clock.
- After the last action, the picture stays alive: breath, a look, dust still settling.

## 5. Fights

A staged fight is a dance with contact. The **contact budget** keeps it readable and keeps
bodies from melting into each other:

- **Touch, then part.** Bodies stay together only for a moment. After every contact, write the
  separation: who moves off, the distance, and toward which frame edge.
- **About one clean contact a second.** A fight of a few seconds is a handful of blows, not
  dozens. A flurry is a rhythm plus three or four written blows: "a fast run of blows, high,
  high, low; Yaw blocks the first two and hops the low sweep".
- **One grapple at most** in a clip, filmed wide enough to see both bodies whole.
- **Two people in the action at a time.** Others wait at the edge, watching, reacting late and
  each in their own way. Extra fighters call for extra clips, never a more crowded one.
- **Every blow has its hand or foot,** and every held thing its owner and hand. Look-alike
  fighters and props: `stop-the-morph` keeps them apart.
- **A strike starts in the feet.** The back foot pushes, the hips turn, the shoulders follow,
  the arm or leg comes last. Written once, it stops puppet arms.
- **A hit, whole:** footing, the strike, the contact with its sound and what flies, the answer
  (where the body goes and how far), the new footing.
- **Whoever is hit stays on their feet,** or goes down and gets up. No blood, no injury held
  on.
- **Effort shows in the breath** and a set jaw, never bigger than the blow. Faces:
  `acting-director`.
- **End after the blows land** and the fighters part: circling, breathing, sand settling.

## 6. Walks, runs and chases

- **A walk is weight passing from foot to foot:** heel down, roll, push off; hips and
  shoulders swing against each other. A body that glides is a walk with no feet written.
- **A run has a moment with both feet off the ground.** Speeding up needs a push; slowing
  needs two short braking steps; carried things bounce and swing.
- **Starts and stops show their cause:** a lean before the first step, a hand on a post to
  stop.
- **Groups never walk in step.** Each has their own pace and their own small business.
- **Film a walk from the side or three-quarter,** not head-on. A camera running alongside can
  make a runner look still: let stalls, posts or trees pass behind.
- **A chase:** both run the same way across the frame, shot after shot. Say the gap and how
  it changes ("Chidi gains two steps by the fruit stall"). Each obstacle is a contact with its
  own moment: an awning ducked, a crate jumped. One obstacle a shot.

## 7. Falls, jumps and slow motion

- **A fall is one continuous movement,** phases counted in order: the foot slips, the body
  twists, the hip lands, then the shoulder, a half roll, still. The name of a trick ("a
  flip") invites gymnastics: give the direction and the order of the phases instead.
- **A jump:** the push, the path through the air, what it lands on, the knees taking the
  weight.
- **Hard positions** (lying, hanging, crouched on a ledge) work best when the shot opens
  already in them. Moving while throwing or aiming: open in that pose and say the body keeps
  its speed and direction, or the model adds a pause.
- **The whole body stays in frame** for a fall, a jump or a flip. A limb that leaves the frame
  in a fast move can come back as two.
- **Slow motion** takes a whole shot. It opens at the peak of the move, not the wind-up, has no
  speech, and real speed comes back at a cut.

## 8. Crowds

- **A crowd lives only in the shot that shows it.** Name two people in it doing something,
  then a count word for the rest: "a woman haggling over a basket of peppers, a boy balancing
  a tray of bread on his head, dozens more behind them".
- **Small groups** can be placed one by one; a large crowd is better heard than seen.
- **Everyone has a job,** and they react late and differently, never all at once.
- **A crowd that forms rows and stands still** needs gaps, clusters and people arriving one by
  one, busy from the first frame.
- **People on the move:** where they come from and where they go are on different sides of the
  frame. Film at an angle to their path, not straight down it.
- **Busy where life goes on,** quiet at the moment that matters.

## 9. Dance

- **Write a phrase,** not "dances with energy": a starting stance, a motif, one or two
  variations, an accent, a finish.
- **The groove:** which part of the body keeps the beat (hips, shoulders, knees bouncing),
  grounded or lifted, sharp accents or flowing ones.
- **The whole body dances.** A small move of the hands repeated, or hopping on the spot, looks
  silly. Feet take paths a body can do; hands have a purpose.
- **A group:** each dancer's place, spacing and facing, the path to the next formation, nobody
  passing through anybody; shared accents, each with their own breath and gaze.
- **To a song:** count the beats to plan the phrase. It is a plan, not a promise of a match.
  Films led by a song: `music-video`.
- **Frame it** close enough to read the body and wide enough to see the feet on the accents.

## 10. Animals and creatures

- **Each one has its own gait,** written as its stride: which legs move together, how long the
  stride, how the weight lands.
- **Weight shows on landing.** A heavy beast's shoulders drop at each step, dust spreads, the
  ground answers. Big things take time to get going and time to come to rest.
- **Several animals** each land on their own beat, never in step.
- **The gait in words,** by body plan:

| Body | How it moves |
|---|---|
| Four legs | A walk sets down one foot at a time, back foot then front on each side; a trot moves diagonal pairs together, each pair opposite the other |
| Six legs, insects | Two sets of three, the front and back leg of one side with the middle leg of the other, taking turns |
| Eight legs, spiders | Two groups of four taking turns, with a ripple running from back to front |
| No legs: snakes, fish | A wave travelling down the body, growing towards the tail; a fish mostly in its back third, its fins beating faster |
| Wings | The tips trail behind the inner wing; the body lifts on each downstroke and sinks between |
| Soft blobs | Squash and stretch, keeping the same bulk |
| At rest, any body | Slow breathing, a small sway of the head, a little movement of the tail |

- **Count the legs** in the words and check them in the picture (`stop-the-morph`). An unusual
  body with no picture is pulled towards a familiar animal: `creature-design` makes it first.

## 11. Things in hands

- The eyes reach a thing before the hand does, and it leaves the table only after the hand has
  closed on it.
- A hand-off: the one receiving grips before the one giving lets go.
- Two props in a scene share no describing words. Tell them apart by count, grip and shape:
  "one long staff in both hands", "a short stick in his left hand".
- A thing swung fast changes shape on the way: give the swing its own moment, and keep the thing
  visible from start to end, seen side-on, never hidden behind the body.

## 12. The camera for action

`video-director` owns the camera words. For action, add only these:

- **Show the feet and the moment of contact.** A catch needs the hand and the thing in one
  frame.
- **A side or three-quarter view** keeps limbs apart; head-on stacks them into a knot.
- **Everything sharp during contact.** Shallow focus loses hands and feet.
- **A blow near the camera knocks the frame** once, in the direction of the hit, and it rights
  itself. Not every hit needs it: a steady frame reads cause and effect best.
- **Every camera move has a cause and a time:** it runs with the chaser, it rises as she jumps.
- **Riskier movement, simpler camera:** one move or none during a fight, a fall or a crowd.

## 13. Put it into the shot

The action goes into the shot words `video-director` gives. A sparring clip, with both cousins
on pictures:

> Kofi, the young man in @Image1, and Yaw, the young man in @Image2, spar with long wooden
> practice staffs on wet sand at low tide, late afternoon. Kofi stands on the left of the
> frame, Yaw on the right, two staff-lengths apart, both staffs held in both hands. Kofi
> steps in off his back foot, hips turning, and swings high; Yaw catches it on his staff with
> a dry crack, his arms give a hand's width, and he slides half a step back, wet sand
> spraying from his heel. They part and circle. Yaw sweeps low; Kofi hops it and lands with
> bent knees, his shirt still lifting as his feet touch. They step apart again, breathing
> hard, staffs up, the small waves running in around their ankles. A wide side-on view at
> waist height; the camera steps sideways with them as they circle. Sound: the crack of wood,
> their breath, the sea. No music.

Then the test: one shot, the hardest movement first, as `video-director` says. Quote it, say
the price, and start only after the person's yes.

Check the take for free. `check_clip`'s `barely_moves` true means the promised movement came out
too small. Then `cut_frame` at six moments: at rest, the move leaving, its peak, the settle, the
last frame, and for a loop the seam. A loop opens and closes on the same picture: a model that
takes a first and a last frame, with that picture as both.

## 14. When the movement is off

Change one thing a run. The full mending ladder is in `fix-a-take`.

| What the person sees | Why, usually | What to change |
|---|---|---|
| Feet slide or skate | No steps written; a tracking camera | Heel down, roll, push off; let something pass behind |
| A blow lands on nothing | No contact, or contact with no answer | Write the touch and the answer in one sentence |
| Puppet arms | The arm moves alone | The strike starts in the feet: push, hips, shoulders, arm |
| A fall floats or turns into gymnastics | A trick word; no phases | One continuous movement, phases counted in order |
| A pause in the middle of a move | The move was queued after another | Open already in the pose; say it keeps its speed |
| The fighters melt into each other | Too long in contact; too close; too many | The contact budget: touch then part, two at a time, wider |
| Hands pass through things | The grip isn't written | Eyes, then hand closes, then the thing moves with it |
| A landing has no weight | No weight grade; nothing answers | Say the weight; knees bend, dust lifts, cloth settles |
| The crowd stands still in rows | "A crowd" with no people in it | Two named jobs, a count word, clusters, arrivals one by one |
| Dancers move in lockstep, or barely move | No phrase; "dancing" alone | A phrase with an accent; each dancer their own breath |
| Too much happens, or it rushes | More events than seconds | Fewer actions; section 4's times; split the shot |
| An extra limb, or a face changes in the fight | A morph | `stop-the-morph` |

## Never

- Never show blood, a serious injury, or anyone hurt and left lying.
- Never copy a real fighter, dancer, athlete, or a fight or dance from a film, game or comic.
- Never ask for more events than the seconds can hold.
- Never let a thing move before it is touched.
- Never describe the character's picture in words. Point at it.
- Never start a take the person hasn't agreed to at its price.
