# Forkify

Recipe search app built with vanilla JavaScript and an MVC architecture. Search the Forkify API, open a recipe for its ingredients and USDA calories, scale the servings, bookmark it, add it to a weekly meal plan, or send its ingredients to a shopping list.

![Hero](docs/hero.png)

## Links

- Live Demo: https://ahmed-let-front.github.io/Forkify/
- Course Reference: Jonas Schmedtmann's JavaScript course. The app concept and the original UI design come from the course; the architecture, the added features and the styling were rebuilt on top of it.

## Features

- Recipe search with pagination: results are fetched from the Forkify API and shown a page at a time, with the page count between the buttons.
- Recipe details with servings control: changing the number of servings recalculates every ingredient quantity, using a GCD-based fraction converter so you get 3/4 cup instead of 0.75.
- Calorie data from the USDA FoodData Central API, calculated per recipe.
- Bookmarks: saved recipes are serialized to JSON and kept in localStorage, so they survive a reload.
- Custom recipe upload: a form with its own validation, which structures the raw ingredient strings into objects and POSTs them to the API.
- Shopping list: ingredients from any recipe can be pushed into a list that is also persisted in localStorage.
- Weekly meal plan: recipes can be assigned to the next seven days and shown on a weekly calendar.
- Sorting: search results can be ordered by cooking time or by number of ingredients.
- Loading and feedback: skeleton loaders while data arrives, and toast messages for errors and confirmations.
- Accessibility: aria attributes on the interactive controls.
- Documentation: JSDoc annotations on the model and view boundaries.

## Limitations and What I'd Do Next

### Known limitations

- API keys are in the frontend: the Forkify API key and the USDA key are committed in `src/js/config.js` and ship in the bundle. The fix is a small serverless function that holds the keys and proxies the two calls, since a Vite env variable is still bundled into the client.
- No automated tests: there is no unit or integration test suite yet. Vitest is the plan, starting with the servings scaling and the state updates.
- No debounce or abort on search: every submit fires a request, and a slow earlier response can land after a newer one. An AbortController on the search request is the fix.
- Pagination listeners are registered again on every search, so "next" can skip a page after a few searches. Registering them once at startup is the fix.
- A failed USDA request stops the recipe from rendering: the calorie call needs its own try/catch so the recipe still shows without the calorie line.
- Recipe titles from the API are inserted with `innerHTML` and are not escaped.
- The shopping list and the meal plan can produce duplicate ids, so removing an item can remove the wrong one.

### What I'd do next

- Move both API keys behind a serverless function and rotate them.
- Add the test suite, starting with the pure functions.
- Add request cancellation and a debounce on search.
- Split the recipe view further: it is the largest view module, and the markup builders could live next to the handlers that use them.
- Move `convertDecimalToFraction` out of the model into `helpers.js`, so the views stop importing the model.
- Move the meal-plan restore into the model, so the controller stops reading localStorage itself.

## Performance

![Lighthouse](docs/lighthouse.png)

Lighthouse on the deployed build, December 2026: 100 for Performance, Accessibility, Best Practices and SEO.

## Architecture

Three layers: the views own the DOM, the model owns the state and the data, and the controller is the only place that connects them.

| File                                                                                                            | Responsibility                                                                                           |
| --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `src/js/main.js`                                                                                                | Entry: imports the CSS and starts the controller                                                         |
| `src/js/model.js`                                                                                               | State, API calls, recipe parsing, bookmarks, shopping list, meal plan, localStorage sync                 |
| `src/js/controller.js`                                                                                          | The wiring: subscribes to view events, calls the model, tells the views what to render                   |
| `src/js/Views/View.js`                                                                                          | The shared UI object the controller calls directly: spinner, popup, skeleton results, pagination buttons |
| `src/js/Views/` (`searchView`, `recipeView`, `Pagination`, `bookmark`, `addRecipe`, `shoppingList`, `mealPlan`) | One class per area of the screen, each owning its own markup and its own listeners                       |
| `src/js/helpers.js`                                                                                             | The `AJAX` helper and the utilities around it                                                            |
| `src/js/config.js`                                                                                              | API endpoints and keys                                                                                   |

The view does not know what happens when a search is submitted. It exposes a handler such as `addHandlerRenderSearchRes(controlSearchResults)` and calls whatever function it is given, and the controller passes its own function in. That is the whole decoupling: a click in the view becomes a call in the controller, and the view never learns what the call does.

