# Repository Guidelines

## Project Structure & Module Organization
This repository is a documentation/wiki project for KoboldUiFramework. Content is organized by language and media:
- `Home.md` is the top-level landing page.
- `en/` contains English pages (e.g., `en/index.md`, `en/start-guide.md`).
- `ru/` contains Russian pages (e.g., `ru/index.md`, `ru/start-guide.md`).
- `Images/` stores shared assets, with topic subfolders like `Images/StartGuide/`.

## Build, Test, and Development Commands
There is no build system or automated test suite in this repository. Typical work involves editing Markdown and updating images.
- Preview pages by opening the Markdown files locally in a viewer or by checking the rendered view in your Git hosting UI.
- Keep image paths relative (e.g., `Images/StartGuide/start_guide_1.gif`).

## Coding Style & Naming Conventions
- Markdown only; keep headings clear and consistent (`#`, `##`, `###`).
- File names should remain lowercase with hyphens (e.g., `start-guide.md`).
- Keep language files in their respective folders (`en/` and `ru/`); avoid mixing languages in a single file.
- Use short paragraphs and lists for readability; include blank lines between sections.

## Testing Guidelines
No formal tests or coverage requirements exist. Validate changes by:
- Rendering the Markdown to confirm layout and links.
- Verifying images load correctly from relative paths.

## Commit & Pull Request Guidelines
The Git history currently contains a single commit (“Initial Home page”), so no established convention exists. Use clear, imperative commit messages such as:
- `Add English start guide`
- `Update Russian index images`

Pull requests should include:
- A brief summary of changes.
- Links to related issues (if any).
- Screenshots or GIFs when updating or adding images.

## Documentation & Localization Tips
When updating content, try to keep `en/` and `ru/` pages aligned in structure. If you update one language, note whether the translation still needs updates in the PR description.
