media
=====

Media assets used in ActivityWatch.

These assets are included as a git submodule in repos like aw-qt and aw-webui.

## macOS menu bar

`aw-qt` uses `logo/black-monochrome-logo.png` as a template image. The
letters and hands are transparent, not painted white. Regenerate the
512 × 512 PNG from the small-size artwork with librsvg:

```sh
rsvg-convert logo/black-monochrome-logo.svg -o logo/black-monochrome-logo.png
```
