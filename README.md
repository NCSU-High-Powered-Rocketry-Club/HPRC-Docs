# HPRC Docs

This repo is for our team related documentation. It uses Zensical. You will need Python with uv to work on this (install uv here: https://docs.astral.sh/uv/getting-started/installation/).

You can view docs online at https://docs.ncsurocketry.org/.

## Getting Started

The docs live under the top-level `docs/` folder and are built using **[Zensical](https://zensical.org/)** and managed through **[uv](https://docs.astral.sh/uv/)**.

### Install the Python dependencies

```bash
uv sync
```

### Spell check pull requests

The **Spelling** GitHub Actions workflow checks spelling automatically when a pull request is opened, reopened, or updated with new commits. No local installation or GitHub Copilot subscription is needed.

1. Make your documentation changes and push them to your pull request branch.
2. Open the pull request's **Checks** tab and select **spelling** to see any errors and suggested corrections.
3. Fix the reported spelling errors and push another commit. The check runs again and passes when no spelling errors remain.

The check scans entire Markdown (`.md`) files changed in the pull request, including `README.md`, so it can report existing mistakes outside the lines you edited. It checks spelling, not sentence grammar, and does not automatically edit files.

If a correctly spelled technical term, name, or acronym is flagged, add it to the `words` list in [`cspell.json`](cspell.json). Keep existing entries and add the new term as a quoted string separated by a comma. Only add legitimate terms; fix actual typos in the document.

#### Check spelling while editing in VS Code

Install the optional [Code Spell Checker extension by Street Side Software](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) to review spelling before pushing a commit:

1. Open VS Code's **Extensions** panel (`Ctrl+Shift+X` on Windows/Linux or `Cmd+Shift+X` on macOS).
2. Search for **Code Spell Checker** (`streetsidesoftware.code-spell-checker`) and select **Install**.
3. Open this repository's root folder in VS Code, so the extension can read the shared `cspell.json` configuration automatically.
4. Open a Markdown file. The extension underlines unrecognized words as you edit.

To review a flagged word, place the cursor on it and press `Ctrl+.` on Windows/Linux or `Cmd+.` on macOS to open **Quick Fix**:

- **Actual typo:** choose the correct spelling from the suggestions, or edit the word yourself.
- **Intentional name or technical term:** choose the option to add the word to the project dictionary. Verify that it updates the `words` list in the repository's `cspell.json`. If the menu does not offer that destination, add the word to that file directly.

You can also review flagged words together in the **Spell Checker** panel:

1. Open **View → Command Palette → Open Spell Checker Issues Panel**.
2. Review the listed spelling issues and select an occurrence to jump to its location in the document.
3. Correct actual typos in the editor using **Quick Fix** or a manual edit.
4. Review the remaining issues as the list updates after your edits.

Save and review the document and dictionary changes, then include both in your commit. Use the project dictionary rather than a personal/global dictionary: personal settings do not reach GitHub Actions or other contributors. Once a term is accepted in `cspell.json`, it is recognized throughout the project.

### Run the docs locally

```bash
uv run zensical serve
```

This launches a local dev server (http://127.0.0.1:8000/) where your changes auto-reload as you edit markdown files.

---

To publish changes to the docs, create a PR and merge it to `main`. When creating a PR, the bot will comment a link to view a preview of the docs with your changes. After merging, the docs will be live at [https://docs.ncsurocketry.org/](https://docs.ncsurocketry.org/).
