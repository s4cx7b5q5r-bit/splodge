# Splodge

A silly drawing game for a pre-schooler. Play it at https://s4cx7b5q5r-bit.github.io/splodge/

The whole game is in `index.html`. There is no build step.

## Version number

The version lives in one place: `const VERSION` near the top of the script in `index.html`. It shows on the home screen, under the moon button. Change it every time the game changes:

- Small fix: last number up, such as 1.0.0 to 1.0.1
- New feature: middle number up, such as 1.0.1 to 1.1.0
- Big change to how the game works: first number up, such as 1.1.0 to 2.0.0

Tapping the version number five times quickly fetches the newest version from GitHub. Keep the text `const VERSION='x.y.z'` in exactly that form, because the refresh looks for it.

## Saved pictures

Pictures, hats and progress are saved on each device under the localStorage key `splodge1`. Don't rename the key, and keep old saves loading.
