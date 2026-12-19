# HoopStrategy

A two-step basketball flashcard game prototype for kids 7 to 10 on iPad. Each card shows the point guard's view of the court. Step 1 picks the move, step 2 picks the finish. Animated overlays show the right play, and wrong picks lead to "Risky" or "Turnover" outcomes.

## Run it

Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000

then visit http://localhost:8000.

## Files

- `index.html`: the whole game (markup, styles, script, card data)
- `plays.html`: the Playbook, an animated top-down play list (offense and defense). Play data lives in the `PLAYS` array; coordinates are in feet
- `playeriq.html`: PlayerIQ, the coaches board. Animated offense and defense plays on a half court, with grade and skill settings, follow-a-player, stop-at-the-read and a huddle view
- `colorlab.html`: Color Lab, a coloring book app. Places a photo on a letter page, turns it into line art, then paints under the lines with marker, watercolor and eraser (WebGL). Also starts blank pages for free drawing. Tools: pencil, outline marker (solid black, optional smooth path on lift), marker with Ink (transparent, Prismacolor-like) or Paint (opaque, Posca-like) medium, watercolor brush, eraser. Up to 6 layers, each with an ink tint (multiply) and an opaque paint surface, plus a locked line art layer. Pages save in the browser (IndexedDB). Its own manifest is `colorlab.webmanifest` so it installs to the Home Screen separately
- `images/card01.webp` to `card10.webp`: the card art

Card data, including overlay paths and answers, lives in the `CARDS` array in `index.html`.


Color Lab icon credits: pencil, brush and eraser icons from Lucide (https://lucide.dev), ISC license.
