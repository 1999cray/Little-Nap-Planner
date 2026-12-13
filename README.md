# Little Nap Planner v16 — Update only
Replace index.html and sw.js in the existing GitHub Pages repository. Keep manifest and icons unchanged.

- Restores the original v6 label, Last woke up, and explains quick planning versus full-day logging.
- Optional progressive wake windows: gradual increase, shorter for longer, longer sooner. Off by default for existing v15 settings.
- Progressive mode normalizes curve targets to the available awake time for each candidate nap count and preserves planned nap lengths, logged history, wake limits and the existing recovery exceptions. Fixed naps may prevent monotonic progression. Alternatives retain v15 bedtime selection and are refined for progression.
- Existing storage key, daily rollover, collapsible entries, timeline and non-progressive solver unchanged. No data transmission added.
- Node syntax and targeted solver tests passed. Browser testing blocked by environment navigation policy; physical-device testing remains outstanding.
