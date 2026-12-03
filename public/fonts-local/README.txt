Put your own font files here (.ttf, .otf, .woff, .woff2).
Use a font in a clip with: --font FileNameWithoutExtension
Example: file Lato-Black.ttf  ->  node render.mjs render intro --title "Hi" --font Lato-Black
Run "node render.mjs fonts" to see the names available.

Before opening Remotion Studio, run "node render.mjs fonts" from the project root
if you added or removed fonts. This refreshes index.json so Studio can find them.
