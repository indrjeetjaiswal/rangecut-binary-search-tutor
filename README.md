# RangeCut — Binary Search Learning Companion

RangeCut is an interactive Binary Search tutor built for **The AI Learning Companion — Teach, Don't Tell** challenge. It guides learners step by step to trace target `31` in `[3, 8, 12, 17, 23, 31, 38, 42, 56]` rather than handing out direct answers.

## Tech Stack & Architecture
- **Frontend:** Plain HTML, CSS, and JavaScript with an interactive `low` / `mid` / `high` range visualizer.
- **Backend Proxy:** Node.js + Express (`server.js`) calling the Gemini API via server-side `GEMINI_API_KEY`.
- **Fallback:** Clearly labelled rule-based fallback (`fallbackUsed: true`) only when the AI provider is unconfigured or unavailable.

## Interaction Flow & Limits
- Maximum **3 learner turns** per run (empty, off-topic, and prompt-injection messages consume a turn without counting as a hint).
- Maximum **2 progressive hints** and **1 neutral clarifying question** (if a clarifying question is used in Turn 1, at most 1 hint is allowed in the run).
- Explicit **Show Solution** or reaching Turn 3 without completion reveals the worked trace (`mid` sequence `4, 6, 5`, index `5`, `3` middle elements inspected).
- End-of-run summary displays **Demonstrated Understanding**, **Developing**, or **Getting Started**, one tailored next step, and **Start New Run** to reset state.

## Local Setup & Testing
1. Install dependencies: `npm install`
2. Set `GEMINI_API_KEY` in your environment (do not commit `.env`).
3. Start server: `npm start` (or deploy to a free Node/serverless host with no login required).
4. Run unit checks: `npm test`

## Known Limitations
- Grounded on the supplied Binary Search Concept Card and practice array; optional code-sandbox execution is not included.
