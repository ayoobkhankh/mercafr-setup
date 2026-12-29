# Mercafr setup files

Mercafr, an accounting app, downloads these files when it needs them, so a country or a language can be corrected without a new version of the app.

- `v1/index.json` lists the countries and languages.
- `v1/in.json`, `v1/us.json` and so on set up a business in a country: its chart of accounts, taxes, document series, financial year and payroll rules.
- `v1/language-de.json` and `v1/language-es.json` hold the app's texts and help guides in that language.

The app reads them from <https://ayoobkhankh.github.io/mercafr-setup/v1/index.json>.

Tax and payroll rates change. They are a starting point, not advice: compare them with your tax authority before you rely on them. Found one that is wrong or out of date? Please open an issue and say where the right one is published.
