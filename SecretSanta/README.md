# Secret Santa Gift Exchange

## Project description

This project is a responsive website for organizing a Secret Santa exchange. The organizer page collects participant names and the budget, date, time, and location. The planned JavaScript generates a one-to-one set of matches and sends the matches and rules to a Google Sheet through the project's Google Apps Script. Participants can use the separate reveal page to look up their own match.

## How to use

1. The organizer adds each participant name, then enters all four exchange rules.
2. The organizer generates matches. The page must validate the entries, make a shuffled no-self-match assignment, send the required JSON to the Apps Script, and wait for its success response before showing the results.
3. After the organizer confirms the results, participants can look up their own names on the reveal page.

**Current implementation status:** The HTML and styling are in place, but `script.js` and `reveal.js` still contain starter comments rather than working JavaScript. Until the project team writes and tests that code, adding names, generating/saving matches, revealing a match, and printing results will not work. The Google Sheet and Apps Script also need to be deployed and connected before live use.

## Technologies

- HTML for the two pages and forms
- Bootstrap 5.3.3 for responsive layout and the results modal
- Custom CSS in `style.css` for the holiday theme and print layout
- JavaScript in `script.js` and `reveal.js` (to be completed by the project team)
- Google Apps Script in `Code.gs` and Google Sheets for storing and looking up matches

## Accessing the live website

The live website URL was not available in the project files or supplied project details, so this project cannot yet be opened as a published site. Publish the completed project using the class-approved hosting method, then add its URL here.

The deployed Apps Script `/exec` URL and actual Google Sheet URL were also not supplied. Add the deployed API URL to both JavaScript files yourself, then add a visible “View the results sheet” link to the organizer page that points to the real spreadsheet. Do not publish a made-up or placeholder link.

## Design principles

| Principle | Where it appears |
| --- | --- |
| Contrast | The dark forest-green header and footer frame the light page, while cranberry is reserved for the main action and key heading accent. Form text and borders are dark enough to read against the white card. |
| Alignment | The organizer form, headings, and labels follow the same left edge inside the centered planner card. The participant reveal page uses the same centered alignment. |
| Repetition | Both pages repeat the same brand header, forest/cranberry/gold palette, rounded controls, card edges, and footer treatment. |
| Proximity | Each label sits directly above its input, and the budget/date/time/location controls are grouped together under “Set the gift rules.” |
| Typography | Georgia serif is used for the large page and results headings, while a familiar sans-serif is used for form labels and instructions for easy reading. |
| White space | The intro, card sections, form groups, and footer have consistent spacing so the page feels uncluttered on large and small screens. |

## Project details to add before submission

- Add all project partners' names to the page footers and documentation.
- Deploy the Apps Script and enter its `/exec` URL in the student-written JavaScript.
- Add the actual Google Sheet link to the organizer page.
- Publish the website and add its live URL here.
- Implement and test the JavaScript requirements described in the assignment.

The wording in this README and the companion notes was drafted with AI assistance. Review it and revise it to match the team's own wording and actual final implementation before submitting.
