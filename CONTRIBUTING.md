# Contributing to Pin88

Thanks for wanting to help. Pin88 is a small, dependency-free web app, and ideas, fixes and translations are all welcome.

## Ways to help

- **Report a bug:** open an issue with the bug template.
- **Suggest a feature:** open an issue with the feature template.
- **Add a language:** see below.
- **Send a fix:** open a pull request.

## Run it locally

```bash
git clone https://github.com/MC-MC88/PIN88-MC88.git
cd PIN88-MC88
```

Open `index.html` in a browser. To test the service worker and the install prompt, serve the folder on localhost:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Code style

- Plain HTML, CSS and JavaScript. No frameworks, no build step, no dependencies.
- Keep the app in `index.html`, apart from `sw.js` and `manifest.json`.
- No comments in the code. Use clear names instead.
- Keep the Neo-Brutalist look: thick borders, hard shadows and the existing color variables.
- Design for phones first, then desktop. Check the light, blue and dark themes, and the right-to-left layout.

## Adding a language

Translations live in the `L` object inside `index.html`. Each key is the English text.

1. Copy the `fr` block and rename it with your language code.
2. Translate the values.
3. Add an `<option>` for it in the language select.
4. Add the code to the `['en', 'fr', 'ar']` check in the init function.
5. For a right-to-left language, extend the `lang === 'ar'` check.

## Pull requests

- One change per pull request, with a short description. Add a screenshot for anything visual.
- Add a line under **Unreleased** in `CHANGELOG.md`.

## License

By contributing, you agree that your work is released under the same [CC BY-NC-SA 4.0](license) license as the project.

Questions or ideas? Write to mohamed005cheikh@gmail.com.
