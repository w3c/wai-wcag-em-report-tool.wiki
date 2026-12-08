## Context

The [v4.1.0](https://github.com/w3c/wai-wcag-em-report-tool/releases/tag/4.1.0) release updated the WCAG-EM Report Tool to use the terminology in WCAG-EM 2.0.

The [v4.1.3](https://github.com/w3c/wai-wcag-em-report-tool/releases/tag/4.1.3) release made the following text translatable:
- "Web Content Accessibility Guidelines (WCAG) Overview"
- "How to Meet WCAG Quick Reference"
- "WCAG Evaluation Methodology (WCAG-EM) Overview"
- "Dismiss"

Follow the instructions below to update translations accordingly.

## Instructions

1. Before starting a translation, read the information under [Additional information](https://www.w3.org/WAI/about/translating/#additional-information) on the Translate WAI Resources page. Verify that you are willing to contribute under these policies.

2. Declare your intent to update the translation, by opening an [issue in the wai-translations repository](https://github.com/w3c/wai-translations/issues/new?assignees=&labels=translation-update%2C+triage&projects=&template=translate-a-wai-resource.md&title=%5BLanguage%5D+WCAG+EM+Report+Tool)
    - If you created the initial translation, you can then start updating the translation. 
    - Otherwise, wait for feedback from the WAI Team.

3. In your fork, sync the `main` branch to get the latest updates. See [Syncing a fork — GitHub](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/syncing-a-fork).

4. In your fork, create a new branch from `main`.

5. Check what values were updated in [PR #302](https://github.com/w3c/wai-wcag-em-report-tool/pull/302/changes) for v4.1.0. In the `src/locales/<your_locale>` folder of the branch created at step 4, update the following files accordingly:
    - `PAGES/AUDIT.json`
    - `PAGES/EXPLORE.json`
    - `PAGES/REPORT.json`
    - `PAGES/SAMPLE.json`
    - `PAGES/SCOPE.json`
    - `PAGES/START.json`\
      **Note:** Do not directly translate the `WELCOME_MESSAGE` content added by v4.1.0. Copy-paste the value from `/en/PAGES/START.json`, then translate this version.
    - `PAGES/SUMMARY.json`
    - `UI/COMMON.json`
    - `UI/NAV.json`
    - `UI/REPORT.json`
  
6. In `UI/REPORT.json`, translate the `WCAG_OVERVIEW`, `HOW_TO_MEET`, and `WCAG_EM_OVERVIEW` values (added by [#332](https://github.com/w3c/wai-wcag-em-report-tool/pull/332/) for v4.1.3).

7. In `UI/COMMON.json`, translate the `DISMISS` value (added by [#332](https://github.com/w3c/wai-wcag-em-report-tool/pull/332/) for v4.1.3).

8. Open a pull request to merge your fork branch into the `main` branch of this repository.

If you need help, contact us at <group-wai-translations@w3.org>.