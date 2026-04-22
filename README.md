# Ghostty Claude Themes

Two [Ghostty](https://ghostty.org) color themes inspired by Claude's warm, paper-and-ink palette.

- **claude** — dark, warm charcoal background with muted earth tones
- **claude-light** — light, cream paper background with the same accent family

## Install

### Option 1 — curl (one theme)

```sh
mkdir -p ~/.config/ghostty/themes
curl -fsSL https://raw.githubusercontent.com/random-yang/ghostty-claude-themes/main/themes/claude \
  -o ~/.config/ghostty/themes/claude
```

Then set it in `~/.config/ghostty/config`:

```
theme = claude
```

Swap `claude` for `claude-light` for the light variant.

### Option 2 — light/dark auto-switch

```
theme = dark:claude,light:claude-light
```

## License

MIT — see [LICENSE](./LICENSE).
