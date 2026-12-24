# NLP Study Course

A study course on NLP and coaching, set out as a static website: 48 chapters, practice tasks, a glossary, a quick-revision sheet and a PDF library. No build step and nothing to install.

## Run it on your computer

The pages load their content with `fetch`, so the site needs to be served, not double-clicked. From this folder, run:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Put it on GitHub Pages

1. Upload the contents of this folder to a GitHub repository. Put the files at the top level of the repository, not inside a subfolder.
2. Go to **Settings → Pages → Build and deployment** and choose **Deploy from a branch**.
3. Pick the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

The `.nojekyll` file tells GitHub Pages to serve every file as it is. Keep it.

**File sizes.** The largest file is about 10 MB, which is below GitHub's 25 MB limit for uploads in the browser and its 100 MB limit for files in a repository.

## Folder layout

| Path | What it holds |
|---|---|
| `index.html` | The page shell |
| `assets/style.css` | Brand styling (IRA X LAB visuals) |
| `assets/app.js` | Menu, search, progress tracking and page loading |
| `content/manifest.json` | The menu: sections and their pages, in order |
| `content/course/` | One Markdown file per chapter, plus the glossary, the task checklist and the revision sheet |
| `content/pdfs/library.md` | The PDF Library page |
| `content/my-notes/` | A template and a how-to for adding your own notes |
| `pdfs/` | The PDF files that the library links to |

## Add or edit content

- **Edit a chapter:** open its file in `content/course/` and change the text. It's Markdown, with some HTML for the boxes and tasks.
- **Add a page:** create a new `.md` file, then add an entry for it to `content/manifest.json` under the right section, with an `id`, a `title` and a `file` path.
- There's a step-by-step guide in `content/my-notes/how-to-add-notes.md`.

The "studied" marks and task ticks are saved in each visitor's own browser. Nothing is sent anywhere.
