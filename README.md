# Jiggle Puppet

Upload an image, drop jiggle pins on the squishy parts (like After Effects' puppet tool), then drag, throw and poke it. Spring physics does the rest.

- Jiggle pins (pink) with per-pin radius, wobble speed, bounciness and left/right/up/down travel limits
- Anchor pins (yellow) keep areas rigid; the Protect brush (B) paints exact no-move areas (Alt erases)
- Goo: glossy green stencil gel on a goo background layer. Goo points (W) ride on the subject and smear the goo around wherever they travel (or paint / wipe, per point), with smear strength / pickup / thinning / streak controls; the Goo brush (G) wipes by hand or paints goo exactly where you want it (Paint goo mode or Alt). Wipes replay into exports. Export layers: everything, each layer separately in one go (background, goo, subject), any single layer, or everything but the goo — same frame and timing so they line up
- Autosave: image, pins, protect paint, recorded take, settings and reference background are kept in the browser, so closing or reloading the tab restores your work
- Peel tool: lift the image off like a sticker or tattoo stencil, with backing paper, curl shading, shadow, and stencil ink (or a faded copy) left behind. Release to stick back, stay lifted, or peel off
- Canvas presets: Instagram Reel 9:16 (1080×1920), 4:5, 1:1, 16:9, custom
- Record a take, then export a PNG sequence with alpha (zip or folder), WebM with alpha, or MP4
- Reference background for lining things up; it's never exported

Single static `index.html` (three.js from CDN). Open it in Chrome for the best export support.
