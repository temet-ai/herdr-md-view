# Changelog

What changed in each md-view release, for people who use it. Every release has a
section here before it is tagged; the release workflow publishes that section as the
release's notes and refuses a tag without one.

Sections use these headings, leaving out any with nothing in them: **New**,
**Changed**, **Fixed**, **Security**, **Upgrading** (anything to do by hand).

## Unreleased

**New**

- **Send a selection.** Select text on the rendered page and the send arrow (or the note) quotes just that text, with the file and the line of its block.
- **Open.** A folder button in the header and *Open Markdown* in the command palette show the system's file picker and open the file you choose, with no terminal path to click.
- **Copy file.** Puts the file itself on the clipboard, to paste into a folder, a chat or an upload. `Y` does the same.
- **Drag the file name** into a Herdr terminal to put its path there.

**Changed**

- The header is one row of icons with tooltips, coloured by what they do. `p` copies the path.
- Uses less CPU. It no longer re-reads its settings file every 3 seconds: it checks every 20 seconds while Herdr is the active window, and once when you come back to it. Changes made in Settings still apply at once.

**Fixed**

- `plan.md:5-12`, `plan.md#L5` and `plan.md#L5-L12` open at the first line, using the line Herdr parses.
- Going back to View from Edit hands the keyboard back, so the single-letter keys (`j`, `k`, `y`, `/`) work on the page again.
- Large files with long lists redraw faster: each list item's text is read once when the file is parsed, not on every redraw.
- Live reload no longer piles up folder watches as you switch files or close the panel.
- Live reload still works in a folder too large to watch: it falls back to checking the file every 3 seconds while Herdr is active.
- Only the file that changed is re-read. An image rewritten on disk shows its new version, and one that appears after the document was opened no longer stays broken.
- A picture whose name has a bare `%`, such as `50%.png`, no longer stops live reload.

## 0.2.0 (2026-11-24)

**New**

- **Send with a note.** The ✎ beside a hovered block opens a box: Enter sends the quote and your note to the terminal together.
- **Reviews.** "Add to review" collects notes on several blocks; "Send review" sends them as one message, in file order.
- **Tick task boxes.** Clicking a `- [ ]` box ticks it in the file. The header counts them, such as `3 of 7 done`.
- **Front matter as a table** of its keys and values, instead of raw text.
- **Links to headings and lines.** `#heading` scrolls to that heading in the file, `other.md#heading` opens the file there, and `#L42` or `other.md:42` go to a line.
- **Back and forward return to the spot you left.** Jumps to a heading in the same file and outline clicks count too. The mouse's back and forward buttons, Backspace and Shift+Backspace, and Cmd+[ and Cmd+] work alongside Alt+Left and Alt+Right.
- **Reference and wiki links.** `[text][name]`, `[name][]` and `[name]` links with a definition in the file, and `[[page]]`, `[[page|text]]` and `[[page#heading]]`, are followed like any other link.

## 0.1.0 (2026-11-24)

The first release.

**New**

- **Ctrl-click a markdown path to open it beside the terminal.** `.md` and `.markdown` paths, `~/` and `./` paths, `file://` and OSC 8 links, and `path.md:42`, which opens at line 42. Later clicks in the same tab show the new file in the same panel. Settings can open files below, in a new tab or in a background tab.
- **View, Edit and Split.** Edits save 800 ms after you stop typing, or with Ctrl+S. If another program changes the file while you edit, a banner asks whether to reload or keep yours.
- **Send to the terminal.** The arrow beside a block or list item pastes `path:lines` and the lines as a `>` quote into the terminal you clicked from, without Enter.
- **Copy as markdown.** Ctrl+C on the rendered page copies the markdown behind the selection. The header's copy button (or `y`) copies the file, and the icon beside a hovered block copies that block.
- **Reading aids.** Outline, find, back and forward between linked files, changed blocks marked after another program rewrites the file, a list of markdown files the terminal mentioned, and keys for all of them.
- **What it renders.** GitHub callouts, highlighted code, tables, bar and line charts, images, footnotes and front matter, plus Mermaid diagrams and display maths with the optional renderers.
- **Settings page** in the panel, saved to `~/.config/herdr-app/md-view.json`.
