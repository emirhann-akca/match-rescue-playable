# Match & Rescue: HTML5 playable ad

A single-file playable ad concept. Three match-3 moves under a rock walk it down the board. It falls into the lava vent and plugs it, and the king is saved.

**Play it:** https://emirhann-akca.github.io/match-rescue-playable/

<img src="preview.png" width="300" alt="Match & Rescue playable">

## What's in it

- One `index.html` (about 37 KB) with no libraries; all art is drawn on canvas in code.
- A designed opening board with deterministic refills. Following the hint takes 3 moves with 1, 2 and 1 cascades, and no first move can win instantly.
- After that, a quiet assist keeps at least one move that drops the rock.
- The lava creeps until the first touch, then rises, and surges after each of the first two moves.
- A correct move that is already cascading cannot lose to the timer.
- Hint hand, swap and refill animations, particles, screen shake and a persistent CTA.
- WebAudio sound, unlocked on touch.
- Win and lose end cards; the win card is fully tappable, and the lose card offers a retry.
- Portrait and landscape layouts; the mute button sits bottom-left, inside the safe area.

## Ad network hooks

- MRAID: `ready`, `viewableChange`, `sizeChange` and `open`.
- ironSource dapi: viewability, audio volume, `adResized` and `openStoreUrl`.
- Meta: `FbPlayableAd`.
- Google: `ExitApi`.
- Mintegral: `gameReady`, `gameEnd` and `install`.
- The render loop stops while the ad is hidden.
- Pointer events, with a touch-event fallback for old WebViews.
- Funnel events are exposed on `window.__playableEvents`.
- Store URLs are placeholders.

## Testing

Tested in headless Chrome:

- win (3 moves), lose and retry paths
- portrait, landscape, small-phone and tablet layouts
- a mocked MRAID container
- random play

No console errors in any of these runs.
