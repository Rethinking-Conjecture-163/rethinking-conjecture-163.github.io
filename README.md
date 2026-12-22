# Rethinking Conjecture 163

[Read the article](https://rethinking-conjecture-163.github.io/) · [Edit the text](https://rethinking-conjecture-163.github.io/?edit)

**Does YgiC modify YgiB?** An interactive review of the evidence for [Claude Conjecture #163](https://conjectures.claude.com/genome-gazing/163).

## Update the article

1. Open [edit mode](https://rethinking-conjecture-163.github.io/?edit), select a passage and type. Drafts stay in this browser.
2. Use **Preview** to read your changes and **Review** to compare them with the published text. Resolve any conflicts.
3. Choose **Copy & open GitHub**. In the GitHub file editor, select the entire contents of `content.json` and paste the copied text.
4. Check the diff and commit to `main` to publish. This requires write access. Give GitHub Pages a few minutes to update.

## Run locally

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and visit [localhost](http://127.0.0.1:8000/).

GitHub Pages serves the root of `main` directly. The article, styles and interactive figures live in `index.html`. The file `content.json` holds text overrides, so an empty object uses the original article. Keep the two OFL files with the bundled Newsreader and DM Sans fonts.
