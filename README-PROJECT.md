# Rick and Morty Character Log

## Overview

Rickipedia is a responsive single-page browser for the Rick and Morty API. It displays character cards in a grid, supports searching by character name, and paginates API results with previous and next controls.

The project is built with plain HTML, CSS, and JavaScript. It does not use a framework or bundler. Browser-native ES modules, DOM APIs, `fetch`, `FormData`, and CSS imports provide the complete implementation.

## Features

- Fetches 20-character pages from the Rick and Morty API.
- Renders character information as dynamically generated card elements.
- Searches characters by name.
- Shows the current page and total available page count.
- Disables pagination controls at the first or last page.
- Prevents pagination requests while a fetch is in progress.
- Handles missing search results with a "No characters found." state.
- Uses a dark, responsive interface with status-specific colors.
- Includes locally hosted Inter, Space Grotesk, and JetBrains Mono font files.

## Technology

- HTML5
- Modern CSS, including Grid, custom properties, nested viewport behavior, transitions, and responsive media queries
- Native JavaScript ES modules
- Rick and Morty REST API
- npm scripts
- live-server for local development
- ESLint and Jest dependencies for linting and testing

## Running the Project

### Requirements

- Node.js and npm
- A modern browser
- An internet connection, because character data is fetched from the external API

### Installation

```bash
npm install
```

### Local Development

```bash
npm start
```

This runs live-server on port 3000. Open <http://localhost:3000>.

The repository can also be opened through the VS Code Live Preview extension.

### Linting

```bash
npm run lint
```

The script runs the latest ESLint package across the repository.

### Tests

```bash
npm test
```

The test script starts Jest in watch mode with Node VM modules enabled.

No project test files are currently included.

## Application Structure

```text
.
|-- index.html
|-- index.js
|-- styles.css
|-- fonts.css
|-- package.json
|-- assets/
|   `-- magnifying-glass.png
|-- components/
|   |-- CharacterCard/
|   |-- NavButton/
|   |-- NavPagination/
|   `-- SearchBar/
|-- favicons/
|-- fonts/
`-- README.md
```

### Root Files

- `index.html` provides the document shell and mounts search, card, and navigation containers.
- `index.js` owns application state, API fetching, search handling, pagination, and component mounting.
- `styles.css` defines global styles, theme variables, layout, and responsive breakpoints.
- `fonts.css` declares locally hosted WOFF2 font faces.
- `package.json` declares ES-module behavior and npm development scripts.

## State and Data Flow

The application keeps the following state in `index.js`:

| State | Initial value | Purpose |
| --- | --- | --- |
| `currentPage` | `1` | Page requested from the API |
| `maxPage` | `1` | Highest page available for the current query |
| `searchQuery` | `""` | Character name entered in the search field |
| `isLoading` | `false` | Prevents repeated pagination requests while loading |

The initial page load calls `fetchCharacters(1)`.

1. A search or pagination action updates application state.
2. `fetchCharacters(page)` disables both pagination buttons and starts the request.
3. The app fetches a page with the current page number and name filter.
4. Successful data clears the card container and renders one card per result.
5. The API's `info.pages` value updates `maxPage`.
6. The pagination label updates to `currentPage/maxPage`.
7. The loading state ends and the appropriate next/previous button is re-enabled.

## API Integration

Character data is retrieved from:

```text
https://rickandmortyapi.com/api/character
```

The request is constructed as:

```text
https://rickandmortyapi.com/api/character?page=<page>&name=<searchQuery>
```

The request is encoded directly in the URL string. An empty name filter is ignored by the API.

Successful API data has this relevant shape:

```js
{
  info: {
    pages: 42
  },
  results: [
    {
      name: "Rick Sanchez",
      status: "Alive",
      type: "",
      image: "https://...",
      episode: [/* episode URLs */]
    }
  ]
}
```

The app displays the result count of the `episode` array as the character's "Occurrences" value.

If the API returns a non-successful response, the app sets `maxPage` to `1`, displays `0/0`, and replaces the card list with `No characters found.` Network exceptions are logged to the browser console.

## Components

### CharacterCard

`components/CharacterCard/CharacterCard.js` exports `createCharacterCard(character)`.

It creates an `<li class="card">` containing:

- Character portrait
- Character name
- Status
- Type
- Number of episode occurrences

Status text receives a `status--alive`, `status--dead`, or `status--unknown` class through CSS. The character card CSS also provides image zoom, hover elevation, and status styling.

### SearchBar

`components/SearchBar/SearchBar.js` exports `createSearchBar(query, page, onSubmit)`.

It creates a form with a text input and magnifying-glass submit button. The `page` argument is not currently used when creating the form, while `query` initializes the input value.

In `index.js`, submitting the form:

- Prevents the browser's normal form navigation
- Reads the `query` field with `FormData`
- Assigns it to `searchQuery`
- Resets `currentPage` to `1`
- Fetches the matching first page

### NavButton

`components/NavButton/NavButton.js` exports `createButton(name, text, onClick)`.

The app creates separate previous and next buttons with attached click handlers. The handlers call `goToPage(-1)` or `goToPage(1)`.

`goToPage(step)`:

- Returns immediately during loading
- Calculates the requested page
- Ignores values outside `1...maxPage`
- Updates `currentPage`
- Fetches the new page

### NavPagination

`components/NavPagination/NavPagination.js` exports `createNavPagination(page, maxPage)`.

It creates a `<span>` that displays the current and total page values. A successful or no-result fetch updates its text in `index.js`.

## DOM Mount Points

`index.html` contains three mount points:

| Selector | Mount point | Contents |
| --- | --- | --- |
| `[data-js="search-bar-container"]` | Main search area | Search form |
| `[data-js="card-container"]` | Main character list | Generated `<li>` character cards |
| `[data-js="navigation"]` | Bottom navigation | Previous button, pagination label, next button |

All UI components are appended with JavaScript rather than being hardcoded in the HTML.

## Styling

The interface uses the following design system:

- Dark navy and charcoal backgrounds
- Rick-and-Morty-inspired green as the primary accent
- Purple and blue secondary accents
- Inter for general text
- Space Grotesk for headings
- JetBrains Mono for pagination
- Rounded cards and controls
- Green, red, and gray character-status colors

Responsive breakpoints reduce card widths and adjust title, spacing, and navigation sizes at widths of 768 px and 480 px.

Component CSS is imported by `styles.css`, keeping each UI area close to its JavaScript component.

## Accessibility

The interface includes:

- Semantic `<main>`, `<nav>`, `<ul>`, and `<form>` elements
- Character names as image alternative text
- A character-name aria label on the search input
- An aria label on the search submit button
- Visible keyboard focus styling for buttons and inputs
- Disabled states for unavailable pagination actions

## Deployment

The project is suitable for static hosting such as GitHub Pages. Because it uses relative asset and CSS paths and no build step, the repository's files can be served directly.

When deploying to a subdirectory, repository or project page base paths may need to be considered for all relative paths.

## Project Dependencies

Runtime dependencies are not declared beyond browser APIs and the external character API.

Development tools declared in `package.json` include:

- ESLint
- Jest
- ESLint Jest plugins
- Babel Core
- Jest TypeScript types
- live-server

## Current Implementation Notes

- The app sends plain, unencoded search text in the URL template; API name matching works for ordinary names but may benefit from `encodeURIComponent(searchQuery)`.
- Character, image, and API data is inserted through template HTML in `CharacterCard.js`.
- Pagination controls are disabled during loading and at page boundaries.
- The app clears prior cards before rendering successful or empty states.
- Searches reset to page 1.
- Search failures are represented as HTTP non-success responses rather than a separate error UI.
