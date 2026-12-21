# Contributing to the ttheme marketplace

Thank you for helping make ttheme's palettes better!

## Before you start

- **One palette per pull request, and at most three open at a time.**
- **Ask for a work or a character the lists lack.** The list of works and
  characters palettes are of is
  [aninames' authority](https://github.com/ttheme-project/aninames/blob/main/authority/README.md),
  `authority/works/<work>.toml`, one file per work. A palette whose work or
  character it lacks is not refused: its shelf is named by the work's id until
  aninames holds it. Ask for the record with
  [an issue](https://github.com/ttheme-project/aninames/issues/new/choose); it is
  added once it has been talked over.
- **Write a pull request for the person who reads it.** They come to it without
  your context: say plainly which palette it adds or changes and why, keep it
  short, and be kind.
- **You do not need this repository to share a palette.** Every palette you make
  lives in a marketplace of your own, which anyone can add once you publish it:
  [Make a Palette](https://ttheme.dev/docs/guide/make) covers it. Open a pull
  request here when a palette belongs in the built-in marketplace.

All activity in ttheme-project is subject to our
[Code of Conduct](https://github.com/ttheme-project/.github/blob/main/CODE_OF_CONDUCT.md).

### Things we will not merge

- **Character art, or any other asset made of a character.** This repository
  does not accept, host or redistribute character art, wallpapers, vector traces
  or any other asset made of a character, transparent PNGs least of all. Color
  values carry no copyright, so a palette named after a character is safe to
  share; a character image is a different thing entirely, and this project stays
  out of distributing it.
- **Links, or anything but color values, names and post numbers.** A palette is
  twenty hex colors in each mode, the work or character it is of and, optionally,
  the numbers of booru posts that suit it as a background. That is the whole
  contribution, released under the repository's MIT license.

## Sending changes

A palette is a `[[palette]]` table in its subject's work's set,
`sets/<work>.toml`: copy any of them. The tables after a `[[palette]]` that start
with `palette.` belong to it, up to the next one.

```toml
"$schema" = "https://www.schemastore.org/ttheme-set.json"

[[palette]]
slug = "kaname-madoka"                     # its name: ttheme-project@ttheme/madoka-magica/kaname-madoka
subject = "madoka-magica/kaname-madoka"    # the work and character in aninames

[palette.colors]
background = "#201516"
foreground = "#fbdbdd"
cursor = "#ffc1c6"
selection_background = "#553444"
ansi = [ ... 16 colors ... ]

[palette.colors.light]                     # the same palette in its other mode
background = "#fff8f7"
...

[[palette.picture]]
site = "yande"          # danbooru, konachan or yande
id = 825034             # the post's number on that site, never a URL
size = 60               # optional: "fill" (the default) or a percentage, 20-999
position = "center"     # optional: top-left … bottom-right, top-right by default
strength = 1.5          # optional: how strongly it shows, as a multiple of the opacity ttheme picks for each user's colors and mode (1); 0 to 100
```

When preparing your pull request:

- **Name it well.** Its `slug` is lowercase letters, digits and single hyphens,
  at most 40 characters, and no other palette of its work has it. A palette of a
  character aninames holds takes the character's `id` for its `slug`. `subject`
  names a work or a character, as `<work>/<character>`, and the set's file is
  named by its work.
- **Put the character's colors in `cursor`, `selection` and `foreground`**, which
  every screen and card draws a palette by; an ANSI color holds one only where
  its hue fits that color's role.
- **Say where the ANSI ramp's base scheme came from**:
  [mbadolato/iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes),
  or a source whose license permits it.
- **Write the other mode.** `[palette.colors]` is the palette in the mode it was
  made in, and `[palette.colors.light]` (`[palette.colors.dark]` for a light
  palette) the same palette in the other one. From a ttheme checkout,
  `bun tools/palette/light.ts --write <set>` writes it; the build that ships
  ttheme refuses a built-in palette without it.

The [contrast checks](https://ttheme.dev/docs/guide/make#contrast-checks) are
advice here as everywhere: `ttheme check` and Browse show a palette's numbers,
and nothing refuses one that misses a check.

`ttheme add` fetches each post from its site on the user's machine, checks it
against their own rating and block settings, and draws it there. `ttheme new`,
`ttheme edit` and `ttheme share` fill `[[palette.picture]]` in from the pictures
you have up.

## Resources

- **How the built-in palettes were made:** the
  [`ttheme-palette` skill](https://github.com/ttheme-project/ttheme/blob/main/skills/ttheme-palette/SKILL.md),
  with what
  [`builtin-palettes`](https://github.com/ttheme-project/ttheme/blob/main/.agents/skills/builtin-palettes/SKILL.md)
  changes in it for this marketplace, measures and harmonizes a palette the same
  way.
- **The set format:** [Make a Palette](https://ttheme.dev/docs/guide/make).
