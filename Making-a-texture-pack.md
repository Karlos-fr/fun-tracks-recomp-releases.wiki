> **DRAFT** — this page is a work in progress. The pack format is used by the recomp since 0.9.0-alpha
> and may still change before it is final; the tools to extract the original images are not published
> yet.

# Making a texture pack

A texture pack replaces images of the game with new ones, at any resolution, in the **3D renderer**.
The recomp ships one: the [Fun Tracks HD pack](https://github.com/Karlos-fr/fun-tracks-recomp-releases/releases) (`FunTracks-hd-pack-….zip`). This page
explains how a pack is laid out, so you can make your own or improve that one.

## Where a pack goes

A pack is a folder in `packs/`, in the folder of the game files:

```
<game folder>/
  packs/
    my-pack/
      README.md
      CARS/Cars.tex/00.png
      ...
```

In the game: GRAPHICS OPTIONS → TEXTURES, then the name of the folder (in capitals). ORIGINAL turns the
pack off. The game keeps the pages it builds from a pack in `packs/my-pack/.cache`: delete this folder
after changing images, it is rebuilt at the next launch.

## The main rule: same path, same proportions

A pack follows the **paths of the game files**: an image replaces the image it is named after. Names
are not case sensitive. Whatever the pack does not provide stays original.

- An image can have **any size**, as long as it keeps the **proportions** of the original (a 64 × 64
  texture can become 1024 × 1024; a 161 × 24 HUD label can become 2576 × 384). An image with other
  proportions is ignored.
- PNG with transparency is recommended. Where the original has see-through parts (colour 0), the
  shape of the original is kept; in the HUD, the transparency of your image is used (glass can be
  see-through).
- Keep the drawing at the **same place** as in the original: the game cuts and positions images by
  their original rectangle.

## Kinds of images

### Textures of tracks, cars and effects (`.TEX` files)

A `.TEX` file is a list of pages of 256 × 256 pixels. You can replace:

- a whole page: `<file>/<page>.png`, the page number on two digits —
  `CARS/Cars.tex/00.png` is the first page of the car textures;
- or one 64 × 64 cell of a page: `<file>/<page>/<x>_<y>_64_64.png` —
  `LEVELS/Canada/CANADA.TEX/05/0_128_64_64.png` is the cell at x = 0, y = 128 of page 5 of Moosejaw
  Falls. Cells are the easiest way to make track textures: one image per texture.

A texture the game rewrites while running (animated water) stays original.

### 3dfx scenery (`.TFX` files)

With the 3DFX SCENERY option, some cells of a track are copied from its `.TFX` file. Name them after
the place they come from in that file: `LEVELS/Canada/CANADA.TFX/00/0_0_64_64.png`.

### Interface sheets (`.pic` files)

HUD, menus and loading screens come from `.pic` sheets. Replace a block of a sheet with
`<sheet>/<x>_<y>_<width>_<height>.png`, the rectangle the game cuts from the sheet:

- `H_pan1.pic/0_72_157_130.png`: the rev counter;
- `H_pan1.pic/0_0_161_24.png`: the TOTAL TIME label;
- `LEVELS/Canada/CANADA.PIC/0_0_320_200.png`: the loading screen of Moosejaw Falls.

A whole sheet can also be given as `<sheet>.png` (for example `Baltazar/data/Car_sel.pic.png`).

### Fonts (`.LFT` files)

One image per letter: `<font>/<code>.png`, the character code on four hexadecimal digits —
`fonts/POS_H.LFT/0036.png` is the digit 6 of the race position font, `Baltazar/data/red_lite.lft/0041.png`
the letter A of the bright red menu font. Keep the proportions of the original letter cell and put the
letter on the same baseline.

### Menu capsules

The red and blue capsules of the menus are whole images, stretched by the game:
`MenuBkg.dat/capsule.png` and `MenuBkg.dat/capsule_bleu.png` (proportions of 160 × 38).

## Main files and rectangles

| What | Pack path |
|---|---|
| Rev counter, TOTAL TIME, LAP TIME, POS, turbo tube and balls | `H_pan1.pic/<rect>.png` |
| Gear lever, pursuit gauge | `H_pan2.pic/<rect>.png` |
| Race signs (4 × 4 grid of 56 × 56) | `H_signs.pic/<rect>.png` |
| Start lights, participant markers, driver faces | `N_pangfx.pic/<rect>.png` |
| FUN TRACKS logo, GAME OVER, screen corners | `N_sysgfx.pic/<rect>.png` |
| Finish places | `N_sysg_2.pic/<rect>.png` |
| Car cards (186 × 61, one under the other) | `Baltazar/data/bilar.pic/0_<y>_186_61.png` |
| Loading screens | `LEVELS/<Track>/<TRACK>.PIC/0_0_320_200.png` |
| Car textures (race and menus) | `CARS/Cars.tex/<page>.png`, `Baltazar/data/Menucar.tex/<page>.png` |
| Track textures | `LEVELS/<Track>/<TRACK>.TEX/<page>/<x>_<y>_64_64.png` |

The easiest start is the HD pack itself: every image in it shows a valid name, size and placement.

## Tips

- Start from the original image enlarged by a whole factor (× 8 or × 16) and paint over it: the
  proportions and the placement stay right.
- Test in the game with the 3D renderer, by day and at night: night and weather change the colours.
- Write a `README.md` in your pack: its version, what it covers, and the fonts you used.

## To come

- The tools that extract the original images under their pack names (textures, sheets, letters).
- The full list of the rectangles the game cuts from each file.
