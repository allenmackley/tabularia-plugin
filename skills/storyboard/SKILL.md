---
name: storyboard
description: Storyboard a scene, chapter, script, or whole story in Tabularia — break it into shots or moments, lay them on a Timeline, and generate and pin a picture to each. Also builds a plain Timeline of events, a chronology, or one character's path. Use when the Writer asks for a storyboard, a shot list, storyboard frames, pictures or concept images of their scenes, a visual timeline, or a Timeline of what happens, and before you generate any image for their story or script.
---

<what-this-is>

A storyboard tells the story one picture at a time, so the Writer can look
along the row and see whether it plays. Each picture is one sentence of the
story. In Tabularia each sits on an Anchor, as that Anchor's Storyboard frame,
and the Timeline Drawer shows them in order under their lane.

Frames are planning material. They never print, export, or publish, and they
never go on the page. An illustration for the finished book is a different job:
use `finish-the-book`.

A storyboard is a sketchbook. Expect to redraw it, keep early frames rough, and
let the Writer throw any of it away. When the writing changes, the writing wins.

</what-this-is>

<choose-where-the-frames-go>

Read first: `tabularia_read_structure (outline)` for the `form` and the Books,
`tabularia_read_timeline (timelines)` for a storyboard or chronology already begun, and
`tabularia_read_timeline (anchors)` for frames already set, each reported as
`storyboardFrame`. Continue what is there rather than starting beside it.

- **A whole book or script, one picture a Scene or Chapter.** Use the Outline
  Anchors that are already there, from `tabularia_read_timeline (anchors)` with
  `anchorType: "outline"`. Make no Timeline.
- **One scene or sequence, shot by shot.** Use a Custom Timeline named for it,
  such as "Storyboard: the harbor chase", with one marker a shot.
- **Events with no pictures**, such as a chronology, a subplot, or where one
  character goes. Use a Custom Timeline and skip the picture steps. For Save the
  Cat or another named structure, use `story-structure-beats`.

If the Writer did not say how much to cover, do one scene. Twelve good frames
of one scene teach them more than sixty thin ones of the book.

</choose-where-the-frames-go>

<break-it-into-shots>

Read the passage in full with `tabularia_read_text (scene)` or `tabularia_read_text (window)`.
Work only from what it says.

Write each shot as one sentence with one subject and one action: "The wave is
coming straight for Ines." If the sentence needs "and", it is usually two shots.
Cut a shot that tells the audience nothing the last one did not. Look for the
fewest shots that carry the scene, not the most impressive ones.

Then decide, for each shot:

1. **Focal point.** The one thing everyone should be looking at: a face, a hand,
   the thing approaching. People cannot look at two places at once. The focal
   point is whatever the sentence is about, which is not always the main
   character; they can be small, at the edge, or out of focus.
2. **Pose.** What the body says about the thought. A pose that reads in
   silhouette does more than any detail of the face or costume.
3. **Framing and angle.** Wide for where we are, medium for what people do,
   close for what they feel, extreme close-up when only the eyes matter. High
   angle, low angle, or eye level. Whose view is it?
4. **Movement.** What the subject does and what the camera does, or that it
   holds still. In a still shot, the one moving thing draws the eye.
5. **The cut.** Where the eye is at the end of this shot and where the next one
   needs it. Put the next focal point in the same part of the frame when the
   action is fast, or let something carry the eye across: a look, a throw, a
   person walking.

Show the Writer the numbered list before you mark or draw anything. Changing a
sentence is cheap. This is also where a missing beat or a scene that never turns
shows up, so say so if you see one.

In a novel, "shot" means a moment the reader pictures. Keep the same questions
and leave out camera moves the Writer has no use for. Never write camera
directions into the Manuscript itself.

</break-it-into-shots>

<lay-them-on-the-timeline>

Skip this when the frames go on Outline Anchors.

1. `tabularia_create_timeline`, named for the scene or the thread.
2. `tabularia_mark_timeline` with entries, up to 20 a call. Put each at the sentence
   it shows, by `blockId` and paragraph `offset`, in reading order. Give a `to`
   only when the shot lasts over a stretch of text. Title each with its number
   and its sentence, shortened: "3. The wave comes for Ines". The call previews
   first; repeat it with the `confirmationToken` once the Writer agrees.
3. Keep each Anchor's id from the answer. That id, not the marker's, takes the
   frame.

Markers follow the order of the text, not the order of events. In a chronology
of a story told out of order, put the date or time at the front of each title
and tell the Writer the lane still reads in book order.

</lay-them-on-the-timeline>

<make-the-pictures>

Tabularia makes no pictures. Generate them with your host's own image tool. If
it has none, give the Writer the finished prompts and stop there.

**Settle the look once.** Before the first frame, write a short note you will
repeat word for word in every prompt:

