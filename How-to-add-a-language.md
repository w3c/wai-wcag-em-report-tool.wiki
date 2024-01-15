Interested in adding a new language to the WCAG-EM Report Tool? These are the steps to follow.

## Getting started

- Indicate you'd like to translate, by opening an [issue for translation](https://github.com/w3c/wai-translations/issues/new?assignees=&labels=initial-translation%2C+triage&projects=&template=translate-a-wai-resource.md&title=%5BLanguage%5D+%5BResource+Name%5D).
- Fork this repository (See [Fork a repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo)) and download the files to your file system
- Create a new branch for your translations

## Add translations 

### Add language to the list of translations

Add a language code (`lang`) and name (`title`) in [`src/locales/index.json`](https://github.com/w3c/wai-wcag-em-report-tool/blob/main/src/locales/index.json).

Example: 

```
{
  "lang": "de",
  "title": "Deutsch"
}
```

This tells the application this translation exists.

If some terms are left untranslated (for example, if the WCAG 2.2 success criteria are not translated yet), add `"status": "draft"`

### Add UI translations

#### Getting started

Copy the `en` folder in `src/locales` and rename it to the language code you've just added, for instance `de`.

If you want to see the translations in action, you can start a local server. This is how: in a console, run `npm install` to install dependencies (this requires [NodeJS](https://nodejs.org/en/)) to be installed). Then, run `npm run dev` to start a server that serves your local version of the WCAG-EM Report Tool.

#### Translate all content in the JSON files to the new language, except for `WCAG.json`.

These files have keys and values. Only the values should be translated. The keys are in capitals. 

Example: 

```
"ASSERTION_RESULT_DESCRIPTION_LABEL": "Observations"
```

In the above example, you would translate “Observations”, not “ASSERTION_RESULT_DESCRIPTION_LABEL”.

### Add WCAG translations

You will need to add translations for WCAG 2.0, WCAG 2.1 and WCAG 2.2.

If an [_Authorized_ WCAG Translation](https://www.w3.org/WAI/standards-guidelines/wcag/translations/) already exists for the new langage, please match the translation of any words and phrases that are in that WCAG translation.

## Open your PR

If you have done all the changes, add the files to git (see [git add](https://github.com/git-guides/git-add)), then commit them (see [git commit](https://github.com/git-guides/git-commit)) and push them (see [git push](https://github.com/git-guides/git-push)). Make sure to push to your fork.

Then, [open a pull request from your fork](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) to this repository. 