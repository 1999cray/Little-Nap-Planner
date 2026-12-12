# Little Nap Planner v13 — Simple plan and log
Based on v6. Replace index.html and sw.js in the existing GitHub Pages repository; keep manifest and icons.

Enter first wake-up (or planning start), bedtime, wake-window range and nap length/tolerance. Add a nap as Planned (fixed start, exact target length) or Logged (actual start and duration). Convert planned entries to logged after completion. Logged entries must precede planned entries and cannot overlap. Remaining suggestions use the original v6 solver, including nap-length flexibility, bedtime alternatives and localized planned-nap recovery. Logged naps are not reoptimized. The app does not infer missed naps or use a live sleep timer.

Local date rollover archives logged entries and clears today's inputs, retaining preferences. Up to 365 daily records are stored locally. On first launch, imports available v8–v12 tracker history and current-day completed naps; old storage is not deleted. No network transmission of sleep data. No progressive wake windows. Same-day logging intended; overnight planning follows v6 time wrapping.

Validation: JS syntax, targeted solver and mock DOM tests. Physical phone/browser and service-worker deployment not tested.
