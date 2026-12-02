# Grimpress Script Publisher

**Discover scripts. Prepare your grimoire. Print your next game.**

Grimpress is an independent, fan-made tool for Storytellers and players of *Blood on the Clocktower*. It helps prepare readable, print-ready materials for in-person games.

[**Launch Grimpress**](https://miketron.github.io/grimpress/)

Current development release: **v0.35 beta**.

## Features

- Browse the BOTC Scripts catalog or import a script JSON file.
- Generate Player Scripts with character icons, abilities, Fabled, Lorics and relevant script information.
- Generate Storyteller Info, combining first-night and other-night orders with a setup guide on separate pages.
- Prepare character and reminder token inventories organized by edition.
- Customize sheet formatting, special script rules and setup guide information.
- Select the favored character manually when using Storm Catcher.
- Print or save sheets as PDFs, designed for US Letter (8.5 × 11 inches).

## Getting started

1. Open [Grimpress](https://miketron.github.io/grimpress/) in your browser.
2. Search for a script or import its JSON file.
3. Choose Player Script or Storyteller Info.
4. Customize the sheets as needed, then select Print/Save.

For best print results, select Letter paper, 100% scale, no browser margins, and disable browser headers and footers. Enable background graphics if needed. Browser and printer settings may affect pagination and suggested PDF filenames.

## Data and credits

Grimpress relies on the work of the Clocktower community and its script authors.

- [The Pandemonium Institute / Blood on the Clocktower](https://bloodontheclocktower.com/): original game, characters, abilities and artwork.
- [Official game resources](https://release.botc.app/resources/): character, night order and jinx data.
- [BOTC Scripts](https://www.botcscripts.com/): community script catalog and associated metadata.
- Typography: Pirata One and IM Fell English, served through Google Fonts.

Script authors retain credit for their creations. Grimpress is not affiliated with or endorsed by The Pandemonium Institute. Third-party content remains subject to its respective owners’ rights and terms. Public redistribution and API usage permissions have not yet been fully confirmed.

## Development and hosting

Grimpress is a static browser application contained in `index.html`. No Python, local API bridge, build process or dedicated backend is required. An internet connection is needed for live data and external assets; provider availability and browser cross-origin policies may affect retrieval.

To deploy an update to GitHub Pages, replace `index.html` in the repository, commit the change and allow GitHub Pages to redeploy. The site uses the `main` branch and root directory when configured as originally recommended.

## Beta limitations

- Curated collections and provider metadata may be incomplete.
- Storm Catcher’s favored character may require manual selection.
- Mobile rendering, PDF pagination and physical printing require further testing across browsers and printers.
- Third-party API availability and data formats may change.

## Feedback

Found a bug or have a suggestion? Visit the [Grimpress repository](https://github.com/miketron/grimpress) and use its Issues section if enabled. Include the script name, browser, device and a description of the problem; screenshots are especially helpful for layout issues.

## License

No software license is declared in this README. Third-party game assets, scripts and data are not relicensed by this project.
