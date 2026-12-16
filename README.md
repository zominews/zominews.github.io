# Zomi News

Leitung bup thuthang Tedim pau (Zomi pau) tawh, nisim update.

World news in Tedim (Zomi) language, updated daily. Each item is a short summary in our own words with a link to the original source.

Live: https://zominews.github.io/

## Tech

- Vue 3 + Vite (source in `src/App.vue` and `src/main.js`, config in `vite.config.js` and `package.json`)
- Search function (thuthang zongna) and topic filters (thulute) in the Vue app
- The published `index.html` + `assets/` are the Vite build output
- `news.json` holds the news items (newest day first, keep about 14 days) and is fetched by the app at runtime, so the daily update only replaces `news.json`

## How it is updated

Every day: research world news from reliable sources (Reuters, AP, BBC, UN, WHO and similar), write 10-14 short items in simple Tedim pau covering Myanmar/Zogam, Asia, Europe, America, Africa, technology, health, climate and sport, each with source links, then publish the updated `news.json`. Tedim corrections from readers are welcome and should be applied.
