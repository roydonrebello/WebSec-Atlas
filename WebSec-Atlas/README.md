# WebSec Atlas

## Quick start

Extract the entire ZIP, then open index.html in a current browser. Keep the files together. There is no build step, dependency installation or database.

For a consistent local address and browser storage, open a terminal in this folder and run the following command with Python 3 installed.

    python -m http.server 8000 --bind 127.0.0.1

On Windows, you can also use the following command.

    py -m http.server 8000 --bind 127.0.0.1

Open http://127.0.0.1:8000/ and press Ctrl+C in the terminal when finished.

## What is included

- index.html loads the JavaScript and CSS in the required order.
- app.js handles navigation, saved progress, personal notes, search and quizzes.
- notes.js, workbook.js and supplement.js define topics, study notes, workbook mappings and additional lessons.
- checklist.js and checklist.css provide the 601 review cases and platform filters.
- cases.js, practice.js and labs.js provide the editable exercises and interactive simulations.
- resources.js contains the reference directory.
- style.css and icons.js define the theme, animations and pixel illustrations.
- city.png, alien.svg, the fonts and their license files are bundled locally.

## Using or hosting a copy

The simulations run locally with fictional data. External reading links need internet access and some may require sign-in. Progress, bookmarks and journal entries are kept in the current browser for the current site address. This ZIP contains no personal progress or journal data.

To host a copy, publish the contents of this folder to any static web host with index.html at the root. Preserve the original file names and script order. Keep lesson and exercise identifiers stable when adding content so saved progress continues to point to the same topics.
