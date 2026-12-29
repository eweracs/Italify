# What’s New in Italify

The release notes customers read **inside the plugin** – the Settings
window’s *What’s New* pane, and the window that comes up after an update –
and on the website’s changelog page (docs/AUTHORING.md, *The changelog*).
This file is bundled into both plugin targets; `CHANGELOG.md` is not.

Same grammar as `CHANGELOG.md` (`## [X.Y.Z] – YYYY-MM-DD`, then `### Added`
/ `### Changed` / `### Fixed`, then `- ` bullets, continuation lines
indented two spaces), but a different voice: what changed for someone
using Italify, in a sentence or two per bullet. No function or file
names, no build, website or vendor tooling – the same rule as the public
release notes, which are condensed from these sections. A release with
nothing user-facing gets no section here (and then no window after the
update). `## [Unreleased]` is shown in Debug builds only. Inline
Markdown understood: `**bold**`, `*italic*`, `` `code` ``, `[links](…)`.
See RELEASING.md.

## [Unreleased]

## [0.39.0] – 2026-12-29

### Added

- ***Spine* tag for inflection control.** Adjust how inflecting curves
  are transformed, whether they include an explicit inflection point
  or not.

### Changed

- **Speed and size optimisations.** The plugin is about a quarter
  smaller and the filter runs up to 50 % faster.
- **Metadata storage efficiency.** Some optimisation in how anchor
  links and terminals are stored. Files are converted when you open them.
- **Separate settings for neighbouring terminals.** Two terminals that
  meet in one node can now each have their own angle, position and
  Curve Flow.

### Fixed

- **Inflecting curves with explicit inflection points transform better.**
  Curves now come out the same with and without them and stay smooth.
  Existing such curves might change.
- ***Keep nodes on extremes* now works correctly on quadratic outlines.**
  Quadratic curves with two offcurves were deformed and quadratics with
  three or more offcurves were skipped entirely. This is now fixed.
- **Tags on pasted outlines are read correctly.** Fix Point, Curve Flow
  and terminal settings could get ignored after copying outlines, and
  terminals that were switched off could come back on.
- **Linked masters using *Generate from*.** Running the filter no longer
  writes the source’s tags into the linked master.
- **Python scripts and linked masters.** `all_masters=True` no longer
  writes to masters that import their data from another master. Diagonals
  added by a script previously didn’t store their main axis.

## [0.38.1] – 2026-12-25

### Added

