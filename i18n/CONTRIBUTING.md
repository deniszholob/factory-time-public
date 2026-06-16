# Community Translations for [Factory Time Game](https://factorygame.com)

This repository serves as the source of truth for localizing the factory time game and its built in scenarios.

## What to Translate
- Main Game: All of the game menus, and containers, tooltips, modals, etc...
  - game-shell
- Specific Scenarios: Official full game scenario, includes specifics: Items, Recipes, Technologies, Bonuses, etc...
  - factory-time
  - factory-time-demo

## Translation

When translating:

- Find and click "edit" the `<language>.json` that you want to update.
  - Advanced users can clone the repo to submit a PR
- DO NOT change keys, only translation values!
- You MUST keep the same order and spacing as the `en.json`.
- Modify the `<language>.json`
- Commit your change and make a PR.
- The main game will then bundle translations in an update
- **!IMPORTANT!** When translating sentences that contain colored/highlightable tokens (Factory, Recipe, Item, Bonus, Technology, Speed, Yield, Drain, etc...) make sure tokens exist for the translation. Also vise versa, do not unintentionally use the reserved token words.

Example:
`en.json`

```json
{
  "game.greetings": "Hello World!"
}
```

`es.json`

```json
{
  "game.greetings": "Hola Mundo!"
}
```

## Credit

Give your self credit (optional) which will be displayed in game!
Add your name to the "translators" array under the language you helped translate
Example:

```json
    {
      "translators": [ "C3PO", "Bob","aliceinwondeland.example.com", ], // <== Add your name here. Urls are ok but they will NOT be hyperlinked for security reasons
      "code": "en",
      "countryCode": "US",
      "flag": "🇺🇸",
      "displayName": "English"
    },
```

# Technical Info

- The Internalization tool being used is: https://ngx-translate.org/
- Translation file format: https://ngx-translate.org/getting-started/translation-files/#translation-file-formats
