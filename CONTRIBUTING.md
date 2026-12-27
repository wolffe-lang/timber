# Contributing

## Sources

timber is written from its own design and from public standards. **Do not read the source of another toolkit, windowing
system, or graphics or font library**, whatever its licence, while working on this one. The organization's own repositories
may be read. [docs/SOURCES.md](docs/SOURCES.md) lists what was used; add to it when you use something new.

## Tests come first

1. Write the row. Run it and see it fail, for the reason you expect.
2. Commit it failing. Then make it pass, in another commit.

`tests/rows.txt` names every row, and `tools/check-rows` holds that each one runs. A test that has never failed proves
nothing, so every kind of mistake we guard against also has a planted fault in `tests/plants.toml`, and `tools/check-plants`
demands that it turns exactly the rows it names red.

What a row expects is worked out by hand or from a document, never copied from what timber printed. The pictures of
`tests/scenes` are drawn by `tools/draw-goldens`, a Python program that reads a description written by hand and uses no part
of timber. A commit that changes a stored picture changes nothing else, and says why the pixels should change.

## The code

- Modules depend on each other in one direction only; `tools/check-source` has the list and holds it.
- Only `draw/` and `letters/` draw. Only `theme/` knows a colour. Only `theme/` and `icons/` read files, and only when asked.
- `marks/` holds everything that is seen. If something is to look different, a mark must be different.
- `ui/` is the only module that talks to the display server, and it does so through the client in `horizon/`. It never reads
  or writes the protocol's bytes itself.
- `unicode/` is copied from [yew](https://github.com/wolffe-lang/yew) and `horizon/` from
  [horizon](https://github.com/wolffe-lang/horizon). Change them there.
- Our own files contain no `unsafe`, no `extern` and no `import c`.

## Style

`wolf fmt` decides the layout. Commits are small, imperative and one line. Text here is public: plain words, no private
names.
