# Dino Run

An offline endless runner for Firefox, inspired by Chrome's dinosaur game. It is a single HTML file with no installs, no libraries and no internet needed.

It was made to run smoothly on a low-power laptop, without the stutter Chrome's version can show when day changes to night.

![Dino Run start screen](screenshot.png)

## Play

1. Download `dino.html`.
2. Open it in Firefox.
3. Press **Space**.

## Controls

| Key | Action |
|---|---|
| Space, ↑ or W | Jump (hold to jump higher) |
| ↓ or S | Duck, or drop faster in mid-air |
| P | Pause |
| O | Settings |
| M | Sound on/off |
| F | Fullscreen |
| T | Show/hide FPS |

You can also click or tap the game to jump. The game pauses by itself when you switch windows.

## Features

- Speed that builds up, groups of cacti, and birds at three heights
- A day/night change every 700 points
- A saved high score
- Settings for resolution, custom width and height, character size, starting speed, day/night, surround colour, sound, volume and FPS

The high score and settings are stored in your own browser.

## Why it runs smoothly

- **Day/night costs almost nothing.** Every sprite is drawn in 8 colour steps when the game loads. The change to night switches between those ready-made images instead of filtering the whole picture.
- **Movement follows real time.** Speed stays the same if a frame is late, and small timing jitter is evened out.
- **Little work per frame.** Obstacles are reused rather than recreated, and the game loop stops completely while paused.

### Measured result

| | |
|---|---|
| Laptop | Lenovo, AMD A6-7310 with Radeon R4 graphics |
| Browser and screen | Firefox 162, 1366×768 at 60 Hz |
| Game size | 1366×504 |
| Frame rate | 60 FPS |
| Late frames (over 25 ms) | 1 of 990, including day/night changes |

This is one run of about 18 seconds, measured after Firefox had finished starting up. The first few seconds after opening Firefox can be less smooth. Other browsers have not been tested.

## Built with AI

This game was built with [Claude Code](https://claude.com/claude-code), using the Claude Opus 5.6 model. The idea, requirements, layout and feedback came from a human; the code, pixel art and this README were written by the AI.

## Credits

Inspired by the offline dinosaur game in Google Chrome. This is an independent project, not affiliated with Google or Mozilla. The code and pixel art were made for this project and do not use Chrome's files.
