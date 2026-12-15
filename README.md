# Flashcards

A clean, minimal flashcard study site, a lightweight take on Quizlet. It's one self-contained `index.html` with no build step, no framework and no server.

**Live site:** https://ninjacad.github.io/flashcards/

## Features

- **Flip cards** with a 3D flip. True/False answers show large, colored True or False text, plus a short explanation of why. False answers also show the corrected "true version" of the statement.
- **Track progress.** Mark each card *Know it* (green ✓) or *Still learning* (blue ↻). A progress bar and counts show how far along you are, and *Restart* clears the marks.
- **Study modes:** shuffle, show the answer first, or study only the cards you're still learning.
- **Folders and sets.** Pick a folder and a set from the top bar. Make new folders, move a set into a folder, and reorder sets and folders with the ▲ ▼ buttons in each menu. The trash button on a row deletes that set or folder after you confirm.
- **Make sets easily.** A new set needs only a name. Add cards one at a time with the term and definition boxes under the card list, or paste lines written as `term - definition` (tab-separated Quizlet exports work too).
- **Edit in place.** Click any term or definition in the "All terms" list to change it, Cards are numbered, and you can reorder them with the ▲ ▼ buttons or by dragging the number.
- **Delete things.** The trash button on a card deletes it, with an Undo button in the message that appears. Sets and folders are deleted with the trash button on their row in the menus, after you confirm. Its sets aren't deleted; they move to *No folder*.
- **Course files.** A second tab links to course materials (syllabus, lecture slides, test solutions and textbook) stored in Google Drive. All files live in one private Google Drive folder, so only the owner can open them.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space / ↑ / ↓ | Flip the card |
| ← / → | Previous / next card |
| 1 | Still learning |
| 2 | Know it |
| S | Shuffle |
| D | Show answer first |
| R | Restart |

## Included sets

The **Linear Algebra** folder holds:

- **Definitions & Theorems Handout:** 63 terms and theorems from the course handout
- **True/False Questions:** 24 true/false questions with explanations
- **Extra Set:** 11 more definitions

## How it saves

Everything you do is saved in your browser's `localStorage`: known marks, edits, card order, your own sets and folders. Nothing is sent to a server. Your progress stays on the device and browser you use, and clearing site data resets it.

## Run it locally

Open `index.html` in any modern browser. To serve it locally, run:

```sh
python3 -m http.server
```

Then open http://localhost:8000.

## Deploying

The site is served by GitHub Pages from the root of the `main` branch. Pushing a change to `index.html` updates the live site within a minute or two.
