---
name: cast-director
description: Use when the person has a story, a script, a series or an ad with more than one person in it and wants the cast decided before any picture is made, or when their cast looks alike, reads wrong at a glance, or was cast by skin colour. Covers listing everyone who appears or is heard, the casting read (side, role, status, how they wear what they have, and the one person each must read opposite to), groups, crowds, children and beings that are not human, an appearance card with a reason beside every guess, where origin comes from (the story first, then its time, family, names and who lives there), ages as numbers, keeping faces apart, plain words for skin and hair, the line-up check, and handing each person on to be made and saved. Not for making the pictures or the sheet (use character-lock), creatures, monsters and machines (use creature-design), the story interview (use story-bible), directing an episode (use drama-director), how people act (use acting-director), or casting a real person who has not agreed.
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Cast director

Casting decides who the viewer roots for before anyone speaks. A cast that reads at a glance
carries the story. A cast of look-alikes, or one where every villain shares one skin, sinks
it. This guide decides the cast in words, person by person, before anything is made. It is
talk only and costs nothing.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Other guides take over
from here:

- `story-bible`: the story itself, when the person has only an idea.
- `character-lock`: each person's pictures (full body, close-up, the sheet with one readable
  face), their outfits, looks and states, and saving them.
- `creature-design`: a being with no human body.
- `drama-director` and `series-and-show`: the episode and the season around the cast.
- `acting-director`: how each person moves, looks and speaks.
- `scene-plates`: the places they stand in.

## 1. What you need first

Call `get_my_context`. Saved characters may already be part of this cast. A saved one keeps
its look; ask before using it.

Then ask at most three questions, in one message, each with the default you will use:

1. **The story.** A script pasted as it is, a few lines, or an idea. Default: work from what
   they gave.
2. **Where and when.** The country, the town or village, the year. Default: the person's own
   setting and audience, said in one line.
3. **What it is for.** A drama, an ad, a series, posts. Default: a drama.

"Just do it" means take every default and list them in one line. Never invent a person, a
relationship or a fact the story gives differently. With only an idea, `story-bible` first.

## 2. List everyone