- **A new [Italify forum](https://italify.discourse.group) is live.** Ask
  your questions, report problems or request features and improvements.
  Come and say hi!

## [0.38.0] – 2026-12-24

### Added

- **Recognition of terminals using open corners.** Added support for
  more constructions of terminals.
- **Link masters instead of propagating.** *Glyph → Italify → Link
  Masters…* lets you set a master from which other masters should
  import their Italify data (diagonals, tags, anchor links).
- **Set the source for many glyphs at once.** No need to open the filter
  to set *Generate from* anymore. You can now use *Glyph → Italify →
  Generate from…* to do the same.
- **Reworked terminal settings.** Hover over a terminal to access its
  settings: angle and position on the inside, Curve Flow on the outside.
  Select multiple terminals to set their properties in one go.
- **Batch-set node settings.** Adjusting a Fix Point value or Curve Flow
  now sets every selected node with the same tag.
- **Terminal Curve Flow in the Python API.** Scripts can read and adjust a
  terminal’s Curve Flow with `terminal_curve_flow` and
  `set_terminal_curve_flow` – see the Python API page.

### Changed

- **Cancel now cancels *Generate from* too.** A source chosen in the
  filter window is only saved when you click *Apply*.
- **More compact *Auto* menu.** The functions for automatic settings are
  now bundled in *Glyph → Italify → Auto*: *Tag Diagonals* and *Link
  Anchors*.
- **Curve Flow is set automatically for terminals.** For a terminal with a
  curve on each side, Italify now sets the Curve Flow itself and updates
  automatically. To adjust it, click the Curve Flow button outside the
  terminal and drag right on the canvas – hold ⇧ to move both extreme lines
  at once – or click *Auto* to go back.
- **Better terminal detection.** Italify now recognises terminals it used
  to miss, such as those of commas, ogoneks and the foot of a *7*, and no
  longer mistakes the narrow joints of letters like *b*, *h* and *q* for
  terminals. These glyphs can come out differently than before.
- **Simpler horizontal and vertical terminal handling.** The *Keep
  terminals* sliders now apply only to terminals at an angle. A
  horizontal cut stays horizontal and a vertical one follows the slant,
  unless you give it settings of its own. This replaces the old setting
  *Only detect non-orthogonal terminals*.
- **More efficient tag storage.** Italify stores its information on
  diagonals far more compactly, which makes tagged fonts up to a quarter
  smaller. Your files are converted when you open them. Note that this
  makes files unreadable for older Italify versions, so make sure you
  are up to date.
- **Auto-linking skips corner nodes by default.** *Auto-Link Anchors* now
  links an anchor away from any curve to the nearest smooth node rather
  than a corner. To link to corners as before, tick *Corner nodes* under
  *Auto-link anchors to* in *Settings → Advanced*.

### Fixed

- **Added missing *Remove Anchor Link* to the context menu.** With
  linked anchors selected, this now appears in the context
  menu. Previously, it was only available through a keyboard shortcut.
- **Correct position/angle for left-facing vertical terminals.**
  An unexpected edge case bug got squashed.
- **Some fixes concerning curve/line corners.** This concerns corners
  at orthogonal lines, or very small open corners.
- **Improved handling of curves missing extremes.** Some edge cases with
  exploding outlines and collapsing corners are fixed.
- **Terminals keep their corners when *Position* is below 100 %.** On some
  terminals cut at an angle, one corner could end up far outside the
  glyph, or stay behind while the other one moved.

## [0.37.0] – 2026-12-05

### Added

- **Auto-Set Curve Flow for Terminals.** Right-click in the Italify
  Tagger, or choose *Glyph ▸ Italify* to set the Curve Flow of a
  terminal’s two curve corners automatically. Hold Option for all
  masters.

### Changed

- **Improved Terminal auto-detection.** If a terminal lies under
  a path, it is no longer picked up automatically, since it isn’t a
  visible edge. Tag it with *Toggle Terminal* if you want it treated as
  a terminal.
- **Use Tab in the Italify Tagger**, just like in Glyphs’ Select
  tool, to jump from one node to the next.

### Fixed

- **Small French translation fix.** Notices of modified parameters now
  read “Valeurs modifiées : **Police**.” and so on.
- **Match the Terminals between filter and tagger.** In some edge cases,
  the displayed Terminal tags didn’t match what the filter treated.
- **Handles can’t be Extras on Diagonals.** This was previously not
  enforced and led to unintended behaviour.
- **Open-corner terminals stay in place.** A tagged terminal with an
  open corner could send its corner node far off when the correction
  moved the curve back past the corner. Fixed.
- **Auto-Link Anchors respects allowed node types better.** Previously,
  anchors would link to nodes very far away if no allowed node type was
  found closer by. This unintended behaviour is now fixed.
- **Better handling of nodes not quite on extremes.** If a smooth curve
  node’s handles are not orthogonally aligned, Italify now handles this
  better. However, keeping nodes on extremes is still strongly recommended.

## [0.36.0] – 2026-11-27

### Changed

- **Completely reworked curve extension pipeline.** This greatly improves
  handling of curves not ending on extremes, with more intuitive control.
  See below for more details.
- **Limit Curve and Y-Snap are now Fix Point.** Select a curve corner, or a smooth node
  where a curve meets a straight line, and choose *Fix Point* from the
  context menu (`F`), then choose as a percentage how much the point should
  stay fixed. Default: 100 % – the point doesn’t move.
- **Custom Curve Extension is now Curve Flow.** Select a curve corner to
  adjust how strongly this curve is transformed, either by turning the
  attached dial or adjusting the line indicating the bounds.
- **Python scripts:** the curve extension functions are replaced by ones
  for Fix Point and Curve Flow, and the Y-Snap functions are gone – see
  the Python API page.

## [0.35.0] – 2026-11-19

### Added

- **Choose what anchors auto-link to.** *Settings and Licences… →
  Advanced* has a new *Auto-link anchors to* row: smooth curve nodes,
  corner nodes, path intersections and the closest curve intersection.
  Untick the kinds *Auto-Link Anchors* should leave alone.
- **Link to the Handbook.** The Glyph ▸ Italify menu and the filter window’s
  gear menu now open the Italify handbook in your browser.
- **Tip when diagonals aren’t added yet.** Diagonal correction only works on
  diagonals you have added in the Italify Tagger. To make this clearer, a
  popup now warns when no diagonals are found.
- **Spanish localisation.** Italify now también habla español. ¡Gracias,
  Federico Parra Barrios!

### Changed

- **Auto-Link Anchors finds path intersections.** An anchor sitting on the
  crossing of two paths now links to that crossing.
- **Edges of diagonals with offcurve nodes can be anchored.** Previously,
  only edges made up of a single line segment were allowed. Now edges with
  offcurve points are also allowed for anchoring.

### Fixed

- **Duplicate node edge case fixes.** Corners with multiple collapsed
  nodes that include offcurve nodes are now also treated as single points,
  not as (zero) curve segments.

## [0.34.0] – 2026-10-15

### Added

- **Better edge selection for diagonals.** Selecting diagonals is now
  easier, with clearer highlighting.
- **Auto-link specific anchors.** *Glyph → Italify →
  Auto-Link Anchors* now has a submenu: *All* (previous behaviour), and
  *Define…* lets you tick which anchors of the selected glyphs to link.

### Changed

- **Hinges and anchored edges for several diagonals at once.** Select
  corners of several diagonals and press H (or A) once to toggle all of
  them.

### Fixed

- **The Python API installs with the plugin.** `import italify` failed
  on a fresh install from the Plugin Manager.

## [0.33.1] – 2026-10-13

### Fixed

- **Intermediate layers of activated masters work.** An intermediate
  layer previously failed to show as activated when its master was.
  This is now fixed.

## [0.33.0] – 2026-10-12

### Added

- **French and German localisation.** Italify now speaks
  another proper language, and French. If you would like to assist in
  the translation of another language, please get in touch. You will
  receive **one free master credit** as thanks.

### Changed

- **Free trials last a week.** A trial from the website now runs for
  one week from when you enter its key, instead of 48 hours.
- **Y-Snap is no longer automatic.** Italify no longer applies the Y-snap
  tag automatically, since this made no practical difference and only led 
  to more problems instead. The *Keep line-to-curve corners on metrics*
  setting is gone. You can still set Y-snap tags yourself, of course.

### Fixed

- **Entering a licence code for a pass you haven’t started** now
  confirms what it added, instead of an empty “Added .”.
- **The Space + Shift preview follows *Generate from*.** A layer
  generated from another master or layer is now previewed from that
  source, the way the filter builds it, and the preview panel names the
  source at the top.

## [0.32.0] – 2026-09-29

### Added

- **Short licence keys.** Your licence now has a short key like
  `ITFY-XXXX-XXXX`. You can enter it in *Settings and
  Licences… → Licences*, once per Mac. Your purchases are all linked
  to this licence, so you are not required to enter a new licence code
  if you buy more credits. Long licence codes from older emails still
  work in the same field, and your key is shown there for copying.
- **Add to your licence.** When you buy more credits or another pass,
  enter your key on the Buy page, and the purchase is added to your
  licence. Your device picks it up by itself within a day, or you can
  use the *Refresh* button.
- **Start a pass only when you’re ready.** Time passes no longer start
  the moment you enter the code. Use *Start Pass…* in *Settings and
  Licences… → Licences* (or in the filter dialogue when a master is
  locked) to explicitly start a time pass. **Started on one Mac, it
  runs on all Macs/seats registered to that licence.**

### Changed

- **Time passes stack.** A time pass started while another is still
  running begins when that one ends, so no days are lost. A Mac added to
  your licence in the middle of a pass gets the rest of it.

## [0.31.0] – 2026-09-28

### Added

- **Control over terminal detection.** *Settings and Licences… →
  Advanced* has two new options: **Auto-detect terminals** and **Only
  detect non-orthogonal terminals**. Previously, terminals were always
  auto-detected. The `Filter` parameter takes both too, as
  `autoDetectTerminals:` and `nonOrthogonalTerminalsOnly:`.
- **Year passes and automatic renewal.** A one-year pass joins the time
  passes, and month and year passes can now renew automatically: you
  enter the code once, and renewals reach Italify by themselves as long
  as your Mac goes online once a month. *Settings and Licences… →
  Licences* shows when the pass renews; *Manage Renewal…* cancels it.

### Fixed

- **Terminals with duplicate nodes are now marked.** A terminal the
  filter found by itself was not drawn in green when its corners carried
  duplicate nodes, and *Toggle Terminal* could not switch it off. Both
  now work like on any other terminal.
- **Anchors on such terminals follow them.** An anchor linked to a
  corner of a terminal with duplicate nodes now correctly follows the
  transformation as well.

## [0.30.0] – 2026-09-23

### Added

- **Display the licence owner** *Settings and Licences… →
  Licences* now shows whom each licence code is issued to, in case you
  are using licences stemming from different buyers.

### Changed

- **Stems are now called Diagonals.** To avoid confusion with the stems in
  *Font Info → Masters* and to make the intention clearer, menus, messages,
  settings and the handbook now say *Diagonal* instead of *Stem*. This also
  makes *Stem compensation* clearer, since this corrects the weight loss in 
  vertical stems. **Note:** the underlying userData tags will automatically
  update to use the new naming. Using an older version of Italify later will
  not work anymore.
- **Python API renamed to match.** Scripts need updating: `add_stem`
  is now `add_diagonal`, `stem_id` is `diagonal_id`, `ItalifyStem` is
  `ItalifyDiagonal`, the `stems=` keywords are `diagonals=`, and so on –
  see the Python API reference. There are no aliases for the old names.
- **Add Diagonal is D.** The shortcut moved from S to D along with the
  name. A shortcut you customised in Settings is kept.

### Fixed

- **A purchased time pass no longer reads “Trial”.** The filter window
  labelled a bought pass “Trial until …”; it now says “Full licence
  until …”. Actual trials still say “Trial until …”.
- **Terminals stay on the sides you tag.** Terminals on segments next to
  each other resulted in an extra terminal being written on the joining
  segment. Old terminal tags still work, only re-tag if necessary.
- **Short straights between inflecting curves stay smooth.** A very short
  straight segment between two smooth curves with an inflection on at 
  least one side could collapse and leave a kink on each side.

## [0.29.1] – 2026-09-20

### Added

- **Export filter with master licences.** With master credits, the
  *Filter* custom parameter now also runs on interpolated instances – as
  long as every master the instance is interpolated from is activated.

### Fixed

- **Per-master parameters at export.** Parameters saved for a master, a
  group in one master or a layer are now interpolated when an instance
  between masters is exported. Before, they were ignored.
- **Curve extension and terminal settings at export.** These are now
  interpolated for instances between masters, too.

## [0.29.0] – 2026-09-20

### Added

- **Arrow keys for curve extension and terminal settings.** Click a
  control in the Italify Tagger to select it, then press ↑ or ↓ to
  change its value by 1 % – or by 10 % with Shift. A selected curve
  extension control shows its percentage.
- **Terminal settings also in upright sources.** If the slant angle is
  0° (e.g. when the angle lock is on and an upright master is selected),
  a selected terminal now still allows for angle and position control.

### Changed

- **The preview panel shows the locked angle.** With the angle lock on,
  the Space + Shift preview panel shows the angle the preview really
  uses – the layer’s own – marked with a padlock.

### Fixed

- **Terminal position on open corners.** A terminal drawn with open
  corners now follows *Keep terminals → Position* – the filter’s and its
  own – like any other terminal.
- **Doubled nodes.** A terminal whose corners are doubled nodes now
  also shows angle and position controls. The same is fixed for curve
  extension settings.

## [0.28.0] – 2026-09-20

### Added

- **Settings and Licences.** A new window – *Glyph → Italify → Settings
  and Licences…*, also in the filter dialogue’s gear menu – now offers
  a centralised place for Italify preferences and licensing.
- **Custom shortcuts.** Every single-key shortcut of the Italify Tagger,
  including the key that activates it, can be re-assigned or removed in
  the Settings window. The right-click menu shows your keys.
- **Advanced options without the Macro panel.** *Flatten intersections*,
  the automatic metric snap, *Correct tagged stems only* and the
  keep-extremes tolerance are now checkboxes and a field in the Settings
  window, next to a switch for the log file.
- **What’s New.** After an update, Italify shows what changed since the
  version you had. You can switch this off in the new Settings window.

### Changed

- ***Generate from* suggests the source by axis location.** In a font
  with an italic or slant axis, the suggested source is the layer at the
  same position on every other axis – whatever the masters are called.
  Intermediate and alternate layers are matched with their counterparts.
- **Resetting modified parameters is a button.** A ↺ button appears next
  to the status line while it reads “… parameters modified”, replacing
  the entry in the ⋯ menu.
- **Licence codes are entered in the Settings window.** The filter
  dialogue’s *Licence…* button and its gear menu now lead there, closing
  the dialogue on the way.

### Fixed

- **A doubled start point no longer reorders the path.** A path starting
  on a doubled node came back with a different start node – the same
  shape, but no longer compatible with the other masters.
- **Red anchors under the tagger’s own in Glyphs 4.** Glyphs 4 kept
  drawing its red anchor markers beneath Italify’s blue ones.
- **Locked angle with several angles selected.** The angle field showed
  “0°” when the selected layers disagreed; it is now empty.
- **UI fixes.** Minor improvements to some UI details.

## [0.27.0] – 2026-09-18

### Added

- **Keep terminals is now two sliders.** *Angle* is the slider you know.
  The new *Position* lets a terminal follow the curve correction along
  its stroke, instead of staying where a plain slant puts it. Files and
  Filter parameters saved with earlier versions behave exactly as before.
- **Individual terminals can have their own settings.** Select a
  terminal in the tagger and drag its two knobs. A small reset button
  marks terminals that carry their own values.
- **Generate from.** A layer can now be generated from another master.
  The filter rebuilds it from that master’s outlines every time it runs,
  so an italic master follows its upright.
- **Angle lock.** The angle can be locked to each layer’s own italic
  angle.
- **Paste Tags onto Selection.** Copied tags can be pasted onto the
  selected nodes.
- **Python API:** `resolved_parameters`, `auto_link_anchors` and
  per-terminal settings are new.

### Changed

- **Python API:** `correct()` now takes `keep_terminal_angle` and
  `keep_terminal_position` instead of `keep_terminals`.
  `set_limit_curve` is removed; use `set_curve_extension(…, 0)` instead.
- **No Curve Correction wins over Curve Extension** where both apply.

### Fixed

- **Inktraps hold their length more reliably** – they are re-solved
  after the stem correction, and find their endpoint next to a No Curve
  Correction segment.
- **Adding an Italify Filter parameter in Font Info no longer crashes
  Glyphs**, and the dialogue lays out correctly there.
- **The *Save for* popup no longer overlaps the Save button** in
  Glyphs 4.

## [0.26.0] – 2026-09-05

### Added

- **Your licence is now registered to your Mac.** When you enter a code,
  Italify registers that Mac with the licence server. A licence covers
  up to three Macs per seat; a trial covers one. Codes you entered
  before this update keep working as they are.
- **One online moment.** Entering a code needs an internet connection;
  afterwards Italify checks in briefly once a day. What it sends: the
  code, a hashed hardware identifier, the Glyphs version and the plugin
  version. Never your fonts or files.
- **Seats for teams.** Additional seats can be bought on the
  [Buy page](https://www.sebastiancarewe.com/italify/buy).

### Changed

- **Licence terms updated** for seats, device registration and what the
  plugin sends: [licence terms](https://www.sebastiancarewe.com/italify/eula).

## [0.25.0] – 2026-08-31

### Added

- **Licence codes by card payment.** Codes bought by card on the Buy
  page arrive by email the moment the payment lands. Enter them within
  90 days of purchase.

## [0.24.1] – 2026-08-31

### Fixed

- **The curve-extension control now appears everywhere it should.** At
  corners where Italify takes the curve as it is, the teal control now
  appears too, resting at “no extension” – drag it to add as much
  extension as the geometry supports.

## [0.24.0] – 2026-08-31

### Added

- **Adjustable curve extension.** Selecting a corner node whose curve
  Italify extends internally now shows a draggable teal control: slide
  it to set how much of that extension is used, from the full extension
  down to none. Partial settings interpolate between masters and reset
  with ⌫.

### Changed

- **Live preview on unlicensed masters.** The filter dialogue no longer
  hides behind a lock: the sliders and the preview work normally, and
  only applying is withheld. A licence bar at the bottom shows what is
  covered and lets you activate a master in place.

### Fixed

- **Stable stem directions.** A stem’s slant direction could in rare
  cases flip from one run to the next.

## [0.23.0] – 2026-08-01

### Added

- **Import.** *Glyph → Italify → Import* copies stems, tags and anchor
  links onto the selected glyphs from another master – of the current
  font, or of another `.glyphs` / `.glyphspackage` file. Imported kinds
  replace what the glyphs carry; one undo reverts the whole batch.

### Changed

- **“Clear all” is now “Clear”.** The submenu reads *Clear → Stems /
  Tags / Anchor Links / All*.

## [0.22.0] – 2026-07-30

### Added

- **Keep nodes on extremes.** A new checkbox at the bottom of the filter
  dialogue, off by default. Where a curve cannot be described with its
  node on the extreme, Italify leaves that node where the correction
  placed it rather than distorting the curve.

## [0.21.2] – 2026-07-29

### Added

- **⌘X cuts the selection.** Copies the selected stems, tags and anchor
  links and removes them in one undo step.
- **Italify is listed in the Glyphs Plugin Manager.** Install and update
  it from there.

### Changed

- **Auto-Tag Stems handles condensed, tapered and fused designs much
  better** – nearly vertical strokes, shallow tapers, fused apexes and
  hairlines now tag, with new safeguards against over-tagging.
- **Automatic anchor edges follow the outline, not the sidebearings.**
- **Tab cycles mixed selections** through the highest type present –
  stems first, then tags, then anchors.

### Fixed

- **Asymmetric stems are no longer flagged as corrupted.**

## [0.21.1] – 2026-07-28

### Changed

- **Time-limited licences start when you enter the code**, not when it
  was issued – a one-week licence is a full week from the moment you
  paste it, and the free trial likewise.

## [0.21.0] – 2026-07-28

### Added

- **Glyphs 4.** Italify now also runs in Glyphs 4.

### Changed

- **Parameter values are stored at the precision the dialogue shows**,
  so moving a slider away and back no longer marks the file as changed.

## [0.20.1] – 2026-07-18

### Added

- **Direction arrow.** A selected anchor with an x/y link shows a small
  arrow below its marker; click it to toggle between left/right and
  up/down movement (⌥ changes all masters).

### Fixed

- **x/y-intersection anchor links now actually follow** the curve they
  are linked to.

## [0.20.0] – 2026-07-18

### Added

- **Auto-Link Anchors.** One command links every unlinked anchor: anchors
  sitting on a curve get an x/y-intersection link, everything else links
  to its nearest node. Anchors you linked by hand are never touched.
- **Smarter anchor links.** Links can attach to path intersections and
  to a curve’s intersection with the anchor’s own x or y.
- **Scope the export filter.** The `Filter = Italify;…` custom parameter
  takes `include:` / `exclude:` glyph lists, wildcards allowed.
- **Wildcards in glyph groups.** A group’s member list accepts live
  patterns such as `*-ar`.

### Changed

- **Toggle Terminal moved from T to C** – T switches to the Text tool
  again – and **Esc** leaves the tagger.
- **The “Save for:” picker opens on the scope currently in use.**
- **Corners can no longer be dropped onto another stem’s nodes.**

### Fixed

- **A Y-Snap tag on a doubled node now always takes effect.**

## [0.19.0] – 2026-07-18

### Added

- **Run Italify from a script.** `italify.correct(layer, angle=10, …)`
  runs the same pass as the filter dialogue, one undo step per call. See
  the [Python API reference](https://www.sebastiancarewe.com/italify/python-api).

### Changed

- **Stem compensation now defaults to 0 %.** Fresh installs no longer
  widen stems unless you turn the slider up; saved settings are
  unchanged.
