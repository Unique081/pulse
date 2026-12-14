# The Pulse

**A live, API-powered dashboard that brings weather, movies, fashion news and political news into one fast, personalised, mobile-friendly web application.**

**Live application:** https://unique081.github.io/pulse/
**Source code:** https://github.com/Unique081/pulse

The Pulse is built with plain HTML, CSS and JavaScript (no framework and no build step) and consumes three public REST APIs. It was developed as the capstone project for the course *Learn to Build Interactive Web Apps Using APIs*, and it grew module by module from a single weather lookup into a complete, deployed application with data visualisation, personalisation, fault tolerance and API rate-limit management.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Screenshots](#screenshots)
4. [Tech Stack](#tech-stack)
5. [APIs Used](#apis-used)
6. [Architecture and Data Flow](#architecture-and-data-flow)
7. [Project Structure](#project-structure)
8. [Getting Started](#getting-started)
9. [Configuration and API Keys](#configuration-and-api-keys)
10. [Deployment](#deployment)
11. [Performance and Reliability](#performance-and-reliability)
12. [Accessibility and Responsive Design](#accessibility-and-responsive-design)
13. [Testing](#testing)
14. [Debugging Log](#debugging-log)
15. [Known Limitations](#known-limitations)
16. [Reflection](#reflection)
17. [Future Improvements](#future-improvements)
18. [Author](#author)
19. [Acknowledgements and Data Attribution](#acknowledgements-and-data-attribution)

---

## Overview

### The problem

Checking the weather, catching up on the news and deciding what to watch usually means opening three different apps, each with its own layout, its own loading behaviour and no memory of what you care about. Raw data from each source is also hard to interpret quickly: a list of temperatures or ratings says little until it is compared visually.

### The solution

The Pulse combines these sources into a single page. A visitor can switch between **Fashion**, **Weather**, **Entertainment** and **Politics**, search within the active category, compare cities and movies in charts, bookmark items, and return later to find their preferences, saved locations and last searches already in place. The application is designed to behave well when things go wrong: it shows loading placeholders instead of blank screens, retries failed requests, explains errors in plain language and protects its own API quotas with a built-in rate limiter and cache.

---

## Features

### Content and navigation

- Four categories, each fed by a different API: Fashion and Politics (NewsAPI), Weather (OpenWeatherMap) and Entertainment (TMDb).
- A rotating **Top Trending** banner of the five leading headlines, which advances every six seconds and refreshes from the API every hour (or on demand with the refresh button).
- A **Live Dashboard** with three independently refreshing tiles: local weather with a five-day forecast line chart, a ranked list of the top five headlines, and a bar chart of ratings for movies now playing.
- Category-specific filters: a genre dropdown for Entertainment, a topic dropdown for Fashion and Politics, and an "add a city" box for Weather.

### Search and interaction

- A header search box that does two jobs. While typing, it filters the cards already on screen (debounced by 150 ms). Pressing Enter runs a live API search scoped to the active category: a city or town on Weather, a movie title on Entertainment, or a term combined with the current topic on Politics and Fashion. Search results are added above the regular feed and never replace it, so the six major cities always remain visible on the Weather view.
- A **Both / Cards / Chart** display toggle for switching between the card grid, the chart, or both.
- A rule-based **Newsroom Assistant** chatbot that switches categories and quotes live data in its replies.

### Data visualisation (Chart.js)

| Data | Chart type | Reason |
| --- | --- | --- |
| Five-day temperature forecast | Line | The message is change over time |
| Temperatures across cities, movie ratings | Bar | The message is comparison across named items |
| Articles by news source | Doughnut | The message is share of a whole |
| Top five headlines | Plain ranked list | Five short items are quicker to read than to chart |

### Personalisation

- **Preferences panel** that stores a default landing category, a home city and a favourite movie genre, and auto-fills itself every time it is opened.
- **Geolocation**: with permission, the dashboard weather is fetched for the visitor's coordinates; otherwise it falls back to the saved home city.
- **Bookmarks and saved locations**: every card has a save button, and a saved-items panel lists everything bookmarked. Saved weather locations rejoin the city comparison automatically on the next visit.
- **Last-search memory**: the search box and the "add a city" box are pre-filled with the previous search for that category. They are deliberately not auto-submitted, so opening the application never triggers an API call the visitor did not ask for.
- **Session memory**: the active category and display mode are restored when the page is refreshed within the same browser tab.

### Reliability

- Skeleton (pulsing placeholder) cards while data loads.
- One silent automatic retry for transient failures, followed by a clear error message and a Retry button.
- Distinct messages for offline, rate-limited and generic failures, plus an offline banner that appears and clears automatically.
- Invalid city names are reported to the visitor and removed from the comparison list.

### Experimentation

- An A/B test on the call-to-action wording ("Read More" versus "See Full Story"). Each browser is assigned a variant once, and clicks per variant are tallied and displayed in the on-page documentation panel.

---

## Screenshots

<img width="1305" height="609" alt="image" src="https://github.com/user-attachments/assets/43a0c36e-57c1-41af-a738-f4f390edfa34" />

-->

## Tech Stack

| Layer | Technology |
| --- | --- |
| Markup | HTML5 with semantic landmarks |
| Styling | CSS3 (custom properties, Grid, Flexbox, media queries) |
| Logic | Vanilla JavaScript (ES2020, async/await, no dependencies) |
| Charts | [Chart.js](https://www.chartjs.org/) 4.4.4, loaded from the jsDelivr CDN |
| Storage | Browser `localStorage` and `sessionStorage` |
| Hosting | GitHub Pages |

---

## APIs Used

| Provider | Used for | Endpoints | Authentication |
| --- | --- | --- | --- |
| [OpenWeatherMap](https://openweathermap.org/api) | Current weather and five-day forecast | `/data/2.5/weather`, `/data/2.5/forecast` | API key (`appid`) |
| [TMDb](https://www.themoviedb.org/documentation/api) | Trending, now-playing, genre-filtered and searched movies | `/3/trending/movie/day`, `/3/movie/now_playing`, `/3/discover/movie`, `/3/search/movie`, `/3/genre/movie/list` | API key (`api_key`) |
| [NewsAPI](https://newsapi.org/docs) | Fashion news, politics news and top headlines | `/v2/everything`, `/v2/top-headlines` | API key (`apiKey`) |

All three return JSON. Each response is converted by a small mapper function into one shared card shape (`id`, `type`, `image`, `title`, `text`, `meta`, `url`, `accent`, `raw`), so a single card renderer and a single bookmarking mechanism serve every category.

Fashion and Politics are implemented as keyword searches on the NewsAPI `everything` endpoint (for example `q=fashion` or `q=election`), because NewsAPI does not offer fashion or politics as built-in categories.

---

## Architecture and Data Flow

```
                      User action (click, type, select)
                                   |
                                   v
                    +------------------------------+
                    |   UI layer (script.js)       |
                    |   cards, charts, filters     |
                    +------------------------------+
                                   |
                  cache hit?  ---- yes ----> render immediately (no network call)
                                   |
                                   no
                                   v
                    +------------------------------+
                    |   Rate limiter               |   refuses the call if the
                    |   (per API, rolling minute)  |   ceiling has been reached
                    +------------------------------+
                                   |
                                   v
                    +------------------------------+
                    |   Fetch with one retry       |   no retry on 4xx errors
                    +------------------------------+
                                   |
                  +----------------+----------------+
                  v                v                v
            OpenWeatherMap        TMDb           NewsAPI
                                              (via CORS proxy
                                               when hosted)
                                   |
                                   v
                 map to card shape --> cache --> render cards + chart
```

**Storage map**

| Key | Storage | Purpose |
| --- | --- | --- |
| `pulse_prefs` | localStorage | Default category, home city, favourite genre |
| `pulse_bookmarks` | localStorage | Saved cards and locations |
| `pulse_last_search_<category>` | localStorage | Auto-fill for search boxes |
| `pulse_cache_<key>` | localStorage | Five-minute response cache |
| `pulse_ab_variant`, `pulse_ab_clicks_<variant>` | localStorage | A/B test assignment and tallies |
| `pulse_session` | sessionStorage | Active category and display mode for the current tab only |

---

## Project Structure

```
pulse/
├── index.html     Page structure, dashboard, modals and on-page documentation
├── style.css      Layout, theme, responsive rules and accessibility styles
├── script.js      All application logic (fully commented)
└── README.md      This file
```

There is no build step and no package manager. The three source files are served exactly as written.

---

## Getting Started

### Run locally

1. Download or clone the repository.
2. Add your own API keys (see the next section).
3. Serve the folder with any static web server. For example, from inside the project folder:

   ```bash
   python -m http.server 8000
   ```

   Then open `http://localhost:8000` in a browser.

Serving over `http://localhost` rather than opening `index.html` directly is recommended, because browsers restrict the geolocation prompt and some network requests on `file://` pages. Visual Studio Code's Live Server extension works equally well.

### Requirements

- A modern evergreen browser (Chrome, Edge, Firefox or Safari).
- An internet connection (the application fetches live data and loads Chart.js from a CDN).
- Free API keys from the three providers listed above.

---

## Configuration and API Keys

The three keys are constants at the top of `script.js`:

```javascript
const WEATHER_KEY = "YOUR_OPENWEATHERMAP_KEY";
const TMDB_KEY    = "YOUR_TMDB_KEY";
const NEWS_KEY    = "YOUR_NEWSAPI_KEY";
```

Register for free keys at:

- OpenWeatherMap: https://openweathermap.org/api
- TMDb: https://www.themoviedb.org/settings/api
- NewsAPI: https://newsapi.org/register

**Security note.** Because this is a client-side application, any API key it uses is visible to anyone who opens the page source. This is acceptable for a learning project that uses free-tier keys, but a production deployment should move the calls behind a small server-side proxy (for example a Netlify or Cloudflare function) so the keys are never sent to the browser. Keys should be regenerated if they have been published publicly.

---

## Deployment

The application is hosted on **GitHub Pages**.

1. Create a public GitHub repository.
2. Upload `index.html`, `style.css` and `script.js` to the **root** of the repository (not inside a subfolder; Pages looks for `index.html` at the top level).
3. Open **Settings**, then **Pages**.
4. Under **Build and deployment**, set the source to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and save.
5. After a minute or two the site is published at `https://<username>.github.io/<repository>/`.

Netlify works as an alternative: drag the project folder onto the Netlify "Deploy manually" area and a live URL is issued within seconds.

Because both platforms serve over HTTPS, the browser geolocation feature works on the deployed site.

---

## Performance and Reliability

| Technique | Implementation | Effect |
| --- | --- | --- |
| Response cache | Results stored in `localStorage` for 5 minutes, keyed by category and active filters | Returning to a category within five minutes makes no network request |
| Per-city weather cache | Each city is cached individually | Adding one city to the comparison costs one API call instead of one per city |
| Self-imposed rate limits | Rolling one-minute ceilings: OpenWeatherMap 40, TMDb 30, NewsAPI 15 | Requests are refused locally with a clear message before a provider could ever return an HTTP 429 |
| Smart retry | One automatic retry after 800 ms for transient failures; never for 4xx responses | Recovers from network glitches without wasting calls on errors that cannot succeed |
| Visibility-aware refresh | Background refreshes skip themselves when the tab is not visible | A backgrounded tab consumes no API quota |
| Debounce | 150 ms on the as-you-type filter | Fast typing does not repeatedly rescan the page |
| Throttle | One-second cooldown on search and add-city actions | Double clicks cannot send duplicate requests |
| Parallel requests | Weather cities are fetched with `Promise.all` | Wait time is one round trip rather than one per city |
| Direct-to-proxy on hosted sites | NewsAPI calls skip the direct attempt when not on `localhost` | Removes a request that is guaranteed to fail |
| Non-blocking scripts | Both scripts use `defer`; inline SVG favicon | No render blocking and no failed favicon request |
| Stale-response guard | Late responses for a category the visitor has already left are discarded | Prevents the wrong data from appearing after fast clicking |

---

## Accessibility and Responsive Design

**Responsive layout.** The interface adapts at two breakpoints. At 900 px and below the three-column dashboard becomes two columns. At 640 px and below it becomes a single column, the category navigation collapses behind a "Categories" toggle, filter controls stack vertically, and the header search takes the full width. Charts use Chart.js responsive mode inside fixed-height wrappers so they resize with their container, and grid columns use `minmax(0, 1fr)` so content can never force horizontal scrolling, down to a 320 px screen width.

**Accessibility.**

- Skip-to-content link as the first keyboard stop.
- Visible keyboard focus outline on all interactive elements.
- Semantic landmarks (`header`, `nav`, `main`, `footer`) and descriptive `aria-label` attributes on icon-only buttons.
- Live regions (`aria-live="polite"`) for status messages.
- Interactive targets sized at least 24 by 24 CSS pixels.
- Respect for the operating system's reduced-motion setting.
- Text content is escaped before it is inserted into the page.

---

## Testing

The final build was verified with an automated end-to-end suite that drives the deployed code in headless Chromium, with all three APIs and the CDN stubbed so results are repeatable. The suite contains **61 checks, all passing**.

**Viewports tested:** 1280 x 800 (desktop), 768 x 1024 (tablet), 375 x 812 (phone) and 320 x 640 (small phone). Each was checked for:

- No console or page errors.
- No horizontal overflow and no element extending past the screen edge.
- All three charts rendering.
- Phone-size tap targets of at least 24 pixels and a working collapsed navigation menu.

**Functional behaviour tested:** category loading for all four categories; cache reuse; weather city search keeping the major cities; invalid city handling; Politics search results appearing above the regular feed; the as-you-type filter; the genre dropdown; bookmark add, persist across reload and remove; the Both/Cards/Chart toggle and its restoration after refresh; preference auto-fill; rate limit blocking and recovery through Retry; a simulated weather outage showing an error with a Retry button; the offline banner; the chatbot; the skip link; the closed state of the chat panel; and, on a simulated hosted address, the absence of any failing direct NewsAPI request.

**Recommended manual check.** Automated tests cannot replace real hardware. Before sharing the project, open the live URL on at least one physical phone and one tablet and confirm the layout, the location prompt and the touch interactions.

---

## Debugging Log

| Problem | Cause | Resolution |
| --- | --- | --- |
| News feeds failed with HTTP 426 on the live site | NewsAPI's free plan only accepts browser requests from `localhost` | Requests from hosted addresses are routed through a CORS proxy that fetches server-side |
| GitHub Pages showed "404 File not found" | The three files had been uploaded inside a subfolder, so there was no `index.html` at the repository root | Files moved to the repository root |
| The chat panel was open on load and could not be closed, and "Chart only" mode did not hide the cards | CSS `display` rules on those elements overrode the HTML `hidden` attribute | Added a global `[hidden] { display: none !important; }` rule |
| Major-city cards silently disappeared after a few city searches | Every search refetched all cities and the weather rate limit was reached, dropping the later cities | Added per-city caching, raised the ceiling to a safe value, and reported skipped cities in the status line |
| A weather outage showed a blank "No articles found" grid | Per-city errors were swallowed, so a total failure looked like an empty result | A total failure now raises an error with a Retry button |
| Horizontal scrolling on a 320 px screen | Grid columns sized as `1fr` could not shrink below their content | Switched to `minmax(0, 1fr)` and constrained canvas width |

---

## Known Limitations

- **Third-party proxy.** On a hosted site, NewsAPI calls depend on a free public CORS proxy. It is adequate for a portfolio project but can occasionally be slow or unavailable; the Retry button covers short outages. A production version should use its own server-side proxy.
- **Exposed keys.** API keys are visible in client-side code (see the security note above).
- **Free-tier quotas.** NewsAPI's free plan has a small daily request allowance, and its articles are delayed. OpenWeatherMap and TMDb have per-minute limits that the built-in limiter keeps the application well under.
- **City matching.** Weather lookups use the provider's city-name matching, so very small towns or ambiguous names may resolve to an unexpected place or not be found.
- **Local data only.** Preferences, bookmarks and caches are stored in the visitor's browser. They do not sync between devices and are lost if browser data is cleared.
- **Chatbot scope.** The assistant is rule-based and recognises a fixed set of keywords; it is not a language model.

---

## Reflection

The most valuable lesson of this project was that a working feature and a dependable feature are different things. Each module added capability, but the real learning came from the failures: a 426 error that only appeared once the site was online, a 404 caused by one extra folder, a CSS rule that quietly defeated the `hidden` attribute, and a rate limiter that protected the APIs but accidentally removed content the visitor expected to see. Each of these was invisible during casual testing and was found only by testing deliberately, which is why the final build is verified by an automated suite across four screen sizes rather than by eye.

Technically, the project reinforced three habits. First, normalise data early: converting three different JSON formats into a single card shape meant that rendering, bookmarking and charting were written once. Second, treat the network as unreliable: caching, retrying, rate limiting and clear error states turned failure from a dead end into a recoverable moment. Third, personalisation should respect the visitor: pre-filling a search box saves effort, but running it automatically would spend quota and surprise the user, so the application remembers but does not act without being asked.

The application addresses a genuine everyday need, which is getting the weather, the news and entertainment ideas in one place without repeated searching, while demonstrating the engineering practices expected of a professional frontend: responsive design, accessibility, performance awareness and honest error handling.

---

## Future Improvements

- Move API calls behind a serverless proxy so keys are hidden and the third-party CORS proxy is no longer needed.
- Add a service worker so the most recent data remains viewable offline.
- Sync preferences and bookmarks across devices through an authenticated back end.
- Add unit tests for the mapper, cache and rate-limiter functions and run the end-to-end suite automatically on each commit.
- Support additional news categories and TV series through TMDb.
- Provide a light theme and a user-selectable temperature unit.
- Extend the chatbot with an actual language model for open-ended questions.

---

## Author

**Grace Nwakeze**
Founder, Grace Digital Solutions
GitHub: [Unique081](https://github.com/Unique081)

---

## Acknowledgements and Data Attribution

- Weather data provided by [OpenWeatherMap](https://openweathermap.org/).
- This product uses the TMDB API but is not endorsed or certified by TMDB. Movie data and images are provided by [The Movie Database](https://www.themoviedb.org/).
- News data provided by [NewsAPI](https://newsapi.org/). Article text, images and links remain the property of their original publishers.
- Charts rendered with [Chart.js](https://www.chartjs.org/).

This project was created for educational purposes as part of the course *Learn to Build Interactive Web Apps Using APIs*.
