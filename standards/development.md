# Development conventions

- Keep addons independently installable, lightweight, and focused. No shared runtime Lua dependency.
- Do not mandate Compat.lua or a fixed directory structure. Separate API compatibility, UI, and integrations when doing so genuinely improves clarity.
- Prefer local helpers, descriptive names, and comments for surprising API behavior, timing, or cross-addon interactions.
- Preserve SavedVariables, existing defaults, migrations, slash commands, and behavior during refactors. Initialize persistent data at a suitable lifecycle point (typically ADDON_LOADED); avoid replacing saved user choices.
- Prefer native Blizzard APIs and secure hooks. A replacement of a Blizzard global function must be justified in code or architecture notes, with documented affected clients, risks, and a targeted regression test. Do not mechanically remove proven legacy overrides.
- When integrating with another addon, preserve its normal UI and ordering; document any dependence on callback order, OnUpdate, tooltip identity, or asynchronous refresh. Test both with and without that addon.
- Develop on dedicated branches, avoid unsolicited PRs, and obtain approval before merging or publishing.
- Run Lua 5.1 syntax and TOC-reference checks in GitHub Actions. In-game validation is still required for UI, protected values, and third-party integrations.
- Do not add abstractions or rewrite stable functionality merely to pass a style preference.

## UI independence

- Separate game data, behavior, and presentation where useful. Prefer game APIs and events over reading rendered Blizzard widgets for data.
- For standalone displays, own the display frame and saved positioning; use native frames as optional initial placement hints. Provide manual positioning and a safe fallback when the native frame is absent or hidden.
- For features inherently tied to a native surface (quest logs, bags, tooltips, nameplates), preserve native integration where possible. Detect available surfaces, use supported hooks, and degrade gracefully when a replacement does not expose a compatible surface. Do not duplicate entire interfaces merely for compatibility.
- Do not force disabled native frames to show, assume third-party frame names, or introduce mandatory UI-suite dependencies. Add optional adapters only when justified by evidence and maintainability.
- Audit existing addons incrementally; preserve working behavior and saved settings. Prioritize standalone displays and user-reported conflicts.
