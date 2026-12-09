# Pro Typewriter Text

A free, open-source typewriter text component for Framer, with a gradient trail, smart punctuation pauses and a fully customizable caret.

By Mehul Chauhan. Free and open source (MIT).

## Use it in Framer

1. In Framer, open **Assets > Code** and create a new code file named `TypewriterText`.
2. Paste the contents of [`TypewriterText.tsx`](./TypewriterText.tsx) into it.
3. Drag the component onto your canvas and tweak it in the properties panel.

Dependencies: `react`, `framer` and `framer-motion` (all available in Framer by default).

## Features

- Types by characters or words, in paragraph or line-by-line mode
- Loop with delete (chars, words, line, instant) or fade
- Smart pauses after commas, periods, ellipses and new lines
- Caret styles: bar, block, underscore or custom text, with blink, glow, offset and colors
- Gradient trail on the newest characters, with solid, full, keep-trail or fade-trail completion
- Optional highlight flash and scramble effects
- Stable height (no layout jump), max-lines clamp, line gap and optional background pill
- Respects reduced motion and pauses when offscreen

## Property controls

| Group | What it controls |
| --- | --- |
| Text / Content / Font / Color | Copy, paragraph or lines mode, font and color |
| Typing | Enabled, type by chars or words, loop, loop style, delete mode |
| Timing | Start delay, type and delete speed, pauses, fade duration |
| Smart Pause | Extra delay for commas, periods, ellipses, new lines |
| Cursor | Caret style, size, offset, blink, glow, colors |
| Effects | Highlight and scramble |
| Layout | Stable height, max lines, blank lines, line gap |
| Gradient | Colors, angle, trail length, completion mode |
| Background | Optional pill behind the text |
| Performance | Reduced motion and pause offscreen |

## Follow / Connect

- X (Twitter): [@just_minal](https://x.com/just_minal) and [@justmehul](https://x.com/justmehul)
- Store: [justminal.getly.page](https://justminal.getly.page)

## License

MIT © 2026 Mehul Chauhan. See [LICENSE](./LICENSE).
