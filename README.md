# Love For Friend ❤️

A small, scroll-driven "surprise" website — the same design as the original
[`ThePrabhanshu-dev/Love`](https://github.com/ThePrabhanshu-dev/Love) project,
but rewritten for a friend. The original repository is **not** modified by this
one; this is a completely separate copy.

Seven screens, all in one page:

1. **Landing** — greeting and the "open" button that starts the music
2. **Message** — a personal note
3. **Gallery** — six photo cards with captions
4. **Timeline** — chapters of your shared story
5. **Reasons** — cards explaining why they matter to you
6. **Question** — a yes/no question with a response
7. **Final** — the big reveal, with confetti hearts

## Quick start

Everything is static — no build step, no dependencies.

```bash
# just open it
open index.html      # macOS
start index.html     # Windows
```

To publish it:

```bash
git init
git add .
git commit -m "Initial commit"
gh repo create Love-For-Friend --public --source . --push
gh api --method POST repos/<owner>/<repo>/pages \
  -f source[branch]=main -f source[path]=/     # enable GitHub Pages
```

Then share `https://<owner>.github.io/<repo>/`.

## Customising it

You never need to touch `index.html` or `style.css` for text or images.

| What | Where |
| --- | --- |
| All wording (both variants) | `script.js` → `WORDS` |
| Which wording is used | `script.js` → `CONFIG.variant` |
| Music file and volume | `script.js` → `CONFIG.music` |
| Default colour theme | `script.js` → `CONFIG.theme` |
| Colours, fonts, spacing | `style.css` → `:root` variables |
| Photos | `images/image1.jpg` … `image6.jpg` |

### Switching between friendship and romance

`script.js` has two complete word sets. Change one line:

```js
const CONFIG = {
  variant: "friend",   // "friend" or "love"
  ...
};
```

- `"friend"` → warm, platonic wording ("Hey My Best Friend", "Reasons I'm Grateful For You")
- `"love"` → romantic wording ("Hey My Love", "Reasons I Love You")

### Colour themes 🎨

The page ships with **8 colour themes**. The recipient picks one with the
palette button (🎨) in the top-left corner, and the choice is remembered on
their device.

| Theme | ID | Look |
| --- | --- | --- |
| Rose | `rose` | warm wine + blush (default) |
| Crimson | `crimson` | deep red |
| Green | `emerald` | forest green |
| Blue | `ocean` | ocean blue |
| Yellow | `amber` | golden amber |
| Violet | `violet` | purple |
| Coral | `coral` | sunset orange |
| Teal | `teal` | teal green |

To change the **default** theme, edit one line in `script.js`:

```js
const CONFIG = {
  variant: "friend",
  theme: "rose",   // rose | crimson | emerald | ocean | amber | violet | coral | teal
  ...
};
```

The selected theme is saved in `localStorage` under the key `lovefriend-theme`
and restored before the page paints, so there is no colour flash on reload.

Each theme is a block of CSS variables in `style.css`:

```css
html[data-theme="ocean"]{
  --wine:#1b4f8a;
  --rose:#8fc0e8;
  ...
}
```

So adding a brand-new theme is just: add the block to `style.css`, add an entry
to the `THEMES` array in `script.js`, and it shows up in the switcher
automatically.

### Swapping the photos

Drop your own images into `images/` and either name them `image1.jpg` …
`image6.jpg`, or point the `src` in `WORDS.<variant>.gallery.photos` at your
filenames. If an image is missing or fails to load, the built-in heart
placeholder is shown instead — the layout never breaks.

### Swapping the music

Put your audio file in `music/` and update `CONFIG.music.src`:

```js
music: {
  src: "music/romanticMusic.wav",
  volume: 0.5
}
```

MP3, M4A and WAV all work in modern browsers. If the file cannot be loaded the
page shows a small message instead of failing silently.

## Notes

- Music starts only after a user gesture (browser autoplay rules) and can be
  paused/muted with the two buttons in the corner.
- `prefers-reduced-motion` is respected, and interactive elements have visible
  focus rings.
- All text is inserted with `textContent` (no `innerHTML`), so quotes in your
  copy can never break the page.

## Licence

MIT — see [LICENSE](./LICENSE). Original design concept by
[ThePrabhanshu-dev](https://github.com/ThePrabhanshu-dev).
