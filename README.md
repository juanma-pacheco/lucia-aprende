# Lucía aprende

**English** · [Español](README.es.md)

*Lucía aprende* ("Lucía learns") is a free web app that helps children of around 3 learn to read in Spanish. Everything is spoken aloud, so they don't need to be able to read to play. The app itself is entirely in Spanish.

When it opens, you choose who is playing: **Lucía** or **Lucas**. Each has their own drawing, name and progress (stars, gifts and coloured pictures). To switch player, tap their drawing on the home screen.

It is a single `index.html` file written in plain HTML, CSS and JavaScript: no frameworks, no dependencies and no build step.

## Games

| Game | What it practises |
|---|---|
| **Las letras** (Letters) | All 27 letters of the Spanish alphabet, including ñ, each with a picture and an example word (D for *dinosaurio*) |
| **¿Dónde está?** (Where is it?) | Recognising a letter from its spoken name |
| **¿Por qué letra empieza?** (What letter does it start with?) | Matching a letter to words that begin with it |
| **Escribir** (Writing) | Tracing the whole alphabet and the numbers 0 to 20 with a finger; the app checks that the whole shape has been traced |
| **Sílabas** (Syllables) | Simple syllables (ma, me, mi, mo, mu…) with ten consonants, in learn or play mode |
| **Palabras** (Words) | Building words of 2 and 3 syllables (GA-TO, PE-LO-TA…) |
| **Números** (Numbers) | 0 to 20, with dots to count, in learn or play mode |
| **Contar** (Counting) | Tapping up to 20 objects, dinosaurs included, and choosing how many there are |
| **Colores y formas** (Colours and shapes) | Ten colours and five shapes |
| **Memoria** (Memory) | Matching pairs of letters, numbers or 8 kinds of dinosaur, at three levels |
| **Dibujar** (Drawing) | *Magic drawing*: pick one of 14 pictures (cat, dog, rabbit, unicorn, two dinosaurs, turtle, owl, butterfly, fish, octopus, car, rocket and helicopter) and trace it part by part. Your own drawing then comes to life on a play screen, where it follows your finger and has three action buttons of its own (jump, dance, roar, take off…). *Join the dots*: 13 figures with up to 20 dots, including a dinosaur. *Colouring*: 10 pictures (the child, dinosaurs, mandalas…) with a brush or paint bucket |
| **Nube** | A kitten who receives the gifts earned by playing. There are 47, and dragging one to her sets off a reaction: she eats, dances, rides a train, blasts off in a rocket, changes colour, turns into a frog… |

Each correct answer earns a star, and every 5 stars unlock a gift for Nube. Finishing a drawing earns one too. Mistakes never take stars away; they only give a hint.

## Parents' area

Press and hold the gear on the home screen for 2 seconds to open it. There you can:

- Change the name the app uses to greet the child (each profile has its own settings).
- Show letters in upper case, lower case or both.
- Choose which letters to practise: vowels only, vowels + M P L S T N, or the whole alphabet. This affects *¿Por qué letra empieza?*, *Palabras* and *Memoria*; the other games always use their full set of letters.
- Choose the highest number to practise: 5, 10 or 20.
- Choose the voice and its speed, and turn sound effects on or off.
- Set a time limit for playing (10, 15 or 20 minutes).
- Reset progress.

## Getting started

Open `index.html` in a modern browser (Chrome, Safari, Edge or Firefox) on a phone, tablet or computer.

### Publishing with GitHub Pages

1. Put `index.html`, `favicon.ico` and `apple-touch-icon.png` in the root of the repository.
2. Go to **Settings → Pages** and, under *Branch*, choose `main` and the `/ (root)` folder.
3. After a couple of minutes it will be available at `https://<your-username>.github.io/<repository-name>/`.
4. On a phone, open that address and use **Add to Home Screen** to launch it like an app.

## Technology

- **Voice:** the browser's speech synthesis (Web Speech API). It prefers an `es-ES` voice, which can be changed in the parents' area.
- **Sound effects and music:** generated with the Web Audio API (meows, roars, a song…); there are no audio files.
- **Graphics:** the characters, dinosaurs, colouring pictures and join-the-dots figures are SVG and Canvas written in the code itself; there are no external images.
- **Magic drawing animation:** a small puppet engine written from scratch bends the child's own strokes over a skeleton in real time, with springs, inertia, gravity and legs that step. No physics library.
- **Tracing and colouring:** Canvas 2D, with flood fill for the paint bucket and control points to check the tracing.
- **Fonts:** [Fredoka](https://fonts.google.com/specimen/Fredoka) and [Andika](https://fonts.google.com/specimen/Andika), loaded from Google Fonts. Andika is designed for people learning to read: its "a" and "g" have the shapes taught at school.
- **Progress:** stars, gifts, settings and coloured pictures are saved separately for each player in the browser's `localStorage`. They stay on that device and in that browser, and nothing is sent to a server.

## Requirements and troubleshooting

- **No voice:** turn up the volume and switch off silent mode. If the device has no Spanish voice, install one from its speech or accessibility settings.
- **Offline:** if you download `index.html` and open it on the device, it works without an internet connection, using fallback fonts.

## Privacy

The app collects no data and uses no cookies or analytics. The only thing it saves is progress, and only in the browser itself. The only external connection in the code is loading the fonts from Google Fonts.

## Licence

[Apache 2.0](LICENSE)
