# [Recipes](https://cupprum.github.io/recipes/)

[![Recipes deployment](https://github.com/Cupprum/recipes/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/Cupprum/recipes/actions/workflows/deploy.yml)

Simple website fetching recipes stored as markdown from this repo.

Uses only [HTML](https://html.spec.whatwg.org/multipage/), [CSS](https://www.w3.org/Style/CSS/Overview.en.html,), [Vanila Javascript](https://tc39.es/ecma262/) and is deployed to [Github pages](https://docs.github.com/en/pages).

[Link to recipes website](https://cupprum.github.io/recipes/)

## Testing

```
// Installation
cd tests
npm install playwright
npx playwright install chromium
// Execution
node test.js
```

## Adding recipes

Open an [issue](https://github.com/Cupprum/recipes/issues) titled with the recipe name in lowercase kebab-case, for example `pizza-margherita`. Put the recipe text and/or attach a photo in the issue description. Opening the issue starts a workflow which formats the text into `recipes/pizza-margherita.md` and/or saves the photo as `photos/pizza-margherita.jpeg`, then opens a pull request that closes the issue when merged.