- The medium. Default to a loose grayscale pencil storyboard sketch, unless the
  Writer wants finished art. Rough frames invite changes; polished ones look
  decided.
- The shape: 16:9 unless they say otherwise. Storyboard cards also come in 3:2,
  1:1, and 2.39:1. Ask for the nearest shape your image tool makes, and leave
  room around the subject for the crop.
- One line for each person and place: age, build, hair, clothes, and one thing
  that identifies them in silhouette. Take it from the book and from
  `tabularia_list_sheets`. Where both are silent, choose something plain and
  tell the Writer it is your invention. Do not write it into a Sheet.

**Draw one frame first** and show it. Ask whether the look and the people are
right, then do the rest.

**Write each prompt in this order:**

1. The look note's medium and shape.
2. Framing and angle: "low angle, medium shot".
3. The subject, its pose, and where it stands in the frame: "Ines, left third,
   braced, one arm thrown up toward the wave".
4. The focal point, and what leads to it.
5. The background, in a few simple shapes, or none. Let the light, the weather,
   and the place suit the state the person is in, and let them shift when the
   person does: a room that was cramped in the first frame can open up in the
   last. Where the book says what the weather is, the book wins.
6. The people and place lines that apply to this frame.
7. What to leave out: "one image, no panels, no words, no border".

Describe what can be seen. An image tool cannot draw "she realizes he lied"; it
can draw a woman gone still, with her cup halfway to her mouth.

**Lead the eye to one place.** Name one or two of these in the prompt, not all:

- Lines that run to the subject: a road, a dune, a railing, a pointing arm.
- The horizon set at the height of the face.
- An empty background, such as open sky, behind the subject.
- The only color, or the strongest contrast, on the focal point.
- Everything else soft, dark, or out of focus.

Clarity beats spectacle. If a frame is crowded, take things out before you add
anything.

**Make them one at a time.** One image is one frame, never a sheet of panels,
because each is pinned to its own Anchor. Give the image tool the approved frame
as a reference for the next, so faces and clothes hold; repeating the
description alone lets them drift. To fix a frame, change the one thing that is
wrong and say what must stay.

**Show movement with poses.** A still cannot pan. Draw the moment that says the
most, usually just before or at the peak of the action. When the focal point
changes within a shot, draw its start and its end as two frames with a marker
each. Leave out arrows and written notes, which image tools garble; the marker's
title says what moves. If the Writer wants arrows drawn, use them sparingly.

**Look at every picture before you pin it.** Redo it if:

- you cannot tell in a second where to look;
- it shows a different sentence from the shot's;
- a face, costume, or the side someone stands on changed from the last frame;
- there are extra limbs, extra people, or stray lettering.

Do not copy a frame from a film, imitate a living artist by name, or cast a real
actor's face. Describe the light, the line, and the mood you want instead.

</make-the-pictures>

<pin-each-frame>

For each picture:

1. Bring it into Images with `tabularia_add_picture`, handing over the file. If
   your host cannot hand over a file, use `tabularia_open_art_upload (picture)` and
   send the bytes in one PUT to its `uploadUrl`, which is a credential: never
   show it to the Writer. Title the picture as the marker is titled.
2. `tabularia_set_visual_identity_artwork` with `use: "storyboard"`,
   `targetKind: "anchor"`, the Anchor's id as `targetId`, and the `mediaId` the
   upload gave. Set `cardShape` to the look's shape, and put `focalPointX` and
   `focalPointY` on the shot's focal point so the crop keeps it.

Use `storyboard`, not `identity`, which would make the picture the item's icon.
Never use `tabularia_place_picture` here; that puts it on the page.

An Anchor holds one frame, and setting another replaces it. Do not replace a
frame the Writer set without asking. Replaced pictures stay in Images, and
`action: "clear"` with the picture's `mediaId` takes a frame off.

Then read `tabularia_read_timeline (anchors)` again and check that every shot has its
`storyboardFrame`.

</pin-each-frame>

<read-it-back>

Go through the frames in order, as an audience would, with no sentences to help:

- Does each picture say its sentence without the caption?
- Does the eye know where to go at every cut?
- Do wide and close frames alternate for a reason, or is every one the same
  size?
- Is it clear whose scene this is?
- If someone changes in this scene, can you see it by comparing the first frame
  with the last?

Redraw the weak frames, or offer a shot to cut. A cut is often the better fix.

</read-it-back>

<afterwards>

Tell the Writer how many frames are pinned and to which Timeline or Outline
level, any shot still without one, and anything you invented, such as a coat the
book never mentions. Say where to look: in the Timeline Drawer, the picture
button on that lane shows the row. A phone has no Drawer, so the pictures show
on a computer or tablet. Offer to redraw any frame they dislike.

</afterwards>
