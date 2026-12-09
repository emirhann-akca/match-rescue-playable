# Match & Rescue: HTML5 playable ad

A single-file playable ad concept: the first touch is a real match-3 swap, and clearing the column drops the rock that saves the king from the rising lava.

**Play it:** https://emirhann-akca.github.io/match-rescue-playable/

<img src="preview.png" width="300" alt="Match & Rescue playable">

- One `index.html`, about 34 KB, no libraries; all art is drawn on canvas in code.
- Hint hand, swap and refill animations, particles, screen shake, sound after the first touch, a persistent CTA and win/lose end cards with retry.
- Portrait and landscape layouts.
- The board always keeps at least one move that frees the rock, so the player cannot get stuck.
- Runtime hooks for MRAID (`ready`, `viewableChange`, `open`), ironSource dapi, Meta `FbPlayableAd`, Google `ExitApi` and Mintegral (`gameReady`, `gameEnd`, `install`). Pauses when hidden.
- Store URLs are placeholders.
- Tested in headless Chrome:
  - win, lose and retry paths
  - both orientations
  - a mocked MRAID container
  - random play with no console errors
