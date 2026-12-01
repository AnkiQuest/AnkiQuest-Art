# Quest-chan chibi

OpenAI's built-in image generation tool drew two chibi faces from
Quest-chan's full-size headshot. The tool did not report a model identifier.
The [review sheet](review.png) compares the original with both candidates
on light and dark backgrounds. Candidate A, the closed smile, supplies
the face master.

The drawing was fitted inside a 1044-pixel square and centred on a
transparent 1254 × 1254 canvas. The cleanup clears alpha values below 5
and isolated specks. The [prompts](prompts.md) and
[measurements](measurements.json) identify both designs and the selected
source and master.

The [chibi pose sheet](core-review.png) shows all eight core poses on
light and dark backgrounds, with a 64-pixel preview of each. The walking
wave supplied the body proportions for the six other full-body poses.
Each keeps the two flashcards clipped to the high bun and the trail
outfit from the full-size design.

The [pose prompts](core-prompts.md) record both candidates for each of the
seven full-body drawings. The [pose measurements](core-measurements.json)
record the framing and the SHA-256 hashes of each selected source and
master.
