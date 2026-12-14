WebSec Atlas is an interactive cybersecurity learning platform featuring 601 security test cases, 128 detailed lessons, 256 sample inputs, interactive labs, quizzes, animations, and curated resources covering Web, API, Android, and iOS application security.

A comprehensive, self-paced cybersecurity learning and reference platform designed for penetration testers, security analysts, developers, and cybersecurity enthusiasts.
Features
- 📚 128 detailed security lessons across 32 categories
- 🛡️ 601 application security test cases
- 💻 256 editable sample inputs
- 🧪 8 interactive security labs
- 📖 136 curated learning resources
- 🔍 Searchable vulnerability index
- 📝 Interactive quizzes and knowledge checks
- 🔖 Bookmarks and personal notes
- 📊 Progress tracking
- 🎨 Animated, responsive dark-themed interface
- ⚡ Offline support with zero dependencies
  
<h1 align="center">
  <img src="./alien.svg" width="36" alt=""> WebSec Atlas
</h1>

<p align="center">
  <strong>An interactive field guide to web, API, Android and iOS security.</strong><br>
  Read a lesson, change one input and see why the outcome changes.
</p>

<p align="center">
  <a href="https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/"><strong>Live demo</strong></a> &nbsp;·&nbsp;
  <a href="https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#checks">Test cases</a> &nbsp;·&nbsp;
  <a href="https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#labs">Playground</a> &nbsp;·&nbsp;
  <a href="#run-locally">Run locally</a>
</p>

![WebSec Atlas pixel art of a developer overlooking a purple city skyline at night](./city.png)

<p align="center">
  <strong>128 lessons</strong> &nbsp; · &nbsp; <strong>601 test cases</strong> &nbsp; · &nbsp; <strong>8 interactive labs</strong> &nbsp; · &nbsp; <strong>136 references</strong>
</p>

## Try it in one minute

**A payment provider sends the same confirmation three times. How many orders should ship?**

Open the [payment confirmation lab](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#lab/7) and watch **Fulfillments queued** as you change the controls.

1. Leave **Browser message** set to **Payment successful**. With no verified provider event, the order stays on hold.
2. Set **Provider event** to **Payment captured** and **Delivery attempts** to **Three times**. The service queues one fulfillment.
3. Choose **Amount mismatch**. The provider reports ₹750 for an ₹800 order, so the service holds it for review.

The first decision checks whether the payment is valid. The second makes sure a retry cannot ship the order twice. That second property is called **idempotency**.

[Read the lesson](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#note/107) · [Edit the JSON exercise](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#practice/107)

## Explore the atlas

| If you want to… | Start here |
| --- | --- |
| Learn a concept | Browse [32 topics](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#home), from HTTP fundamentals to mobile privacy. Each lesson includes a worked example and a knowledge check. |
| Practice a decision | Compare the baseline and variation in [128 guided exercises](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#practice). Edit one field, predict the result and run the model locally. |
| Work through a syllabus | Follow [Basics](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#workbook) or [Advanced](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#workbook/advanced) and track 210 study items. |
| Review a security control | Open a [test case](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#checks) to see the expected behavior, evidence to review and a related exercise. |
| Check the underlying guidance | Browse the [reference library](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#resources) for standards, developer documentation and OWASP guidance. |

**Search tip** — Press <kbd>/</kbd>, <kbd>Ctrl</kbd> + <kbd>K</kbd> or <kbd>⌘</kbd> + <kbd>K</kbd> to search across the atlas. Try `JWT`, `CORS` or a case ID such as [API-023](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#checks/API-023).

### Checklist coverage

| Platform | Checks | Selected topics |
| --- | ---: | --- |
| [Web](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#checks/web) | 446 | Authentication, sessions, access control, input handling, payments |
| [API](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#checks/api) | 51 | SOAP, XML schemas, message integrity, replay protection, attachments |
| [Android](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#checks/android) | 54 | Exported components, app signing, local storage, backups, Firebase rules |
| [iOS](https://websec-atlas-rfr.relaxedmerit65.chatgpt.site/#checks/ios) | 50 | Keychain, app snapshots, universal links, analytics privacy |

Related checks can share a lesson. Checkmarks record study progress. All simulations use fictional data and run in the browser without sending requests to a target application.

## Run locally

Extract the ZIP or clone this repository, then open [`index.html`](./index.html) in a modern browser. Keep the files together. The app uses HTML, CSS and vanilla JavaScript with no build step or package installation.

For a consistent local address, run either command from the folder containing `index.html` with Python 3 installed.

**Windows**

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

**macOS or Linux**

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. Press <kbd>Ctrl</kbd> + <kbd>C</kbd> in the terminal to stop the server.

> [!TIP]
> Lessons, exercises, artwork and fonts are bundled for offline use. External reading links need internet access. The browser stores progress, bookmarks and personal notes separately for each site address. Use **Progress and settings → Export notes** to save your journal as Markdown before clearing browser data.

## Project guide

| Files | Purpose |
| --- | --- |
| [`index.html`](./index.html) · [`app.js`](./app.js) | Page structure, navigation, search, quizzes and saved progress |
| [`notes.js`](./notes.js) · [`workbook.js`](./workbook.js) · [`supplement.js`](./supplement.js) | Lesson content, study paths and additional platform topics |
| [`cases.js`](./cases.js) · [`practice.js`](./practice.js) | Sample inputs, decision rules, comparisons and retests |
| [`labs.js`](./labs.js) | Interactive simulations and controls |
| [`checklist.js`](./checklist.js) · [`checklist.css`](./checklist.css) | Test cases, platform filters and checklist layout |
| [`resources.js`](./resources.js) | Reference directory |
| [`style.css`](./style.css) · [`icons.js`](./icons.js) | Responsive layout, animation and pixel art |

### Contributing

Found an unclear explanation or a missing case? Open an issue with the lesson title or case ID, the expected behavior and a supporting reference. Use fictional examples and leave private data out of reports.

When adding lessons, preserve existing IDs so bookmarks and progress still resolve. Run both exercise presets, check the linked note and confirm that the new entry appears in search.

---

Built with [Inter](./Inter-OFL.txt) and [Space Grotesk](./SpaceGrotesk-OFL.txt). Both font licenses are included in the repository.
