# Little Nap Planner v15 - Compact nap entries

Replace index.html and sw.js in the existing GitHub Pages repository. Keep manifest and icons unchanged.

- Individual nap entries start collapsed and show type, start time and duration.
- Tap an entry to edit it. The entire planned/logged section can also collapse.
- Add nap stays accessible and opens the new entry automatically.
- Paired input boxes align even when labels wrap.
- v14 scheduling, live timeline, daily rollover and local storage keys remain unchanged.

Verification: JavaScript syntax and Chromium simulated mobile layout and interaction tests (360, 390, 430, 680 px); storage writes tested with a stub because direct browser navigation was blocked. Real phone and service-worker deployment not tested.
