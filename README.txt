THE CURIOUS REGATTA — v0.3 · Find Francesca illustrated archive

TRY IT
Open index.html in a browser with the assets directory alongside it. The standalone HTML provided separately includes all images and is convenient for local testing. Browser storage for files opened directly may vary; it works on a normal web origin when storage is enabled.

PUBLISH ON GITHUB PAGES
1. Create a public repository (e.g. curious-regatta).
2. Upload index.html and the entire assets directory at the root, preserving names.
3. In repository Settings > Pages, select Deploy from a branch, main, / (root), Save.
4. Open the published HTTPS URL shown by GitHub. Test on desktop and a real phone.
5. In Canva, add that published URL to the existing Start race button and republish the existing portfolio. Do not change the portfolio address.

RECORD
CAPTAIN_RECORD_MS in index.html is deliberately null. After Francesca completes a real run, replace null with the official result in milliseconds (e.g. 84300 for 01:24.3). Personal bests are saved on the current browser with localStorage, not shared between devices. No online leaderboard or account. Random artwork difficulty and search locations vary; benchmark is friendly, not a standardized competitive record.

ART DIRECTION / CURRENT LIMITS
Six original puzzle images supplied by Francesca; no crop or distortion intended. Original map used on the opening screen and as a decorative background for the navigation grid; the yellow route is still visible under the grid. Six procedural SVG vintage poster studies with cropped original character-sheet elements; these are a first graphic iteration, not final detailed lithographic posters. Memory symbols are cropped from the supplied sheet rather than separately exported Canva assets. Notebook and boat diagrams are custom CSS/SVG. Fonts use system and Georgia alternatives. Portfolio itself was not edited.

TEST
Automated Chromium interaction test completed all five challenges, computed shortest navigation route (7 moves), checked wrong-click penalty, and reached the finish without JS errors. LocalStorage could not be verified on a real HTTP origin in the test sandbox; test it after publication. Real mobile device testing and benchmark calibration remain pending.

V0.2 UPDATE
Checkpoint 03 only: larger two-column desktop / single-column phone posters, larger sailor illustrations, clear reference, overview and zoom, and visible wrong-tap feedback. Original procedural poster artwork retained; six new fully illustrated lithographs are not included. Other checkpoint rules and official benchmark unchanged.

V0.3 UPDATE
Four separate Genoa scenes, no HERA branding, one target per scene. Two scenes were split from one new diptych. A shuffled deck is persisted locally and avoids immediate repetition across deck boundaries; storage failure falls back to in-memory rotation. Fit and 1–4x zoom, scroll/swipe, +5s wrong taps. Other checkpoints and local record unchanged. Original character references supplied by Francesca; scene characters are generated interpretations.