`model.state` is the single source of truth: the query, the results, the page, the open recipe, the bookmarks, the shopping list and the meal plan. Nothing is read back from the DOM to answer a data question.

Two things bend that rule today, and both are in the list below: `recipeView` and `shoppingList` import `convertDecimalToFraction` from the model, because that is where the converter lives, and the controller reads the saved meal plan out of localStorage on init.

![Architecture](docs/flowChartArc.png)

## Logic flow

Every feature follows the same chain: a DOM event, the view handler that fires, the controller function it calls, the model function that changes the state, then the view call that re-renders.

![Logic flow, part 1](docs/flowChartLogic1.png)

![Logic flow, part 2](docs/flowChartLogic2.png)

_Two halves of the same `init()`._

Every function name in these diagrams exists in the repository.

## Project structure

<<<<<<< HEAD
An asynchronous search pipeline that fetches thousands of recipes via REST API. Results are strictly paginated, featuring a clear display of the **number of pages between the pagination buttons** to ensure optimal memory allocation, rendering only a fixed number of DOM nodes at a time to prevent UI thread blocking.

### 2. Advanced Search Filtering & Sorting

- **Sorting Engine:** Built-in ability to **sort search results by duration or number of ingredients**.
- **Robust Ingredient Validation:** Performs strict **ingredient validation in the view, before submitting the form**.
- **Scalable Ingredient Inputs:** Enhanced recipe ingredient input allowing developers and users to **separate into multiple fields and allow more than 6 ingredients**.

### 3. Intelligent Bookmarking System

Users can bookmark recipes. The active state is managed via pass-by-reference mutations in the state array.

- **UI State Reflection & Persistent Selection:** The DOM instantly reflects active bookmarks using precise `aria-attributes` and CSS class toggling without full re-renders. When a recipe is bookmarked, the UI immediately updates to show an explicitly "selected" (filled) bookmark icon.
- **LocalStorage Sync:** The bookmark array is safely serialized to JSON and persisted in `localStorage`. This ensures that all saved recipes, along with their active selected icon states on the UI, remain fully intact and available across page reloads and future sessions.

### 4. Custom Recipe Uploads & Search Integration

A robust form pipeline allowing users to upload their own recipes.

- Features custom data validation and sanitization.
- Automatically structures raw string inputs (quantities, units, descriptions) into structured Object arrays before pushing them to the cloud via POST requests.
- **Seamless Search Integration:** Any custom recipe uploaded by the user is instantly indexed within the application's runtime state. When querying the API for ingredients, the user's personal uploaded recipes will automatically integrate and appear alongside the global search results.

### 5. Shopping List Management

An integrated **shopping list feature with a dedicated button on recipes to add ingredients to a list**, allowing seamless organization of cooking requirements.

### 6. Weekly Meal Planning

A fully fleshed-out **weekly meal planning feature enabling users to assign recipes to the next 7 days and show them on a weekly calendar**.

### 7. USDA Nutritional Data Integration

