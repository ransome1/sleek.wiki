# Translate sleek into a missing language or rework existing languages
## Adding a new language
Let's assume you want to contribute a new language. A good way to do so is
- Fork sleek on Github
- Checkout the current master branch
- Copy the contents of the English translation file: `src/locales/en/translation.json`
- Create a new folder in `src/locales/` and name it according to the language's abbreviation. For German it would be `de`.
- Within this folder create a `translation.json` file and paste the content copied in the 3rd step
- Do the translations and save the file
- Append the language abbreviation to the `supportedLngs` array: `src/configs/i18next.config.js`
- Append the language to the `friendlyLanguageName` object: `src/js/content.mjs`
- Create a pull request

## Reworking an existing language
- Fork sleek on Github
- Checkout the current master branch
- Start working in your language's translation file: `src/locales/${LANGUAGE YOU WANT TO IMPROVE}/translation.json`
- Create a pull request