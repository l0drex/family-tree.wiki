# Adding translations

If you want to add translations to a language you know well, you should do the following:

0. Look at the [issues](https://github.com/l0drex/family-tree/issues?q=is%3Aopen+is%3Aissue+label%3Alocalization) and [pull requests](https://github.com/l0drex/family-tree/pulls?q=is%3Aopen+is%3Apr+label%3Alocalization) if someone already works on translations for the language. Also take a look at the [README](https://github.com/l0drex/family-tree#about), there is a list of languages which already have translations.
1. Fork this repo
2. Make sure you set your browser to the language for which you want to add translations.
3. Get the two-letter code for your language, for example, from [Wikipedia](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).
4. Add the language code to the `supportedLanguages` list in `main.js`. You can also add a flag to the README.
5. Now you are ready to add the translations:
   1. Add translations to the HTML files. Copy the lines with a `lang` attribute and add your translation into the tag. Here is an example where a German translation was added:
        ```html
        <h2 lang="en">⚠️ Warning!</h2>
        <h2 lang="de">⚠️ Achtung!</h2>
        ```
   5. Add translations to the JavaScript files. Search for usages of the `translationToString(...)` function and add a new property with the two-letter shortcut for your language name and the translation string as the value. Here is an example for the page title, again with a German translation:
        ```js
        document.title = translationToString({
          en: "Family tree",
          de: "Stammbaum"
        });
        ```
6. Make sure you have no warnings or errors on localization in your console or on the page. Be warned that missing translations in the HTML file can't be detected.
7. Finally, you can create a pull request! :tada:


# How the translation works in details

1. The CSS file only shows tags which have the attribute `lang` set to English
2. In the JavaScript, the ISO 639-1 language code of the currently used language is saved in `browserLang`.
3. `localize(browserLang)` gets called. This function overrides the work of the CSS files to show the correct language and then translates the page title. If the language is not supported, aka the language code is not in the `supportedLanguages` list, the page will be localized to English.
4. If new text has to be added after the page loaded, it is added with `translationToString()`. This function takes an object as argument, which contains a different string value for each language-code key. English must be present, since it is the default language. If the currently used language is not present, it falls back to english.