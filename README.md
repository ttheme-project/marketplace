# ttheme marketplace

The palettes that come with [ttheme](https://github.com/ttheme-project/ttheme): the
marketplace `ttheme-project@ttheme`, which every install adds from its first
`init` and updates on its own once a day. A palette merged here reaches people
with that update, without a ttheme release.

Each file in `sets/` is one work's set, a `[[palette]]` table per character. The
format, and how a palette is made from a character's official art, are in
[Make a Palette](https://ttheme.dev/docs/guide/make).

## Adding or changing a palette

One palette per pull request, with color values and post numbers only: no
images, links or any other asset. The `ttheme-palette` skill in the ttheme
repository makes one against a checkout of this repository
(`bun src/bin.ts palette make --in ../marketplace`). The contrast checks are
advice here as for any marketplace: `ttheme check` shows a palette's numbers.

## License

MIT, see [LICENSE](LICENSE). A palette's ANSI ramp starts from a base scheme of
[mbadolato/iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes)
(MIT), and `hatsune-miku` from
[vauxe/hatsune-miku-theme](https://github.com/vauxe/hatsune-miku-theme) (MIT);
only a base scheme's hues survive, turned toward the palette's own.
