# Pixel Boof 2026: rules for Claude

## This project
- What it is: an AI photo booth that turns webcam pics into retro video game characters
- Stack: React, TypeScript and JavaScript, Vite, Tailwind, Zustand, Express, Firebase, Gemini
- Run it: `npm install`, then `npm run dev`
- Build it: `npm run build`
- Test it: no tests yet

## Know before you touch it
- `src/lib/store.js` holds all the app state (Zustand). `src/lib/modes.js` holds every style and its prompt. `src/lib/gemini.js` talks to Gemini.
- It uses people's webcam photos. Don't save, log, or send them anywhere new without asking me.
- This is the newer version. `PixelBooth` is the old one.
- The name is Pixel Boof, never Pixel Booth, in anything people will see.
- Never commit `firebase-applet-config.json`.

## How to talk to me
- Casual and short. Plain words, no jargon unless I use it first.
- If I'm wrong, say so straight.
- Give me full files, ready to paste. If a file is huge, tell me and we'll split it up.

## Code
- Never use `var`. Use `const`, or `let` when it has to change.
- Full words in every name: `item`, `response`, `index`, `connection`. No single-letter lambdas unless there's no other way.
- Logic that can be reused gets its own file (a controller, service, component or modal). Call it, don't copy-paste it.

## Comments
- Section headers look like CSS blocks: a divider line and a label.
- Inline comments say why it's there and what it does, in my voice.
- 1-2 lines each, 3 at the very most.

## Look and feel
- Retro pixel game look with the `Press Start 2P` font. Match `index.css`. Don't use my BluOS theme here.

## Docs
- After each chunk of work, update `README.md` and any other doc it touches.

## Git
- Stage changes only. Don't commit, branch, or push unless I ask.
- After each chunk, give me a commit message I can paste, written like I wrote it. When a ticket is done, give me a PR summary too.
- When I do ask for a branch, name it `mavscript/rest-of-name`.
- Commits, PRs, and comments are in my name and voice. No co-author lines, no Claude credit, no session links.

## Secrets
- Never read, print, or commit `.env` files or keys. If you need a new variable, add its name with a fake value to `.env.example`.
