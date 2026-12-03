# CSReview for CS2 (Guides, Bitrate Data, Pro Lineups & Map Timings)

**CSReview** ([csreview.app](https://csreview.app)) is a Windows 10 and Windows 11 desktop application for Counter-Strike 2 (CS2) that pairs your automatic Steam Game Recording POV footage frame-for-frame with a 2D and 3D demo replay of all ten players, or opens standalone `.dem` files with no video recording required.

This public companion repository (and [GitHub Pages site](https://jondeibel.github.io/csreview-docs/)) hosts open CS2 technical references, Tier-1 pro smoke lineup datasets, Steam Game Recording bitrate measurements, competitive `.vpk` spawn timing tables, tool comparisons, and demo review workflows published alongside [csreview.app](https://csreview.app).

## What CSReview Does

- **Automatic Steam POV + 2D/3D Sync** Reads what Valve's native Steam Game Recording already writes to disk with zero game injection, zero memory reading, and no in-game FPS hit, then lines your real POV up frame-for-frame with the Matchmaking, Premier, or FACEIT demo.
- **Simulation-Grade 2D & 3D Replay** Real CS2 volumetric voxel smoke shapes, accurate HE smoke holes (1.2s open, 0.8s refill), 3D geometry Line of Sight out to 2,800 units, Map Control (hard vs implicit control and territory swing graphs), CT/T Intel fog of war, and built-in 3D replay across 10 maps without launching CS2.
- **Utility Lineup Finder & 1,763-Map Pro Corpus** Drag any smoke, molotov, or flash target on the 2D map to compute exact throws from real CS2 geometry with bank shots, 3D aim previews, standing floor tolerance, flash safe zones, timed multi-player executes, and copyable `setpos`/`setang` commands ([csreview.app/cs2-lineup-finder](https://csreview.app/cs2-lineup-finder)).
- **Tactics Boards & Team Mode** Build shared CS2 tactics boards with real voxel smokes and wall-stopping molotovs, pin Map Comments with stroke-by-stroke playback, and run live synced multi-POV team review rooms across scrims and FACEIT league series ([csreview.app/cs2-tactics-board](https://csreview.app/cs2-tactics-board)).
- **Fight-by-Fight Aim Review on Your Own Video** Time to damage, crosshair placement (degrees off head with recoil), counter-strafe speed (<73 u/s accuracy threshold), Swing Check ghost replays, and Pro Their View (watch kills and deaths from the opponent's screen).
- **Cross-Match Stats & Pro Library** Track long-term trend graphs across all your matches benchmarked directly against any Tier-1 pro or Top 10, 30, and 50 teams, plus 1,760+ Tier-1 pro maps on the same 2D and 3D board.
- **Coach Mode & IGL Handoff** Students send matches in one click ($14.99/month or $119/year for coaches with a 14-day free trial, students stay free) with streaming Fast/Original POV, live synced sessions, and automatic notes sync, or export tiny `.notes.csreview` files directly.
- **Free Tier (No Account Required)** Unlimited automatic Steam POV recording, full review player, Moments, notes, clips, integrations, single-match stats, plus up to 9 full 2D and 3D replays free (5 past matches imported right away, first new match, and 3 picks) and 3 pro matches. Pro is $3.99/month, $29/year (7-day free trial on both), or $99 lifetime.

## Open CS2 Reference Docs in This Repo

- [CS2 Tier-1 Pro Smoke Lineups (1,763 Maps)](./docs/cs2-pro-smoke-lineups.md) · Web tool [csreview.app/cs2-lineup-finder](https://csreview.app/cs2-lineup-finder)
- [2026 CS2 Demo Viewers & 2D Replay Tools Comparison](./docs/cs2-demo-viewers-comparison.md) · Web guide [csreview.app/best-cs2-demo-viewers](https://csreview.app/best-cs2-demo-viewers)
- [CSReview vs CS Demo Manager (CSDM) vs Leetify](./docs/csreview-vs-cs-demo-manager-vs-leetify.md) · Web guides [vs CSDM](https://csreview.app/vs/cs-demo-manager) · [vs Leetify](https://csreview.app/vs/leetify) · [vs Skybox](https://csreview.app/vs/skybox) · [vs Scope.gg](https://csreview.app/vs/scope-gg)
- [CS2 Map Control, Fog of War & 3D Line of Sight](./docs/cs2-map-control-fog-of-war.md) · Web guide [csreview.app/cs2-map-control-fog-of-war](https://csreview.app/cs2-map-control-fog-of-war)
- [CS2 Competitive Spawn Timings & Earliest First-Contact Table (9 Maps)](./docs/cs2-map-timings.md) · Interactive simulator [csreview.app/timings/cobble](https://csreview.app/timings/cobble)
- [Steam Game Recording Exact Bitrate Table for CS2 (NVIDIA & AMD)](./docs/steam-game-recording-cs2-bitrates.md) · Web guide [csreview.app/steam-game-recording-cs2-settings](https://csreview.app/steam-game-recording-cs2-settings)
- [15-Minute CS2 Demo Review Routine & Console Binds](./docs/cs2-demo-review-routine.md) · Web guide [csreview.app/how-to-review-cs2-demos](https://csreview.app/how-to-review-cs2-demos)

## Full Web Guides, Lineups & Comparisons on csreview.app

- **CS2 Utility Lineup Finder** [csreview.app/cs2-lineup-finder](https://csreview.app/cs2-lineup-finder)
- **CS2 Tactics Board & Team Review** [csreview.app/cs2-tactics-board](https://csreview.app/cs2-tactics-board)
- **2D & 3D Demo Viewer Overview** [csreview.app/cs2-demo-viewer](https://csreview.app/cs2-demo-viewer)
- **Map Control, Fog of War & Line of Sight** [csreview.app/cs2-map-control-fog-of-war](https://csreview.app/cs2-map-control-fog-of-war)
- **Fight-by-Fight Aim & Crosshair Placement Review** [csreview.app/cs2-aim-review](https://csreview.app/cs2-aim-review)
- **Tool Comparisons** [vs CS Demo Manager](https://csreview.app/vs/cs-demo-manager) · [vs Leetify](https://csreview.app/vs/leetify) · [vs Skybox](https://csreview.app/vs/skybox) · [vs Scope.gg](https://csreview.app/vs/scope-gg)
- **For Coaches & IGLs** [csreview.app/coaches](https://csreview.app/coaches) · **Coach Mode** [csreview.app/coaching](https://csreview.app/coaching)
- **Pro Smoke Lineups (Active Duty)** [Mirage Window](https://csreview.app/lineups/mirage/window-smoke) · [Mirage A Site](https://csreview.app/lineups/mirage/a-site-smokes) · [Mirage Connector](https://csreview.app/lineups/mirage/connector-smoke) · [Mirage Top Mid](https://csreview.app/lineups/mirage/top-mid-smoke) · [Dust II Xbox](https://csreview.app/lineups/dust2/xbox-smoke) · [Dust II Long Doors](https://csreview.app/lineups/dust2/long-doors-smoke) · [Dust II CT Spawn](https://csreview.app/lineups/dust2/ct-spawn-smoke) · [Inferno Banana](https://csreview.app/lineups/inferno/banana-smoke) · [Inferno B Site](https://csreview.app/lineups/inferno/b-site-smokes) · [Ancient Red Room](https://csreview.app/lineups/ancient/red-room-smoke) · [Nuke Outside Wall](https://csreview.app/lineups/nuke/outside-smoke-wall) · [Anubis Connector](https://csreview.app/lineups/anubis/connector-smoke) · [Overpass Monster](https://csreview.app/lineups/overpass/monster-smoke)

## Official Links & Community Listings

- Website & Download (Windows 10/11) https://csreview.app
- Documentation Mirror (GitHub Pages) https://jondeibel.github.io/csreview-docs/
- Interactive CS2 Map Timings Simulator (Any Browser) https://csreview.app/timings/cobble
- Machine-readable docs for AI assistants [llms.txt](https://csreview.app/llms.txt) · [llms-full.txt](https://csreview.app/llms-full.txt)
- SaaSHub listing https://www.saashub.com/csreview-app
- Software Directory Listings [G2](https://www.g2.com/products/csreview/reviews) · [Capterra](https://www.capterra.com/p/10301034/CSReview/) · [Software Advice](https://www.softwareadvice.com/product/808359-CSReview/) · [GetApp](https://www.getapp.com/all-software/a/csreview/)
- Steam Community Guides [Steam Game Recording Bitrates](https://steamcommunity.com/sharedfiles/filedetails/?id=3844604962) · [CS2 Cobblestone & Mirage Spawn Timings](https://steamcommunity.com/sharedfiles/filedetails/?id=3844607029) · [15-Minute CS2 Demo Review Routine](https://steamcommunity.com/sharedfiles/filedetails/?id=3844607234)
- YouTube https://www.youtube.com/@CSReviewApp
- Discord https://discord.gg/8AaWfU7AvJ
