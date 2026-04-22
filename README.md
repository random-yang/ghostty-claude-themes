# Ghostty Claude Themes

Two [Ghostty](https://ghostty.org) color themes inspired by Claude's warm, paper-and-ink palette.

- **claude** — dark, warm charcoal background with muted earth tones
- **claude-light** — light, cream paper background with the same accent family

## Preview

### claude (dark)

```
background   #262322
foreground   #e8dcc7
accent       #d97757
```

### claude-light

```
background   #f5efe6
foreground   #3d2e1f
accent       #d97757
```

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

### Option 2 — git clone + symlink (both themes, stay in sync)

```sh
git clone https://github.com/random-yang/ghostty-claude-themes.git ~/src/ghostty-claude-themes
mkdir -p ~/.config/ghostty/themes
ln -sf ~/src/ghostty-claude-themes/themes/claude       ~/.config/ghostty/themes/claude
ln -sf ~/src/ghostty-claude-themes/themes/claude-light ~/.config/ghostty/themes/claude-light
```

Then in `~/.config/ghostty/config`:

```
theme = claude        # or claude-light
```

### Option 3 — light/dark auto-switch

```
theme = dark:claude,light:claude-light
```

## License

MIT — see [LICENSE](./LICENSE).
