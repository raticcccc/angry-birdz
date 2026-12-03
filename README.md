# Fortress Smash – WebAR poster (MC3101 Module 05)

Mind-AR + A-Frame image-tracking experience built on the Angry Birds key art.
Point a phone camera at the poster:
- Tap anywhere on the poster to fire a boulder from the wooden launcher and knock down the two stone block towers (20 blocks). Blocks above fall to fill gaps.
- Clear everything to unlock the golden gem and trigger the victory show: light rays, shockwaves, confetti, hologram, banner and jingle. Finish in 8 shots or fewer for the PERFECT version.
- Tap the glowing rings for info on Red, Bomb, Matilda, the Blues, the Pigs and the game itself.
- Guided tour (spotlight glides across the poster), photo button, play-again button, music that the glows pulse to.

## Publish on GitHub Pages
1. Upload ALL files and folders in this directory (index.html, assets/, vendor/) to the repo root. Files with the same names replace the old ones.
2. Repo > Settings > Pages > Source: Deploy from a branch, main, / (root) > Save.
3. Open https://<your-username>.github.io/<repo-name>/ on your phone (HTTPS), tap Start, allow the camera, aim at the poster.

## Customising
- Text and hotspot positions: the HOTSPOTS array in index.html (px/py are pixel positions on the 500x300 poster image).
- Tower layout / difficulty: COL_X, ROWS, HIT_R, PERFECT_SHOTS near the top of the script.
- Tracking image: assets/poster.mind was compiled from assets/poster.jpg. To change the poster, recompile at https://hiukim.github.io/mind-ar-js-doc/tools/compile and replace poster.mind.

## Tips
- Flat, cartoon art tracks less strongly than a photo: use a large, bright, glare-free print (or a full-screen image on another device), fill most of the camera view, hold steady.