Fetches and calculates precise **nutrition data on each ingredient from the USDA API (https://fdc.nal.usda.gov/) and calculates total calories of the recipe**.

---

## 🗺️ Visualizing the System Runtime Flow

![Software Architecture Workflow Flowchart](public/forkify-flowchart-part-3.png)

The system map follows a continuous, optimized cycle:

1. **User Event (Search/Upload/Bookmark)** ➡️
2. **Controller Interception (Async API Calls & Data Parsing)** ➡️
3. **State Mutation (Updating the Model)** ➡️
4. **View Rendering (DOM Diffing & UI Updates)** ➡️
5. **Storage Sync (`localStorage` persistence)**.

---

## 🛠️ Tech Stack & Implementation Details

- **Core Language:** JavaScript (ES6+ Strict OOP & MVC Paradigm With JsDocs)
- **Data Fetching:** Native `fetch` API with highly structured `async/await` error handling.
- **Styles & Layout:** **Tailwind CSS v4.x** (Utilizing advanced CSS-first configuration, fluid utility styling, and custom `@layer components`).
- **Bundler & Build Tool:** Vite (Optimized production asset splitting and rapid HMR).

---

## 📦 Project Initialization & Local Setup

This project was built from scratch using a modern frontend workflow. Here is how the environment was initialized and structured:

### 1. Environment Initialization

The project environment was scaffolded using **Vite** and configured with **Tailwind CSS v4**:

````bash
# 1. Initialize the project with Vite
npm create vite@latest . -- --template vanilla

# 2. Install dependencies (Tailwind v4 and GitHub Pages for deployment)
npm install tailwindcss @tailwindcss/vite gh-pages

# 3. Start the local development server
npm run dev
## 📦 Project Initialization & Local Setup

This project was built from scratch using a modern frontend workflow. Here is how the environment was initialized and structured:

### 1. Environment Initialization

The project environment was scaffolded using **Vite** and configured with **Tailwind CSS v4**:
````

---

## 2. Version Control & Git Setup

To track the architecture development and link it to GitHub:

```bash
# Initialize local Git repository
git init

# Stage all architectural files
git add .

# Commit the initial clean setup
git commit -m "feat: initial safe MVC architecture setup with Tailwind v4"

# Link to your remote GitHub repository
git remote add origin []

# Push to the main branch
git branch -M main
git push -u origin main
=======
```
Forkify/
├── docs/                  # Images used by this README
├── public/                # Files the app itself loads
├── src/
│   ├── css/
│   │   └── style.css      # Tailwind entry and custom layers
│   └── js/
│       ├── main.js        # Entry: imports the CSS and the controller
│       ├── controller.js  # Wiring: handlers, model calls, view calls
│       ├── model.js       # State, API calls, parsing, persistence
│       ├── helpers.js     # The AJAX helper and the utilities around it
│       ├── config.js      # API endpoints and keys
│       └── Views/
│           ├── View.js        # Shared UI: spinner, popup, skeleton, pagination
│           ├── searchView.js
│           ├── recipeView.js
│           ├── Pagination.js
│           ├── bookmark.js
│           ├── addRecipe.js
│           ├── shoppingList.js
│           └── mealPlan.js
├── index.html
├── vite.config.js
└── package.json
>>>>>>> 6a33f17 (refactor(build): remove sourcemap configuration)
```

## Tech stack

- Vanilla JavaScript, ES6 modules, no framework
- Tailwind CSS v4, configured CSS-first
- Vite for the dev server and the build
- Forkify API for recipes, USDA FoodData Central for calories
- gh-pages for deployment

## Getting started

Node.js LTS and npm.

```
git clone https://github.com/Ahmed-let-front/Forkify.git
cd Forkify
npm install
```

| Command           | Description                                                                      |
| ----------------- | -------------------------------------------------------------------------------- |
| `npm start`       | Vite dev server with hot module replacement                                      |
| `npm run build`   | Production build to `dist/`                                                      |
| `npm run preview` | Serves the production build locally                                              |
| `npm run deploy`  | Runs `predeploy` (which builds), then publishes `dist/` to the `gh-pages` branch |

## Build configuration

`vite.config.js` sets the GitHub Pages base path and splits the vendor code out of the app bundle:

```js
import { defineConfig } from 'vite';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [tailwindcss()],
  base: '/Forkify/',
  build: {
    sourcemap: false,
    rollupOptions: {
      output: {
        assetFileNames: 'assets/[name]-[hash][extname]',
        chunkFileNames: 'assets/[name]-[hash].js',
        entryFileNames: 'assets/[name]-[hash].js',
        manualChunks(id) {
          if (id.includes('node_modules')) return 'vendor';
        },
      },
    },
  },
});
```

- `base` matches the GitHub Pages sub-path, so asset URLs resolve after deployment.
- Hashed file names give long-term browser caching.
- `manualChunks` keeps third-party code in its own bundle.

## Deployment

```
npm run deploy
```

The predeploy script runs the build first, then publishes `dist/` to the `gh-pages` branch. GitHub Pages has to serve from that branch, and `base` in the config has to match the repository name.

## Credits and AI collaboration

- Concept and UI design: the app concept and the original UI layout come from Jonas Schmedtmann's JavaScript course. The architecture, the added features and the Tailwind styling were written on top of it.
- AI assistance: the UI and the Tailwind CSS were built with AI assistance. The model, the controller, the state logic and the feature implementation are mine.

## Author

- GitHub: [Ahmed-let-front](https://github.com/Ahmed-let-front)
- Frontend Mentor: [Ahmed Yasser](https://www.frontendmentor.io/profile/Ahmed-let-front)
- LinkedIn: [Ahmed Yasser](https://www.linkedin.com/in/ahmed-yasser-frontend/)
