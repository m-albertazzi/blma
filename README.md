# Course Hub: Developing, Negotiating and Implementing Bilateral Labour Migration Agreements (BLMA)

Participant Course Hub for the ITCILO blended course on bilateral labour migration agreements, 2027 edition.
Static site, no build step, no external scripts: `index.html` (the hub) and `simulation.html` (the simulation *The Corridor Mandate*).

Status: **skeleton draft**. Built on the 2026 agenda. Every item still to be supplied is shown on the page as a highlighted placeholder.

## Deployment

1. Settings > Pages > Source: deploy from the `main` branch, root folder.
2. The site is then live at `https://m-albertazzi.github.io/blma/`.
3. The hub is public. The Zoom room should use a waiting room or a passcode; the meeting ID is not shown on the page.

## Filling the placeholders

All settings are at the top of the script in `index.html`:

| Constant | What to add |
|---|---|
| `ACTIVITY_CODE` | 2027 activity code |
| `EDITION_DATES`, `PHASE_DATES` | course dates and the dates of each phase |
| `ZOOM_URL` | one Zoom link used for every webinar |
| `FEEDBACK_URL` | eCampus Feedback activity URL (also used in the footer) |
| `HERO_IMG` | set to `assets/hero-blma.jpg` (course illustration A9718038); the placeholder shows if the file is missing |
| `sessions[].d` | the 2027 date of each session (`YYYY-MM-DD`); `k` is only the week and day label used until then |
| `sessions[].people` | resource persons, once confirmed (currently "Resource person to be confirmed") |
| `COHORT`, `COUNTRY_GEO` | participant tallies per ILO region (never one record per person) and map positions |
| `SHOW_PLACEHOLDERS` | set to `false` once every placeholder is filled |

Calendar buttons appear automatically for each webinar once it has a date and the Zoom link is set. The `.ics` files use `Europe/Rome`, so they convert to each participant's time zone.

Map positions: the world map is pre-projected (Natural Earth, 960 by 470). Add each country to `COUNTRY_GEO` as `{n:'world-atlas name', r:'ILO region', xy:[x,y]}`; the `xy` values are computed with the projection parameters stored in the `map-data` block.

## Design decisions

- Palette derived from the course illustration (watercolour blues, the orange and olive hands on the rope). Tokens are defined once in `:root`; text meets WCAG AA, and the bright orange is used for fills only, with `--accent-ink` for text.
- Speakers are not published in this draft: every session lists "Resource person to be confirmed".
- Participants tab shows aggregate figures only: country, gender, ILO region and type of institution.
- Course requirements follow the ITCILO assessment structure for blended courses (forum 20, quiz 30, group work 30, final assignment 20), to be confirmed for this course.

## The simulation

`simulation.html` contains the scene data as JSON in `<script id="scene">`. The same JSON generates the Word storyboard, so the two always match. To edit the scenario, change the JSON and regenerate both.

- Three decisions, each rehearsing a step of the residential negotiation exercise (the course group work).
- Four indicators that pull against each other: worker protection, deal momentum, domestic mandate and implementation capacity.
- One gated option in Decision 3 (a tripartite joint committee), available only if a tripartite mandate was built in Decision 1 and the full package was not accepted in Decision 2.
- The countries (Talmeria and Corvalia) are fictional and deliberately different from the corridor used in the residential exercise, so that no delegation brief or facilitator material is revealed.
- Nothing is collected or sent; the page only keeps an optional resume in the learner's own browser.

### Facilitating with a group

Ask participants to complete it individually in Week 3 of the online phase and to copy their takeaways (button on the last screen) into their Country Briefing notes. Use the debrief questions in Enhancing Our Negotiation Skills (Part 1) on the first residential day, and return to the first question in the Friday debrief.

### Validation status

Pending technical validation. The instrument readings and practice notes listed in the storyboard (section 9) should be confirmed by ILO technical colleagues before the simulation is promoted.

## Tests run before publishing

Every tab at 1400 px and 390 px in two time zones (no errors, no horizontal overflow); all 20 playable paths reach an ending; the gated option locks and unlocks as designed; every flag set is read later; no fixed strategy maximizes all four indicators; calendar files parsed with `Europe/Rome` start times (tested with sample dates).

## Slides and recordings

Presentations are published on the hub as PDF files; recordings stay on the eCampus only.

1. The course team puts the PowerPoint files in the shared Drive or SharePoint folder.
2. Each file is converted to PDF and added to the `slides/` folder of this repository.
3. `slides/slides.json` lists them under the session code exactly as in the timetable (for example "Webinar 1"), for example `"KEY": [ { "title": "Opening presentation", "file": "slides/file.pdf" } ]`.
4. A "Slides (PDF)" button then appears under that session in the timetable, and the latest slides appear in the "This week" card on the Overview.

The hub is public: only publish slides that the presenters have agreed to share publicly.

## Calendar reminders

Calendar files (.ics) carry two reminders for each live session: 30 minutes before and 10 minutes before.

