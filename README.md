# Smart Recipe Finder

A browser-based recipe search application built with HTML, CSS and JavaScript. It calls TheMealDB and displays the first matching recipe.

## Features

- Search by recipe name.
- View the recipe image, category, cuisine area and cooking instructions.
- Open the recipe's YouTube video link.
- Show a message for an empty search or no matching recipe.
- Adapt the recipe layout for smaller screens.

## Run locally

```bash
git clone https://github.com/sangeethareddy9/smart-recipe-finder-js.git
cd smart-recipe-finder-js
```

Open `index.html` in your browser. No package installation or build step is required. An internet connection is needed for recipe data and images.

Try searching for `Arrabiata`, then select **Search**.

## Implementation

All markup, styles and JavaScript are in [index.html](index.html). The app uses `fetch`, `async/await`, JSON parsing and DOM updates.

API request: `https://www.themealdb.com/api/json/v1/1/search.php?s=<recipe>`

## Current scope

The app displays one result per search. Multiple-result browsing, loading indicators and network-error handling are possible next improvements.

## Author

[Sangeetha Chirla](https://github.com/sangeethareddy9)
