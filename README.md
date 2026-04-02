## News Mag (React + Vite)
A simple, responsive news listing app built with modern React and Vite tooling.

###  Project Purpose
`news-mag` is designed to display curated news items in a clean card format.
It demonstrates component structure, props, and reusable UI in a small React codebase.

---

##  Whats Included

- `src/main.jsx`: App bootstrap with ReactDOM + router/mount target.
- `src/App.jsx`: Root app layout and high-level container.
- `src/Components/Navbar.jsx`: top navigation (brand + menu).
- `src/Components/NewsBoard.jsx`: renders list of news entries.
- `src/Components/NewsItem.jsx`: single item card component.
- `src/App.css`, `src/index.css`: styling and layout rules.
- `public/`: static assets, icons, etc.

---

##  Features

- Component-driven UI:
  - `NewsBoard` passes data into multiple `NewsItem` children
  - `Navbar` for branding and navigation shell
- Easy to adapt:
  - add data fetch (from API) in `App.jsx`
  - map real news object array into `NewsBoard`
- Vite fast dev server + hot reload
- Clean minimal styling for mobile + desktop

---


##  Build

- Production:
  - `npm run build`
- Preview dist:
  - `npm run serve` (if configured), or `npx serve dist`

---

##  How to extend

1. Convert static sample data to API fetch:
   - `useEffect` + `fetch('https://newsapi.org')`
2. Add loading/error state in `NewsBoard`
3. Add pagination or infinite scroll
4. Add category filters in `Navbar`
5. Replace with real `date`, `author`, `image` fields in `NewsItem`

---

##  Notes

- This is a beginner-friendly starter for news/RSS-style card list apps.
- Designed for clarity and fast dev iteration rather than production complexity.

---

##  Project Story (optional for README)

- Created to explore React component patterns
- Focused on separation of UI concerns (`Navbar`, `NewsBoard`, `NewsItem`)
- Ideal candidate for a small portfolio demo