- Every person who appears, speaks or is heard gets one line, named as the story names them.
- A **group** that acts as one (scheming sisters, a jeering crowd, a boss's hangers-on) is one
  entry with one role. More than a dozen unnamed people are a crowd: a count, what they share,
  where they stand.
- A **voice off screen** is still cast: its origin and age decide the accent and the voice.
- Mark each one's **body**. A person (masks, armour, make-up or a glow still make a person); a
  person-shaped being whose face or skin is not human; or a creature with another body plan.
  A person who rides or calls up a creature stays a person. Someone who changes form takes
  the body the story shows most. Beings with no human body go to `creature-design`.
- Mark every **child**: anyone the story shows under 18 throughout.

## 3. The casting read

For each person decide four things, from what they do in this story, never from a name:

1. **Side.** Lead (the story follows them, or they are a lead's love), opponent (works against
   a lead; the viewer wants them caught), supporting (stands by a lead, or shows what is
   happening to one), or a working part (one task: the gateman, the conductor, the nurse at
   the desk).
2. **Role**, exactly one, from the side's set:
   - Lead: **underdog** (looked down on, holds a power nobody sees yet, turns the tables),
     **protector** (their power is plain from the start and used for the lead), or **pure
     heart** (good rather than powerful; the moral anchor).
   - Opponent: **oppressor** (harms in the open, with power they hold) or **impostor** (harms
     behind a false face: plays innocent, or takes someone's place).
   - Supporting: **witness** (reacts to a lead's rise or fall: serves, watches, films, bows) or
     **ally** (a friend, relative, mentor or the comic relief, never above the lead they
     stand by).
   - Working part: the job.
3. **Status**, how much they show on screen: low, mid, high, or low to high for one who rises.
4. **Presentation**, how they wear it: natural, restrained, showy, staged, or the clothes of a
   job.

Then two more:

- **Reads opposite to**: the one person they must never look like. The underdog and whoever
  wrongs them; the pure heart and the one who hurts them.
- **The read**: one sentence, two lines at most, of who this person is to the viewer and what
  the viewer feels, with status and presentation at the end: "The widow the whole market
  overlooks, who has kept every receipt. Low to high, natural."

Hard cases:

- Two roles fit: take the one they play most in this story.
- A wrongdoer for one moment (a rude customer, a pickpocket) is a working part, not an
  opponent.
- A group takes the role its people play together; a working part only when it plays none.
- A child is never an opponent, and nothing in a child's read is romantic.
- Someone who changes sides is cast by what they do most; the change is a look, later.

## 4. The appearance card

One card per person. Every line carries its value and where it came from: **story** (the
author said it; keep it word for word) or **proposal** (your choice where the story is
silent, with its reason in a few words). Never pass a proposal off as a fact.

| Line | What goes there |
|---|---|
| Age | A number. "Late twenties" in a script is 28 |
| Origin | The people or place they come from, and the step that decided it (section 5) |
| Skin | Tone and undertone, plainly: "rich brown, warm golden undertone" |
| Hair | Texture, length, colour, how it is worn, named by what it is |
| Build and height | The body as the story first shows it |
| Face | Three or four features from different parts of the face |
| Marks | Only those the story gives, or proposals the person agrees, each with its side as seen in the picture |
| Glasses | Only if worn always |
| One true detail | Something real about them that is not a cliché |

Leave a line blank rather than guess against the story. A later change (they gain weight,
they cut their locs, they age) is a look made later with `character-lock`, never a change
to this card.

## 5. Where origin comes from

Decide each person's origin in this order, and note the step beside it:

1. **What the story says.** An origin the author states wins.
2. **History, culture and family.** The time and place, and blood relatives, who share an
   origin.
3. **A name plus the setting.** A name clearly of one people, in a story set where that
   people lives. A common name alone says nothing.
4. **Who lives there.** A place of one people casts everyone from it: a village in Ekiti, a
   Maasai homestead in Kajiado, the court of old Benin. A mixed city casts the lead and their
   family from its largest group and spreads the others across the peoples who really live
   there, on both sides of the story. Never only among the opponents or the working parts,
   and never a different people for each new face in turn, for show.
5. **An invented world** takes the real place it is clearly modelled on.

When nothing in the story decides it, cast from the person's own setting and audience. For
most people using Oztend that means African casts. Say the choice in one line; never make a
speech of it.

Under the order:

- Never decide origin from hair, build or clothes.
- Skin never decides origin. A skin the author gives only rules out what it contradicts.
- Origin never decides skin, eyes or hair. One people spans many tones. A family shares an
  origin, not one skin. Adoption, mixed heritage and unknown parents are real: ask, never
  flatten.
- Skin never decides who is good, who is rich or who is the villain.
- Someone who crosses into another world keeps the world they come from.
- A being's origin is its kind and its world, never an invented human people.

## 6. Ages and children

- Write every adult's age as a number. "A young woman" drifts older; "a woman of 26" holds.
- Keep the story's ages. Never raise a teenager to 18 or more, and never make anyone older or
  younger to fit a scene or get round a rule.
- A child is written as a child, at their true age, with a child's own face: round eyes and
  full cheeks while small, a longer face nearing the teens. Never an adult face made smaller.
- Children in a cast are invented. No real child's face, even with a parent's yes.
- Elders are cast as fully as anyone: grey hair, lines and a slower walk written plainly.

## 7. Keep the faces apart

A cast of look-alikes is the commonest mistake. Two people who share a scene differ in at
least three of these: face shape, nose, lips, brows, hair, build and height, one mark.

- Never tell two people apart by skin, origin or age alone. Change the face, hair and build.
- One signature piece each, never shared. Matching glasses or matching chains merge people.
- The two people who read opposite to each other differ most of all, in shape, tone and
  stance: soft against sharp, faded against polished, alone against a crowd.
- The Academy (oztend.com/academy) has a bible of clothes and colour by role and a kit for
  making a whole cast hold. If the person gives you one, follow its tables exactly; this
  guide's rules still hold. If not, work from this guide and mention them once, plainly,
  never as a push.

## 8. Words that keep a cast true

- **No beauty words.** Words that praise a face push every face to one stock face and pale,
  slim and smooth it. Describe build, hair, clothes and manner.
- **Name skin plainly, once**, with its undertone. Never "exotic", never a food word.
- **Name hair by what it is**: a short natural of tight coils, cornrows straight back,
  knotless braids to the waist, locs tied back, a low cut with waves, a silk press, a wig
  named as a wig. "Curly" and "afro hair" drift.
- **Headwear keeps the face open**: a gele, a head wrap, a hijab, a kufi, with the face fully
  in view. A covering over the face is a look made later, never the base.
- **Modest dress in positive words**: what is there ("a closed front, sleeves to the wrist"),
  never what isn't.
- **Signatures, not caricatures.** A bold person is bold through hair, tailoring, colour and
  props, never through a body or face pushed by where they come from.

## 9. The line-up check

Read the cast back as a table, and check before anything is made:

- Each person's role reads with the sound off, from clothes, build and stance alone.
- No two people could be mixed up at phone size.
- Sort the cast by skin tone in your head. If the sides sort with it, recast.
- Peoples other than the largest group sit on both sides, not one.
- Every story fact is kept word for word; every proposal is marked as one.
- Every child is a child, at their true age, nowhere near romance or villainy.
- No beauty words, no real person's face without their yes, no look-alike of anyone famous.

Hand it over in this shape, one row each, then each person's read:

| Name | Side and role | Status, presentation | Reads opposite to | Age | Origin, and why | Skin | Hair | Build | Face and marks |
|---|---|---|---|---|---|---|---|---|---|

Ask the person to change what they want. Their yes to the cast costs nothing; nothing has
been made.

## 10. Hand them on

- Make the lead and the one they read opposite to first. They define each other; the rest
  follow.
- Each person goes to `character-lock` with their card turned into its words: age and origin,
  skin, face, marks and hair, build, then the outfit. Names stay out of what a model reads.
- A person built from someone's own photos follows `character-lock`'s rules for real people:
  their own face, or the face of an adult who has agreed.
- Beings with no human body go to `creature-design`; a real animal in the cast goes to
  `character-lock`'s animals section.
- Every picture is quoted where it is made, with its own yes. Nothing is quoted here.
- Saving works as `character-lock` says: `ask_to_save` with `kind` `character`; the person
  finishes it on Oztend.

## 11. Recasting

- Recast only people who are new or whose part changed. A saved character keeps its look.
- A new relative follows the family rule: the same origin as the relatives already made, a
  skin and face of their own.
- When the person disagrees with a proposal, theirs wins. When they ask for what this guide
  rules out (every villain one skin, a child as the villain, a real person who hasn't
  agreed), say why once, plainly, and offer the nearest thing that keeps the story.

## Never

- Never cast from skin, or let skin decide side, status or role.
- Never take origin from hair, build, clothes or a common name.
- Never invent a fact, a mark or a relationship and pass it off as the story's.
- Never raise or lower an age the story gives.
- Never make a child an opponent, or put a child near romance.
- Never use a beauty word.
- Never cast a real person's face without their yes, or a look-alike of anyone famous.
- Never quote or start anything from this guide.
