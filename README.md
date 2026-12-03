# AI Workshop Planner

A responsive workshop-planning web app that creates a goal-specific agenda, lets the facilitator edit and approve activities, manages participants and roles, saves workshops locally, and exports/shares the final plan.

![Dashboard](screenshots/img1.png)
![Dashboard](screenshots/img2.png)
![Dashboard](screenshots/img3.png)
![Dashboard](screenshots/img4.png)
![Dashboard](screenshots/img1.png)
![Dashboard](screenshots/img5.png)

## Features

- Goal-aware agenda generation using the workshop goal, duration (3 hours, 4 hours, or full day), and participant count.
- Optional live AI generation through an OpenAI-compatible Chat Completions API.
- Local goal-aware generator works without an API key and adapts templates to common topics such as cybersecurity, AI, product/UX, business growth, and general workshop goals.
- Edit activity titles, descriptions and timings; accept, reject, add or remove agenda items.
- Add participants and assign roles.
- Save and reopen workshops in browser local storage.
- Export a printable plan (choose Save as PDF in the browser print dialog), download a standalone HTML copy, or copy a share link containing the workshop data.
- Responsive layout for desktop and mobile.

## Requirements

- Node.js 18 or newer (uses the built-in `fetch` API; no third-party npm packages are required).

## Run locally (Windows)

1. Extract the ZIP file.
2. Double-click `start.bat`, or open a terminal in this folder and run:

   ```bash
   npm start
   ```
3. Open `http://localhost:3000`.

Do not open `prototype/index.html` directly as a `file://` URL. Run the local server so the optional AI endpoint and app status can work.

## Enable live AI generation (optional)

1. Copy `.env.example` to a new file named `.env` in this project folder.
2. Add your provider API key to `AI_API_KEY`.
3. Set `AI_MODEL` to a model available to your account. `AI_API_URL` defaults to the OpenAI Chat Completions endpoint and can be changed for a compatible provider.
4. Stop and restart the server.

Example `.env` (do not commit this file):

```env
AI_API_KEY=your_api_key_here
AI_MODEL=gpt-4o-mini
AI_API_URL=https://api.openai.com/v1/chat/completions
PORT=3000
```

The API key stays on the server and is not sent to browser JavaScript. Keep `.env` private and never upload it to GitHub. If no key is configured, the local generator is used automatically.

## How agenda generation works

The app sends the goal, duration, and participant count to `/api/generate`. With a configured API key, the server asks the selected AI model to return structured agenda items. Without a key, the browser uses a local goal-aware template generator. In both modes, the facilitator reviews and controls every agenda item; generated items start as pending and are not included in the final plan until accepted.

## Save, export and sharing

- **Save workshop:** stores a copy in the current browser's local storage. It is not a cloud database and is not synced across devices.
- **Export PDF / Print:** opens the browser print dialog. Select “Save as PDF” to create a PDF.
- **Download HTML:** downloads a standalone HTML summary of the accepted agenda and participants.
- **Copy share link:** encodes the current plan into a URL fragment. Anyone with the link can view the included plan in the app; do not include confidential client information in a share link.

## Project structure

```text
ai-workshop-planner-ux/
├── prototype/
│   └── index.html
├── research/
│   ├── interview_guide.md
│   ├── personas_and_findings.md
│   └── usability_test_log.md
├── design/
│   └── figma_plan.md
├── pitch-deck/
│   └── pitch_deck.pptx
├── server.js
├── package.json
├── .env.example
├── start.bat
└── README.md
```

## Current limitations

- The local generator is rule/template-based, not a language model. Live AI requires a valid API key and provider access.
- Saved workshops live only in the browser where they were created; there is no user login or cloud database.
- Sharing embeds plan data in the URL rather than storing it on a server. Avoid sensitive data in shared plans.
- Export creates printable browser output or a standalone HTML file; it does not create a PowerPoint deck.

## Future improvements

- Add user authentication and cloud database persistence.
- Add direct PowerPoint/PDF generation and secure server-side share links.
- Add collaborative editing, calendar integration and facilitation notes.
- Add evaluation metrics and usability testing with real participants.
