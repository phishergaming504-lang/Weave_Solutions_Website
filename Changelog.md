# Changelog

A timeline of the TaskWeave landing page, newest first. Each entry is a short summary of one iteration. The full detail for an iteration is in its plan under `Iteration Plans/`.

How this repository is organised:

- `index.html` at the root is always the latest iteration of the page.
- Each iteration is one commit, so earlier versions can be read from the history.
- Each iteration also has its own Claude Artifact, named "TaskWeave Landing Page vX.Y", in the "TaskWeave Landing Page Project" folder.

---

## v1.1 (13 December 2026)

The first revision, built from a full review of v1.0 and a first set of brand guidelines.
Plan: [`Iteration Plans/v1.1 - Implementation Plan.md`](Iteration%20Plans/v1.1%20-%20Implementation%20Plan.md)

### Added

- **Demo player in the hero.** The setup demo now waits behind a poster with a Play button. A control bar pauses it, restarts it and jumps between chapters.
- **Nine chapter slides.** A branded slide before each setup step says which step it is, what happens and whether you or your agent does it.
- **Closing card with Replay.** The demo ends on a branded card that stays until the visitor replays or follows the launch button.
- **Brand system.** Bricolage Grotesque for headlines, Inter for reading, JetBrains Mono for labels and data. Eight text sizes, one meaning per colour, one button style per surface.
- **"Built for" section** naming three audiences (draft wording).
- **Controls on the module demos.** Each plays once when scrolled into view and has a Pause, Play or Replay button.
- **Page metadata.** Description, social title and description, theme colour and favicon.

### Changed

- **Hero layout.** Headline, lead and buttons sit above a full-width player, so the buttons stay on the first screen and the demo text is readable.
- **"The shift"** is one statement with supporting copy.
- **"How it works"** is a still five-stage summary that links into the demo.
- **Launch buttons** read "See launch pricing" until a campaign link exists, then switch to "Back the launch" in one place.
- **Sample data tells one story.** One demo persona, a named sub-agent (Heddle) in the Agents section, reconciled board numbers, sentence case throughout.
- **Roadmap headline** and the "Why a Kickstarter?" answer rewritten in plain words.
- **Demo length** is 2:48, with shorter interview, chat and research scenes.

### Fixed

- Budget bars now fill.
- The roadmap switcher stays on one line and its menu hangs from its tab.
- The Runtimes and Roadmap sections stack on phones and tablets.
- Duplicate `style` attributes and headings nested inside buttons.
- Text below 12 px outside product frames.

### Still open

- Needs the owner: the Kickstarter link, tier prices and release terms, a founder note, footer links, a hosted social preview image.
- For a later iteration: text inside the four module frames still renders below the 11 px brand minimum.

---

## v1.0 (baseline)

The first landing page design, added to this repository unchanged on 13 December 2026 as the starting point for version control.

- One-page site for TaskWeave: hero with an auto-playing setup demo, module tours for TaskWeave, WeaveBrain and WeaveWiki, runtimes, deployment, roadmap, pricing and FAQ.
- Artifact: "TaskWeave Landing Page v1.0".
