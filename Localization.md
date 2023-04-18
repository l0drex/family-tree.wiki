# Adding translations

If you want to add translations to a language you know well, you should do the following:

0. Look at the [issues](https://github.com/l0drex/family-tree/issues?q=is%3Aopen+is%3Aissue+label%3Alocalization) and [pull requests](https://github.com/l0drex/family-tree/pulls?q=is%3Aopen+is%3Apr+label%3Alocalization) if someone already works on translations for the language. Also take a look at the [README](https://github.com/l0drex/family-tree#about), there is a list of languages which already have translations.
1. Fork this repo
2. Make sure you set your browser to the language for which you want to add translations.
3. Get the two-letter code for your language, for example, from [Wikipedia](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).
4. Copy one of the json files in src/locales and rename it to your two-letter code. You can also add a flag to the README.
5. Translate all values in the json file. You can run the page from the console with `npm run start`.
6. Make sure you have no warnings or errors on localization in your console or on the page.
7. Finally, you can create a pull request! :tada:
