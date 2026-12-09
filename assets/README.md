# Assets

Served as-is at `assets/...` (relative path, so it works under GitHub Pages' sub-path).

```
sprites/   PNG, power-of-two sheets where practical; name as thing-action.png (em-walk.png)
tiles/     Tilesets and Tiled maps (.tmj JSON)
audio/     (none yet) Sound and music are synthesised in code (src/sfx.ts, src/music.ts):
           no files, nothing to license. Any sample added later must be CC0, with an
           .mp3 or .m4a (iOS Safari doesn't play .ogg), and its source URL and licence listed
           below.
fonts/     Web fonts or bitmap fonts
```

Fonts in `fonts/` (all SIL Open Font License 1.1, licence text beside each):
- `Cinzel-Variable.ttf`, `CinzelDecorative-Bold.ttf`: Cinzel and Cinzel Decorative (Natanael
  Gama), the heroic look's titles and pop-ups. `OFL-Cinzel.txt`.
- `DancingScript-Variable.ttf`: Dancing Script (Pablo Impallari), Mrs Claus's handwriting in
  the letter at the end of Chapter 1. `OFL-DancingScript.txt`.

Record the source and licence of every third-party or AI-generated asset in `CREDITS.md`
at the repo root before it is committed.

## Audio sources

None: every sound effect and all the music is synthesised with Web Audio at run time
(2026-12-08). The melodies are public-domain carols (Jingle Bells, We Wish You a Merry
Christmas, God Rest Ye Merry Gentlemen, Deck the Halls, Silent Night) or written for this game;
see `src/data/audio.ts`.
