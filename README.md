# CountryPeek

A React application to search for countries, browse basic information, and explore detailed country data. Built with Vite, React Router, and the [RestCountries API](https://restcountries.com/).

## Part 1 — Project setup and app shell

- Vite + React scaffold
- React Router with Home, country detail placeholder, Favourites placeholder, and 404 routes
- Header navigation and Home page with controlled search input

## Part 2 — API integration and country cards

- Live search against the [RestCountries API](https://restcountries.com/) with 400ms debounce
- Loading and error states on the Home page
- Responsive grid of `CountryCard` components (flag, name, population, region, capital)

## Development

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## Scripts

| Command        | Description          |
| -------------- | -------------------- |
| `npm run dev`  | Start dev server     |
| `npm run build`| Production build     |
| `npm run preview` | Preview production build |

## Branch workflow

Work on part branches (`part-1/project-setup`, `part-2/api-and-cards`, …) and open pull requests into `main`. Do not merge your own PRs.
