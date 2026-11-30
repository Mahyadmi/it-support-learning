# How a new lesson is added

Each day, one lesson goes from "coming soon" to published.

1. Open `curriculum.json` and find the **first lesson with `"published": false`**.
2. Create `lessons/<slug>.html` by copying the structure of `lessons/day-02-m365-users-licences.html`:
   - `<body data-slug="<slug>">` (this must match the slug, or progress tracking breaks)
   - kicker `Week N · Day N`, title, badges
   - **In one minute** (`.tldr`): plain English, 2–4 sentences
   - **The picture** (`.diagram`): one hand-written inline SVG drawn as a vertical stack, viewBox 360 wide (it must read on a phone without zooming), using the same pale-blue boxes (`#e8eefc` fill, `#2457d6` stroke, dark text `#1b2333`) and grey arrows (`#8a94a6`). Text 14–17px; no side-by-side boxes.
   - The main explanation: steps, tables, real ticket examples
   - **Key terms** (`dl.terms`)
   - **Say this in an interview** (`.say`): 2–4 sentences in Mahyad's voice, true to his experience
   - **Quick quiz**: 3–4 `.q` blocks, with the right answer marked `data-right` and a `.why` explanation
   - **Hands-on at home** (`.lab`): 15–45 minutes, using free tools (Microsoft 365 trial, Windows Server evaluation in VirtualBox, his own PC)
   - **Sources**: official pages only (Microsoft Learn, NCSC, Apple, AXELOS)
   - the done button, then prev/next links
3. Set that lesson to `"published": true` in `curriculum.json`.
4. Update the previous lesson's "next" link to point to the new lesson.
5. Commit with a message like `Day 3: Exchange Online`. Commits are authored by Mahyad only: **no Co-Authored-By or Claude-Session lines**.

Style: UK English, short sentences, practical first-line/second-line support examples, no claims that Mahyad has done things he hasn't.
