# timber

The toolkit of aurora, a desktop for [PAX](https://github.com/wolffe-lang/pax), written in
[wolf](https://github.com/wolffe-lang/wolf-lang). A program says what is in its window, and timber lays it out, draws it in
the one theme that every program shares, and draws again only what changed.

**Status: early.** A program can open one window at the display server of [horizon](https://github.com/wolffe-lang/horizon),
with boxes, text, icons, buttons, fields, progress bars, and lists and grids in dark or light. A list may have millions of
rows, since only those in sight are described. Lists can have column headings. Text and files can be copied, cut and pasted.
A password can be typed without being shown. Menus with submenus open over the window; there is no menu bar yet. An icon
asked for by name is drawn from its file.
Nothing has run on PAX. Names will change, so do not depend on it yet.

```wolf
var v = page.page(theme.STRIP)
page.row(mut v, "buttons", page.box(page.FILL, page.NATURAL))
page.space(mut v, page.FILL)
page.button(mut v, "cancel", "Cancel", true, false)
page.button(mut v, "save", "Save", true, true)
page.end(mut v)
```

Use `page.progress(mut v, "copy", "Copying files", "12 copied", 12, 0, page.FILL)` to show work in progress. Pass a
positive total to show how much is done. With no known total, the bar stays empty and the detail can still count the work.
A change to the counts that leaves the same pixels does not damage the picture. Use a separate button to offer Cancel.

Use `page.dialog` as the last box of a window. It dims the rest of the page and keeps Tab, the pointer, and keys inside it
until the application leaves it out of the next description. Use a row for its buttons, with the usual button on the right.
Enter presses the focused button, or the usual one when no button has focus. Escape presses the named Cancel button.
Mark a destructive confirmation as dangerous to start on Cancel instead of its usual button when it has no field.
A dialog that is higher than its window is as high as the window and scrolls: by the wheel, and to what the keyboard goes
to. If its last part is a row, that row stays at its foot, so put the buttons there.

A `page.check` sends `PRESSED` when clicked or when its user presses Space; Enter presses the window's usual button
there. The program keeps the checked value. For a `page.choice`, say each `page.option` then `page.end`. Tab gives the
group one stop; arrows and clicks choose an available option. `PRESSED` names the group in `path` and the zero-based
option in `index`; a button or check reports `index == -1`.

The other mouse button, the menu key and Shift+F10 come as `MENU`, with what they are about in `path` and `index`. Answer with
`ui.open_menu` in the same turn. What the user chooses comes as `CHOSE` with the item's name in `text`, and `CLOSED` says that
it was nothing. Say the items with `menu.item`, `menu.check`, `menu.choice`, `menu.line`, and `menu.begin` to `menu.end` for
a submenu.

A program that has the same thing in a menu, on a button and as a shortcut says it once in a table: `command.add(mut c, "open",
"Open", "Ctrl+O", true)`. `command.item` puts it into a menu and `command.button` on the page, and `ui.command_of` tells for each
event which command it is. A control that uses a key comes first: Ctrl+C in a field copies its text. `command.fault` refuses
shortcuts that belong to the desktop and those that would be typing.

A program draws by saying what is there, not by drawing: `page.drawing` begins an area, `page.stroke` is a line through points,
`page.filled` what lies within such a line, and `page.shape` a rectangle with or without round corners. Places are in 64ths of a
point from the corner of the area, so a graph looks the same at every scale. When one point of a long curve moves, only that
part of it is drawn again.

A program that must paint its own pixels, such as the page of a book, does that in a bitmap and hands it over. `page.painted`
shows it:

```wolf
let n = ui.add_painting(mut u, take b)
page.painted(mut v, "page", "Page 12", n, 0, 0, page.FILL, page.FILL)

var b = ui.borrow_painting(mut u, n)?
pigment.fill(mut b, pigment.area(b), part, ink)
let wrong = ui.return_painting(mut u, n, take b, [part])
```

One pixel of a painting is one pixel of the window at every scale; `ui.pixels_of` says how many its place has. The next wait
draws the parts that were named, so the window need not be described again. While the program has the bitmap, nothing of a page
that shows it is drawn. A bitmap is made between the turns, since its memory ends with the region in which it was made; to paint
in it is fine in a turn. `draw.strayed` finds a pixel that changed outside of the parts, for a program's own tests.

`page.hears` after a drawing or a painting gives it the pointer and the keys: `ui.POINTED` says what the pointer did and where in
it, `ui.SCROLLED` how far it was scrolled, and keys come with its path. It is one stop for Tab, with a ring. timber drops none of
it; for a program that does not keep up, the display server puts a newer move in the place of an older one.

`page.folding` is a row that leaves out some of its middle when it is too narrow, such as a path bar: as few things as needed, the
earliest first, and never the last. A button `…` stands in their place, and a press on it is a `ui.MENU` that says which are left
out, so the program can open a menu of them. The description is the same at every width.

`page.pointer` after `page.hears` says which shape the pointer has over that area, such as `page.HAND` over a link. A text field
and the edge of a column have theirs by themselves, and all else has the arrow. A drag keeps the shape of where it began.

`page.bar` is an upright scroll bar for what the program scrolls itself, such as a painting beside it: how long all is, how much
is in sight, and how much lies above that. `ui.SCROLLED_TO` says where the user wants to be, and the thumb goes there when the
program describes its page with that. With everything in sight there is no thumb, but the room stays.

`ui.extent_of` says how large the window is in points, before its page is described: a path bar can leave out its middle by that.

`ui.has_focus` says whether the control at a path has the keyboard. It makes nothing, as `ui.visible`, `ui.pixels_of` and
`ui.extent_of`, so these can be asked anywhere; `ui.focused` makes a new string each time.

`page.icon_button` is a button with an icon instead of its name, which it must have all the same: `Menu` for three lines.
`page.danger` is a button for what cannot be undone. Enter presses it only while it has the keyboard.

## How it works

1. After its data changed, a program describes its whole window again, as plain values. There are no callbacks.
2. The description is laid out and becomes a flat list of marks: this rectangle, this colour; this text, here.
3. The marks are compared with those of the picture on the screen. Where they differ, the window is drawn again. If they do
   not differ, nothing is drawn and nothing is sent.

What is compared is exactly what is drawn, since the painter is given nothing but the marks. There is one exception: what is new in
a painting is what the program says.

## What it promises

- **One theme file**, with the colours for dark and for light, read by one parser. A mistake in it refuses the whole file and
  says where. No other module may name a colour.
- **Text that can be read.** In the default theme every text has a contrast of at least 4.5 on every ground it stands on.
- **Idle means zero.** There is no timer, and the wait has no time limit. A row counts the wake-ups.
- **The same description at every scale.** Lengths are in points and are turned into pixels once.
- **Every control has a name and a key.** A description without them is refused.
- **Tests first.** A row is committed failing before the code that turns it green, and planted faults show that the rows can
  fail.

## Layout

| Path | What |
|---|---|
| `theme/` | the theme file, its parser, the names of colours and measures, and which file has the letters of a font |
| `icons/` | from an icon's name to its file. `icons/set/` holds the pictures, and `names.txt` there says which there are |
| `page/` | what a program says about its window |
| `letters/` | widths, cutting, lines and the letters: from a font file with [glyph](https://github.com/wolffe-lang/glyph), or the 8x16 font of [pigment](https://github.com/wolffe-lang/pigment) if there is none |
| `lay/` | from the description to places in pixels |
| `marks/` | from places to marks, and what differs between two lists of them |
| `draw/` | from marks to pixels, through pigment |
| `command/` | what a program can do, said once: the label, the shortcut and whether it can be done now |
| `hands/` | what the pointer and the keyboard do to controls, and how far each list is scrolled |
| `menu/` | what a program says about a menu, and what the pointer and the keys do to an open one |
| `pick/` | which rows of a list are selected, for the program to keep |
| `edit/` | the text of a field, its caret and what can be undone, for the program to keep; and the text of a field that does not show it |
| `ui/` | the window: what the display server says, two shared pictures, and when one is sent |
| `unicode/` | character tables, copied from [yew](https://github.com/wolffe-lang/yew) |
| `horizon/` | the generated client of the display protocol and its socket, copied |

## Working on it

```sh
python3 -I tools/fetch-toolchain     # the pinned wolf and lupin, into .wolf-bin/
python3 -I tools/fetch-libraries     # pigment, which draws, and glyph, which reads fonts, at the commits in pins/
python3 -I tools/check-source        # licences, copied files, which module may use which, formatting
python3 -I tools/check-rows          # every row, on every engine that can run it
python3 -I tools/build-server        # the display server without a screen, for the rows of the window:
python3 -I tools/check-rows --family window --server .work/server/horizon-headless
python3 -I tools/check-plants        # each planted fault turns exactly its own rows red
python3 -I tools/draw-goldens --look DIR    # the expected pictures, enlarged, to look at
```

Python 3.11 or later. [CONTRIBUTING.md](CONTRIBUTING.md) has the rules, among them which sources may be read.

## Licence

GPL-3.0-or-later, with the wolf Training Data Permission
([LICENSE](LICENSE), [LICENSE-TRAINING-DATA](LICENSE-TRAINING-DATA)). [notices/](notices/README.md) lists what others made, and
the notices that must travel with timber.
