# Mookart

A lightweight painting app for Windows, written in Rust.

Mookart is made to be quick to open and pleasant to paint in. It reads
Photoshop, Clip Studio and Procreate brushes, opens and saves Photoshop
files, records a timelapse while you paint, and every panel can be docked
wherever you like.

- [Getting Mookart](#getting-mookart)
- [Everything Mookart can do](#everything-mookart-can-do)
- [Drawing together](#drawing-together)
- [Shortcuts](#shortcuts)
- [Where things are kept](#where-things-are-kept)
- [What isn't there yet](#what-isnt-there-yet)
- [For developers](#for-developers)

## Getting Mookart

Download `Mookart.exe` from the latest release on
[mookart-releases](https://github.com/mooriemoorie/mookart-releases/releases/latest).
It's the whole app in one file: put it anywhere and run it. Nothing else
needs installing.

Mookart checks for updates when it starts, and on **Help > Check for
updates**. When there's a new version, an **Update to x.y.z** button appears
at the right of the menu bar. It shows what's new, downloads the new version,
checks it hasn't been damaged (SHA-256), and restarts into it, asking you to
save first. Untick **Help > Check for updates at startup** to turn the
automatic check off.

## Everything Mookart can do

### Canvas and navigation

- **New canvas** (Ctrl+N) with presets: screen (1920×1080), 4K, square,
  A4, A5 and US Letter at 300 dpi, portrait post (1080×1350), emote
  (1000×1000), and any size up to what your
  graphics card can show. White, transparent or coloured background.
- **Pan:** Space + drag, middle mouse drag, or one finger on a touch screen.
- **Zoom:** mouse wheel (at the cursor), Ctrl+Space + drag, Ctrl+= and Ctrl+-,
  pinch on a touch screen. Ctrl+0 fits the picture on screen, Ctrl+1 shows it
  at 100%.
- **Rotate the view:** R + drag (Shift snaps to 15°), Shift+Space + drag,
  Alt + wheel, 4 and 6 to turn 15°, 5 to reset. Two-finger rotate on touch
  screens.
- **Flip the view** (H) to check proportions. Only the view flips, not the
  picture.
- Smooth display at every zoom level, with a checkerboard behind transparent
  areas.
- **Navigator panel:** a thumbnail of the whole picture with a box showing
  what's on screen.

### Tools

The tool strip on the left, with each tool's settings in the bar above the
canvas.

| Tool | Key | What it does |
|---|---|---|
| Brush | B | Paints with the chosen brush |
| Eraser | E | Erases with any brush shape. The pen's eraser end always erases |
| Smudge | S | Pushes paint around. Strength and drag settings, and it can use the current brush's tip |
| Fill | G | Fills an area with colour. Tolerance; "sample all layers" for colouring under line art on another layer; grow 0–6 px to tuck the fill under soft lines; **close gaps** up to 24 px so fills don't leak through small breaks in the line art (and still reach right up to the lines) |
| Gradient | Shift+G | Drag to paint a linear or radial gradient from the current colour to the previous colour or to transparent, with opacity. Shift snaps to 45°. Live preview while dragging; respects the selection and lock alpha |
| Eyedropper | I | Picks a colour (Alt + click picks with any tool) |
| Select | M | Rectangle, ellipse, lasso and **magic wand** selections. The wand selects an area of similar colour: tolerance, contiguous or not, this layer or all layers, and gap closing like the fill |
| Move | V | Moves the layer, or just the selected pixels. Live preview; Esc cancels |

### Brush engine

- Round or picture tips; size, spacing, roundness, angle, hardness, and
  "follow the stroke direction".
- **Pen pressure curves** for size, opacity and flow, each with its own curve
  editor.
- **Pen tilt** (size, opacity, flatten the tip, point the tip the way the pen
  leans) and **barrel rotation** for pens that report it.
- **Jitter:** size, angle and opacity, scatter, and several dabs at once.
- **Colour jitter** (hue, saturation, brightness), per dab or per stroke.
- **Paper textures:** 5 built in (canvas, paper, rough paper and more) or
  any picture. Multiply, Subtract or Hard. The texture can stay fixed to the
  paper or move with the brush.
- **Dual tips**, like Photoshop's Dual Brush.
- **Wet paint:** paint load, pick-up and dry-out, so colours mix on the
  canvas like real paint.
- **Start and end taper** for size and opacity. The end of a stroke is drawn
  when you lift the pen.
- **Anti-aliasing:** Off, Weak, Normal or Strong. Edges are true
  pixel-coverage edges, and thin tapers fade out smoothly instead of
  breaking up. Off paints whole pixels, centred on the pixel grid, for pixel
  art.
- **Smoothing** (stabiliser) for steadier lines.
- Photoshop-style **opacity and flow:** opacity caps how dark one stroke can
  get, flow builds up inside it.
- **Lock alpha** to paint only where the layer already has paint.

### Brushes

- **10 built-in brushes:** Pencil, Ink pen, Marker, Airbrush, Charcoal, Dry
  brush, Oil paint, Watercolour, Blender and Splatter.
- **Brushes panel** with a live preview stroke for every brush, grouped in
  sets.
- **Brush editor panel:** every setting above, with a live preview. Saves to
  **My brushes**, one small `.mookbrush` file per brush, which you can also
  share.
- **Import brushes** (File > Import brushes…, the Brushes panel, or drop the
  files on the window):
  - **Photoshop `.abr`**, all versions: tips, textures and texture modes,
    size, spacing, angle, roundness, hardness, jitter, scatter and count,
    dual brush, colour dynamics, tilt and rotation, pen pressure. Hover over
    an imported brush to see what didn't come across.
  - **Clip Studio `.sut`**: settings, pressure and random effects. The tip
    comes from the preview picture stored with each brush (Clip Studio keeps
    the real tip in a protected format).
  - **Procreate `.brushset` and `.brush`**: tips, grain, spacing, jitter,
    taper, pressure, and dual tips.

### Colour

- **Colour panel:** hue ring with a saturation/value square, hex code, and
  the 16 most recent colours.
- X swaps with the previous colour. Alt + click picks from the canvas.

### Layers

- New, duplicate, delete, merge down, clear, rename (double-click), reorder,
  show and hide, opacity (a whole slider drag is one undo step), lock alpha.
- Thumbnails for every layer.
- **Right-click a layer** for everything: rename, duplicate, merge, group,
  ungroup, move into or out of a group, clipping mask, delete.
- **Groups** (Ctrl+G to group, Ctrl+Shift+G to ungroup): fold and unfold
  them, nest groups inside groups, and give them their own opacity, blend
  mode and visibility. Deleting a group deletes what's inside, as one undo
  step.
- **Clipping masks** (Ctrl+Alt+G, or the arrow button in the Layers panel): a
  clipped layer only shows where the layer below has paint. Several clipped
  layers can share one base.
- **All of Photoshop's blend modes**, matching Photoshop's results:

  | | |
  |---|---|
  | Normal | Normal, Dissolve |
  | Darken | Darken, Multiply, Color Burn, Linear Burn, Darker Color |
  | Lighten | Lighten, Screen, Color Dodge, Linear Dodge (Add), Lighter Color |
  | Contrast | Overlay, Soft Light, Hard Light, Vivid Light, Linear Light, Pin Light, Hard Mix |
  | Compare | Difference, Exclusion, Subtract, Divide |
  | Colour | Hue, Saturation, Color, Luminosity |
  | Groups only | **Pass Through**: the group's layers blend with what's below as if they weren't grouped. New groups start as Pass Through, like in Photoshop |
- **Fill opacity**: fades a layer's own paint but not its effects, so a
  layer at 0% fill can show only its stroke or shadow.

### Layer styles (effects)

Right-click a layer and choose **Layer style…** (also in the Layer menu).
Effects are settings on the layer, so the painting underneath never changes:
paint on the layer and its shadow or stroke follows.

- All ten of Photoshop's effects: **Drop Shadow**, **Inner Shadow**, **Outer
  Glow**, **Inner Glow**, **Bevel & Emboss** (outer, inner, emboss, pillow
  and stroke emboss; smooth, chisel hard and chisel soft), **Satin**, **Color
  Overlay**, **Gradient Overlay**, **Pattern Overlay** and **Stroke**
  (outside, inside or centre; filled with a colour, gradient or pattern).
- Each effect has its own blend mode and opacity, and you can add several of
  one kind (two strokes, three shadows…). Tick an effect off to hide it, or
  turn them all off at once.
- **Global light**: shadows and bevels can share one light direction, so
  changing one changes them all.
- Shadows can be knocked out by the layer (so they don't show through
  see-through parts), and **Fill** fades the layer's own paint while its
  effects stay.
- Effects work on groups too: the group is drawn as one picture, then
  styled.
- Changes show on the canvas as you make them; OK makes them one undo step,
  Cancel puts everything back.
- **Copy, Paste and Clear layer style** from the right-click menu. Layers
  with effects show **fx** in the Layers panel.
- Effects are kept in `.mookart` files, open from Photoshop files as
  editable effects, and are written back when you export a `.psd`.
- They work in **Draw together** sessions.

How close to Photoshop: strokes, colour overlays, pattern overlays and drop
shadows match Photoshop's own results almost exactly in the test files.
Glows, inner shadows and gradient overlays are close. Bevel & Emboss and
Satin are approximations: they look right but aren't pixel-identical.
Contours, noise and jitter settings in Photoshop files aren't used (effects
are drawn with the standard linear contour), and noise gradients come in as
plain gradients.

### Selections and the clipboard

- **Select tool** (M): rectangle, ellipse, lasso and magic wand. Hold Shift
  to add, Alt to subtract, both to keep only the overlap.
- Select all (Ctrl+A), deselect (Ctrl+D), invert (Ctrl+Shift+I), with
  marching ants around the selection.
- With a selection, brushes, smudge, fill, filters, delete and copy only
  affect the selected area.
- **Delete** clears the selection (or the whole layer without one).
  **Shift+Backspace** fills it with the current colour.
- **Copy, cut and paste** (Ctrl+C, Ctrl+X, Ctrl+V) use the system clipboard,
  so pictures move between Mookart and other apps. **Copy merged**
  (Ctrl+Shift+C) copies all layers. Pasting makes a new layer, in the same
  place when it was copied from Mookart.

### Transform and shapes

- **Free transform** (Ctrl+T): scale, rotate, flip and move the selection, or
  the whole layer when nothing is selected.
  - Drag inside the box to move, a corner or edge to scale (Shift keeps the
    shape), outside to rotate (Shift snaps to 15°).
  - The bar above the canvas takes exact width, height and angle, and has
    Flip buttons and a **Smooth** switch. Turn Smooth off for crisp pixel art.
  - Enter applies, Esc cancels.
- **Warp** (the Warp button while transforming): bend the picture with a
  3×3 to 6×6 grid of points. Drag a point to bend, drag inside to move it
  all; the picture bends smoothly through every point.
- **Liquify** (Image > Filters > Liquify…, Ctrl+Shift+X): push, twirl
  (either way), pinch, bloat and restore with a brush, with size and
  strength. Twirl, pinch, bloat and restore keep working while you hold the
  pen still. Live preview; Enter applies, Esc cancels, **Restore all** starts
  over. `[` and `]` change the size.
- **QuickShape:** hold the pen still for a moment at the end of a stroke and a
  wobbly line, circle, ellipse, rectangle or square becomes a clean one. A
  snapped line keeps following the pen until you lift it. Turn it off in Tool
  options.
- **Symmetry** (View > Symmetry, or the toolbar): mirror strokes left/right,
  top/bottom or both, with guide lines. Each mirrored stroke is one undo
  step.

### Filters (Image > Filters)

Blur, Sharpen, Hue/Saturation (Ctrl+U), Brightness/Contrast, Curves (Ctrl+M)
and Invert (Ctrl+I). Each one shows a live preview on the canvas while you
adjust it. OK applies it and Cancel puts things back. With a selection, only
the selected part changes.

### Image menu

Canvas size (crop or extend, with a 9-point anchor), image size
(high-quality resampling, keep proportions, by percent or pixels), flip
horizontally or vertically, rotate 90°, background colour. All of them can be
undone.

### Reference panel

Open pictures to keep in view while you paint. Each has its own zoom
(scroll) and pan (drag), and the eyedropper picks colours straight from them.
Your reference pictures reopen next time.

### Timelapse

- Mookart records your painting as you go: a frame after each change, up to
  1080 px, taken in the background so painting never slows down.
- The recording is saved inside the `.mookart` file, so it keeps growing
  across sessions.
- **File > Timelapse > Watch and export…** plays it back and saves it as an
  **MP4 video**, an **animated GIF** or **PNG frames**. You can choose:
  - the size, up to 1080 px
  - the length: up to 10, 15, 30 or 60 seconds, or every frame
  - frames per second
  - how long the finished picture stays on screen at the end
- Very long paintings keep every other frame past 4000 frames, so the whole
  painting still fits.
- Recording is on for new pictures. **File > Timelapse > Record** turns it
  off, and **Delete recording** starts over.

### Files

| Format | Open | Save / export | What's kept |
|---|---|---|---|
| **Mookart** (`.mookart`) | ✓ | ✓ (Ctrl+S) | Everything: layers, groups, clipping, blend modes, the timelapse. Files from before the rename (`.easel`) open too |
| **Photoshop** (`.psd`, `.psb`) | ✓ | ✓ (`.psd`) | See below |
| **OpenRaster** (`.ora`) | | ✓ | Layers, groups, clipping, opacity, blend modes, visibility (layer effects aren't part of OpenRaster, so they're left out). Opens in Krita, GIMP and MyPaint |
| PNG, JPEG, WebP, BMP | ✓ | ✓ (Ctrl+Shift+E) | The flattened picture. JPEG is flattened onto white |

**Opening Photoshop files** (File > Open, or drop them on the window) brings
in every pixel layer with its name, opacity and fill, layer effects (as
editable effects), blend mode, visibility, lock alpha and clipping; groups, nested and folded, with their blend modes
(Pass Through included); and layer masks, including their density and feather.
Layer masks are applied to the layer's pixels. It reads 8, 16 and 32-bit
files in RGB, grayscale, CMYK, Lab, indexed and bitmap colour, and large
`.psb` documents. Files without layers open as a single layer.

Some things in Photoshop have no Mookart equivalent yet. When a file uses
them, Mookart opens it anyway and lists what differs:
- adjustment layers come in as empty layers
- vector masks that weren't also saved as pixels are left out
- group masks are applied to each layer in the group
- knockout and artboards aren't supported

The reader was checked against over 350 test files from the open-source
[psd-tools](https://github.com/psd-tools/psd-tools) project, comparing
Mookart's result with Photoshop's own flattened copy in each file. Every
blend mode except Dissolve (which is random by design) matches Photoshop to
within 1 level out of 255.

**Exporting emotes** (File > Export emotes…): every size each platform wants,
in one go: Twitch emotes (112, 56, 28; also BTTV, FFZ and 7TV), Twitch sub
badges (72, 36, 18), Discord emoji (128), Discord stickers (320), YouTube
emoji (48, 24) and any other sizes you type. Use the whole canvas, the
picture trimmed to its paint, or the selection; it's centred in a square.
Scaling keeps soft edges clean (no dark fringes), and a sharpen setting keeps
small sizes crisp. Previews show every size at its real size on dark and
light chat backgrounds. One PNG per size, named `name_112.png` and so on.

**Exporting Photoshop files** (File > Export Photoshop file (.psd)…) keeps
layers, names, groups (open or folded), clipping masks, opacity, fill, layer
effects (with their patterns) and the global light, blend modes, hidden
layers and lock alpha. The background colour becomes a "Background"
layer.

Also:
- **Import an image as a layer**, or drop images on the window.
- **Open recent** files.
- **"Save changes?"** before closing, New or Open. The title shows `*` while
  there are unsaved changes, and undoing back to the saved state clears it.
- Saving writes to a temporary file first, so a crash mid-save never damages
  the previous version.
- **Crash recovery:** unsaved work is written to a recovery file every 2
  minutes, in the background. If Mookart closes unexpectedly, it offers to
  recover your work next time.

### Undo and history

Undo (Ctrl+Z) and redo (Ctrl+Shift+Z or Ctrl+Y) for everything. The
**History panel** lists every step, and clicking one jumps there. Undo
history uses a memory budget, so long sessions don't run out of memory.

### Workspace and themes

- **Panels:** Navigator, Colour, Brushes, Brush editor, Tool options,
  Layers, History, Reference and Pen test. Dock them anywhere, stack them as
  tabs, float them or close them. The Window menu brings them back, and
  Window > Reset layout puts everything back where it started. Your layout
  is remembered.
- **Themes:** Mookart (black, grey and white, the default), Dark, Light,
  Midnight and Tactical (olive drab with a coyote-tan accent). Make your own with Theme > Open themes folder (see
  [Theme files](#theme-files)); Theme > Reload themes picks up changes.
- Inter for text, Phosphor icons.

### Streaming

**View > Stream window** opens a second window with only the picture in it:
no menus, panels or brush outline. Paint in the main window as usual and
capture the stream window in OBS (Window Capture).

- **Stream options** (View menu): show the whole picture or follow your
  zoom and rotation; pick the background (or one click for green screen);
  checkerboard or background colour behind see-through parts; a soft dot
  where your pen is; friends' cursors and chat bubbles when drawing
  together.
- **Hide picture on stream** (Ctrl+Shift+B) swaps the picture for a "Be
  right back" message (the text is yours to change) until you press it
  again.
- Keep the main Mookart window open (it can sit behind other windows): the
  stream window updates along with it, so minimising Mookart pauses it.

### Pen and tablet

- Pen pressure, tilt and barrel rotation through Windows Ink. The pen's
  eraser end erases whatever tool is selected.
- Windows Ink's tap ripples are turned off over the canvas.
- Touch screens: one finger pans, two fingers pinch to zoom and rotate.
- The **Pen test** panel shows the device (`pen`, not `mouse`), live
  pressure, tilt and samples per second. If it says `mouse`, or pressure is
  stuck at 100%, turn **Windows Ink** on in your tablet's driver settings
  (Wacom, Huion, XP-Pen…). Mookart uses Windows Ink, not the older Wintab.

### Discord status

Optional, and off until you turn it on (Help > Discord status…). It shows
"Playing Mookart" on your Discord profile, and you choose what else to show:
file name, tool and brush (with the tool's icon), canvas size and layer
count, strokes painted, time spent, "Away" when you're idle, and a download
button. It talks to the Discord app on your computer and logs what it does
to `discord.log` in the settings folder.

## Drawing together

Draw on one picture with friends, live, over the internet. Click **Draw
together** in the menu bar.

- **Host:** shares the picture that's open. You get an invite code to send
  your friends (Copy invite code).
- **Join:** paste a friend's code. Their picture replaces the one open here
  (Mookart asks you to save first if it has changes).
- Everyone sees everyone's **cursors with their names**, and **strokes as
  they're drawn**.
- **Chat:** click **Chat** in the menu bar (or press **Enter** on the
  canvas), type, and press Enter to send. Messages also pop up in a bubble
  next to the sender's cursor for a few seconds. While the chat is closed,
  new messages show in the status bar and the Chat button counts them.
- **Everything works together:** brushes, eraser, smudge, fill, selections,
  filters, free transform, paste, all layer, group and clipping changes,
  blend modes, canvas size, image size, flip and rotate.
- **Undo only undoes your own edits** (Ctrl+Z), even after others have drawn
  on top. Redo (Ctrl+Shift+Z) brings them back. The History panel's
  jump-to-step is off while sharing.
- The people list shows who's here. The host can **remove** someone, and
  **End session** finishes it for everyone. Everyone keeps the picture; save
  it to keep it.
- Someone joining starts everyone's undo history fresh from that point.
- Everyone needs the **same version** of Mookart (the updater keeps you
  current).

How it connects: copies of Mookart connect straight to each other where
possible, using [iroh](https://iroh.computer) (it gets through most home
routers), and through iroh's free public relay servers when a direct
connection isn't possible. Everything is encrypted end to end; relays can't
see the picture. The people you connect to, and the relay, can see your IP
address, as with any online game.

Under the hood, every edit travels as a small description (which brush, the
pen samples, the layer…), not as pixels. The host puts everyone's edits in
one order and every copy carries them out the same way, so everyone ends up
with exactly the same picture. Your own edits show instantly and are fitted
into that order as they're confirmed. Every 20 seconds the copies compare
fingerprints, and one that has drifted is quietly replaced by the host's.

## Shortcuts

Press **F1** in Mookart to see these at any time.

| Keys | Action |
|---|---|
| B / E / S / G / I / M / V | Brush / eraser / smudge / fill / eyedropper / select / move |
| Shift+G | Gradient |
| `[` `]` | Smaller / bigger brush |
| Alt + click | Pick a colour |
| X | Swap with the previous colour |
| Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y | Undo, redo |
| Esc | Cancel the stroke, move or transform in progress |
| Ctrl+N / O / S, Ctrl+Shift+S | New, open, save, save as |
| Ctrl+Shift+E | Export image |
| Ctrl+Alt+C, Ctrl+Alt+I | Canvas size, image size |
| Ctrl+C, Ctrl+X, Ctrl+V | Copy, cut, paste as a new layer |
| Ctrl+Shift+C | Copy merged (all layers) |
| Ctrl+A, Ctrl+D, Ctrl+Shift+I | Select all, deselect, invert selection |
| Shift / Alt while selecting | Add to / subtract from the selection |
| Delete, Shift+Backspace | Delete the selection (or clear the layer), fill the selection |
| Ctrl+T, Enter, Esc | Free transform, apply, cancel |
| Ctrl+Shift+N, Ctrl+J, Ctrl+E | New layer, duplicate, merge down |
| Ctrl+] / Ctrl+[ | Move layer up / down |
| Ctrl+G, Ctrl+Shift+G | Group layer, ungroup |
| Ctrl+Alt+G | Clipping mask on / off |
| Ctrl+U, Ctrl+M, Ctrl+I | Hue/saturation, curves, invert |
| Ctrl+Shift+X | Liquify |
| Space + drag, middle drag | Pan (Space works with the pen too) |
| R + drag, Shift+Space + drag | Rotate the view (Shift with R snaps to 15°) |
| Ctrl+Space + drag | Zoom |
| Wheel, Alt + wheel | Zoom, rotate at the cursor |
| 4 / 6, 5 | Rotate 15° left / right, reset |
| H | Flip the view (not the picture) |
| Ctrl+0, Ctrl+1, Ctrl+= / Ctrl+- | Fit, 100%, zoom in / out |
| F1 | Shortcuts |
| Pen eraser end | Erases, whatever tool is selected |
| Drop files on the window | Mookart and Photoshop files open, images become layers, brush files are imported |

## Where things are kept

On Windows, everything is in `%APPDATA%\Mookart`. **Help > Settings folder**
opens it.

| What | Where |
|---|---|
| Settings, layout, brush settings, recent files | `settings.json` |
| Your themes | `themes\*.toml` |
| My brushes | `brushes\My brushes\*.mookbrush` |
| Imported brush sets | `brushes\` (Clip Studio and single Procreate brushes are grouped into `Clip Studio brushes\` and `Procreate brushes\`) |
| Crash recovery | `recovery.mookart` |
| Discord status log | `discord.log` |

## What isn't there yet

- Adjustment layers, vector masks and text layers (Photoshop text comes in
  as pixels).
- Effect contours, noise and jitter, and Photoshop's "Blend Interior Effects
  as Group" options.
- Layer masks: Photoshop masks are applied to the pixels when a file opens,
  and Mookart can't make masks of its own yet.
- Pen pressure only works on Windows (through Windows Ink). On macOS and
  Linux the window library doesn't pass tablet pressure through yet.

## Theme files

```toml
name = "My theme"
base = "dark"        # "dark" or "light": the starting point
font_size = 13.5
rounding = 6.0
spacing = 1.1        # 0.8 compact … 1.2 roomy

[colors]
background = "#141415"
panel = "#1c1c1e"
canvas_area = "#262628"
text = "#e8e8ea"
text_dim = "#8a8a90"
accent = "#f4f4f5"
widget = "#2a2a2d"
widget_hover = "#38383c"
border = "#2e2e31"
```

Anything left out comes from the base theme. A theme with the same name as a
built-in one replaces it.

## The `.mookart` format

A zip archive:
- `mookart.json`: canvas size, background, and the layers bottom-first, each
  with name, opacity, blend mode, visibility, lock alpha, clipping, group and
  position
- `layers/<n>.png`: each layer, cropped to its content
- `merged.png`: the flattened picture, so the file is useful without Mookart
- `timelapse/<n>.jpg`: the timelapse frames, if any

Layers are 8-bit, like most painting apps.

## For developers

### Building

On Windows, double-click **`Build Mookart.bat`**. It builds
`dist\Mookart.exe` (the first build takes a few minutes). Optionally,
**`Install Mookart.bat`** puts Mookart in the Start menu and on the desktop
and makes `.mookart` files open in it, for your user only (no admin needed,
in `%LOCALAPPDATA%\Programs\Mookart`). `Uninstall Mookart.bat` removes it
again and keeps your settings.

```sh
cargo run -p mookart-app --release                    # run Mookart
cargo run -p mookart-app --release -- picture.mookart # open a file
cargo test --workspace                                # 150+ tests
cargo test -p mookart-app soak -- --ignored           # many random shared sessions
```

Release builds on Windows have no console window behind them.

Checking the Photoshop reader against a folder of `.psd` files (prints how
far each file is from Photoshop's own flattened copy):

```sh
MOOKART_PSD_DIR=path/to/psds cargo test -p mookart-file psd_corpus -- --ignored --nocapture
```

### Releasing

Releases are built by GitHub Actions (`.github/workflows/release.yml`) on
Windows and published to the public `mooriemoorie/mookart-releases`
repository. The code stays in the private `mooriemoorie/mookart` repository.

To publish a version: bump `version` in `Cargo.toml`, write
`release-notes.md`, and push to `main`. The workflow publishes any version
that isn't released yet (and does nothing otherwise). Every push also
copies this README to `mookart-releases` when it has changed. It needs a
`RELEASES_TOKEN` secret: a fine-grained token with Contents read/write on
`mookart-releases` only.

### How it fits together

| Crate | What it does |
|---|---|
| `mookart-core` | Document, sparse 64×64 tiled layers, all of Photoshop's blend modes, groups and clipping, compositing, undo/redo with a memory budget and grouped steps, whole-canvas edits (resize, resample, flip, rotate), layer ops (duplicate, merge, clear, move, reorder), flood fill |
| `mookart-brush` | Brush engine: round and bitmap tips, textures, dual tips, pressure curves, tilt and rotation, jitter (size, angle, opacity, colour), scatter, smoothing, Photoshop-style opacity/flow, wet mixing and smudge, eraser, alpha lock, live preview, built-in brushes and textures, JSON brush files |
| `mookart-import` | Brush importers: Photoshop `.abr` (v1/v2 and v6+: tips, textures, presets via Photoshop descriptors), Clip Studio `.sut` (SQLite: `Node` → `Variant` settings, effector blobs for pressure/random, tip previews from the `MaterialFile` tars), Procreate `.brushset`/`.brush` (zip of `NSKeyedArchiver` plists and PNGs). Examples: `abr_info` lists what each brush maps to; `sheet` renders every brush in some files to `import-sheet.png` |
| `mookart-file` | `.mookart` load/save (with the timelapse), image import/export, OpenRaster export, Photoshop `.psd`/`.psb` open (`psd_read.rs`) and export (`psd.rs`), timelapse video/GIF export (`timelapse.rs`) |
| `mookart-app` | The app (below) |
| `mookart-demo` | Headless brush demo; `cargo run -p mookart-demo --bin brush_sheet` renders every built-in brush to `brush-sheet.png` |

`mookart-app`:

| File | What it does |
|---|---|
| `app.rs` | Menus, toolbar, status bar, files, dialogs, themes, settings, crash recovery |
| `workspace.rs` | The canvas tab: pointer input (pen / mouse / touch), navigation, tools, CPU mirror of the canvas for the eyedropper and navigator |
| `panels/` | One file per panel plus the registry (`mod.rs`). Adding a panel: a new file, one `Tab` variant, one `PANELS` line |
| `session.rs` | Document + tool state, strokes, move preview, which tiles to redraw. No UI code, unit-tested |
| `canvas_gpu.rs`, `canvas.wgsl` | GPU canvas texture, tile uploads, zoom/rotate/flip, supersampling, checkerboard behind transparency |
| `view.rs` | View maths; every operation keeps the point under the cursor fixed |
| `pen.rs` | Windows pen extras (tilt, rotation, eraser end, side button) and turning off Windows Ink's tap ripples |
| `theme.rs`, `themes/*.toml` | Theme loading, fonts, dock styling and the built-in themes |
| `brushes.rs`, `panels/brushes.rs` | Brush library (built-in, My brushes, imported sets loaded in the background) and the Brushes panel with live stroke previews |
| `panels/brush_editor.rs` | Brush editor: every engine setting, pressure-curve editor, live preview, save/export |
| `transform.rs`, `quickshape.rs` | Free-transform maths and handles; QuickShape recognition |
| `panels/reference.rs` | Reference pictures |
| `together.rs`, `collab/` | Drawing together: `collab/op.rs` (every edit as data, carried out identically everywhere), `collab/shared.rs` (the shared order, catching up, per-person undo, snapshots), `collab/net.rs` (iroh connections, invite codes, the host's hub), `together.rs` (the app side: people, cursors, live strokes, chat) |
| `timelapse.rs` | Timelapse recorder (frames from the canvas updates, encoded on a background thread) and the Watch and export window |
| `discord.rs` | Discord Rich Presence: the activity shown, and the IPC connection thread |
| `update.rs` | Update check, download, checksum, swap and restart |
| `icons.rs` | Phosphor icons and the square icon button |
| `build.rs`, `assets/` | App icon (`mookart.ico`, made by `assets/make_icon.py`), embedded into the exe on Windows; Inter font (SIL Open Font License, see `assets/fonts`) |
| `settings.rs` | Settings file, config folder |
| `dialogs.rs` | New canvas, canvas size, image size |
| `panels/layers.rs` | Layers panel: the layer tree, groups, clipping, blend modes, right-click menu, and the Layer menu |

### Design notes

- **Pixels:** premultiplied RGBA `f32`, blended in sRGB like PS/CSP/Procreate.
- **Tiles:** missing tiles are transparent, so big empty canvases cost nothing.
  Undo snapshots only the tiles a stroke touched.
- **Undo:** each step stores the *other* state and is applied by swapping, so
  undo and redo share one code path. Compound actions (merge down, import)
  are grouped into one step.
- **Unsaved changes** are tracked by an id on the newest undo step, so undoing
  back to the saved state clears the `*`.
- **One engine, many importers:** importers translate foreign brushes into
  `BrushPreset`. Settings with no equivalent are dropped and reported.
- **Two ways to paint a stroke:** most brushes build a coverage mask capped
  at the brush opacity (Photoshop's opacity/flow model) and apply it once.
  Wet brushes, the smudge tool and per-dab colour jitter instead paint dab
  by dab onto a working copy of the layer, so each dab can see what's there.
- **Blend modes** use the W3C compositing formula (the blended colour only
  counts where both layers have paint), with Photoshop's own formulas where
  they differ (Soft Light, Vivid Light, Hard Mix). Pass-through groups
  composite their layers onto a copy of what's below, then fade by the
  group's opacity.

## Roadmap

1. ~~Painting core~~ ✅
2. ~~Window, GPU canvas, pen input, shortcuts~~ ✅
3. ~~Dockable panels, themes, files, layers, canvas/image size, fill,
   eyedropper, move~~ ✅
4. ~~Photoshop `.abr` import and the Brushes panel~~ ✅
5. ~~Brush engine: wet mixing, smudge, tilt, textures, dual tips, brush
   editor~~ ✅
6. ~~Clip Studio `.sut` and Procreate `.brush` / `.brushset` import~~ ✅
7. ~~Start/end taper, Discord status~~ ✅
8. ~~Selections, copy/paste, symmetry~~ ✅
9. ~~Free transform, QuickShape, Reference panel~~ ✅
10. ~~Filters, layer groups and clipping masks~~ ✅
11. ~~Timelapse, PSD export~~ ✅
12. ~~PSD import, all Photoshop blend modes~~ ✅
13. ~~Drawing together (peer-to-peer multiplayer)~~ ✅
