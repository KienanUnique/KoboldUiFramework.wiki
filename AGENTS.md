# Repository Guidelines

## Project Structure & Module Organization
This repository is the KoboldUiFramework wiki. Content is organized by language and topic:
- `Documentation-EN.md` and `Documentation-RU.md` are the main documentation pages.
- `Start-Guide-EN.md` and `Start-Guide-RU.md` are the starter guides.
- `migrations/` contains version-specific migration guides.
- `Images/` stores shared assets, including `Images/StartGuide/`.

## Build, Test, and Development Commands
There is no build system or automated test suite in this repository. Typical work involves editing Markdown and updating images.
- Preview pages by opening the Markdown files locally in a viewer or by checking the rendered view in your Git hosting UI.
- Keep image paths relative (e.g., `Images/StartGuide/start_guide_1.gif`).

## Coding Style & Naming Conventions
- Markdown only; keep headings clear and consistent (`#`, `##`, `###`).
- Preserve the existing wiki page names and keep English and Russian pages aligned.
- Use short paragraphs and lists for readability; include blank lines between sections.

## Testing Guidelines
No formal tests or coverage requirements exist. Validate changes by:
- Rendering the Markdown to confirm layout and links.
- Verifying images load correctly from relative paths.

## Commit & Pull Request Guidelines
Use clear, imperative commit messages such as:
- `Add English start guide`
- `Update Russian index images`

Pull requests should include:
- A brief summary of changes.
- Links to related issues (if any).
- Screenshots or GIFs when updating or adding images.

## Documentation & Localization Tips
When updating content, try to keep `en/` and `ru/` pages aligned in structure. If you update one language, note whether the translation still needs updates in the PR description.
