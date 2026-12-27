# Top_Notch_2027

A browser game about leaving 2026 behind and entering 2027, built for the Festival-Based Game Development Challenge by Unstop Igniters Club, SRM University-AP.

**Play:** https://BushraKashish.github.io/top-notch-2027/

## Overview and objectives
Fly past everyday engineering-college struggles, collect better habits and reach midnight. The goal is a quick, funny game that students recognise themselves in.

## Festival theme and concept
**New Year's Eve.** The Rewind (2026) looks back at what held us back. The Reboot (2027) is about what we want to change.

## Features and mechanics
- Tap, click, Space or Up arrow to flap. You have three hearts per world.
- Seven obstacles per world, taken from college life.
- **Screen time** fogs your view, the **commute** is twice as long, and the **cancelled class** vanishes as you reach it.
- Gold habit orbs in 2027, XP, a midnight countdown and fireworks.
- Animated intro with 6-7 hands and scuba-dancing cats.

## Technology
HTML5 Canvas, CSS animations, inline SVG, vanilla JavaScript, Web Audio API and Google Fonts. No build step.

## Architecture and structure
`game.js` runs one animation loop: update the state, then render it.

```
index.html       intro screen and page layout
assets/intro.mp3 intro music
css/style.css    styling and intro animations
js/config.js     text and tuning values
js/effects.js    sound and fireworks
js/draw.js       canvas drawing
js/game.js       rules, screens and game loop
screenshots/     images used below
```

## Run locally
Download the repository and open `index.html` in a modern browser.



## Credits and references
- Fonts: Bungee and Outfit (Google Fonts, SIL Open Font License).
- The one-button flying mechanic is inspired by Flappy Bird.
- The 6-7 and scuba cat dance memes inspired the intro. The graphics are drawn in code.
- Intro audio: taken from a social media reel. Original creator: ADD NAME AND LINK.
- AI tools: ChatGPT for brainstorming, Claude for code and documentation.

## License
MIT for the code. The intro audio belongs to its owner and is not covered.
 See [LICENSE](LICENSE).
