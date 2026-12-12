# Qadam — Uzbek, step by step

A mobile-first prototype using standard Latin-script Uzbek. No npm dependencies. Requires Node.js 20 or newer.

## Run locally

```sh
npm start
```

Visit http://localhost:3000. Starter reading, grammar and spaced repetition work without an API key. To enable the AI tutor, personalized reading and contextual word lookup:

```sh
export OPENAI_API_KEY='your-key'
export QADAM_PASSWORD='choose-a-long-unique-password'
# Optional: export OPENAI_MODEL='gpt-4.1-mini'
npm start
```

The API is disabled unless both OPENAI_API_KEY and QADAM_PASSWORD are configured. Sign in with username qadam and your chosen password. A server-wide limit of 12 AI requests per minute applies. Your key stays on the server. API use is billed separately by the provider. Do not deploy publicly with this key without adding authentication, per-user quotas and rate limiting. Set environment variables in your host's secret manager; never commit your key. For a hosted deployment, run `npm start` with `PORT` supplied by your host. Use HTTPS to enable installable/offline behavior.

## Features

- AI tutor with adjustable corrections, scenarios, English translations and one-tap vocabulary saving.
- Six original sample passages across A1–C1, comprehension questions, click-to-gloss vocabulary and generated passages. Unknown words require the AI or manual definition.
- 15 starter cards, custom cards, editing, deletion, deck search and a four-button SM-2-inspired review algorithm; TSV export for Anki (map columns to front, back, example, breakdown).
- 18 starter grammar lessons with examples and one-question checks; a curriculum outline rather than a complete course.
- The tutor and generated readings share saved vocabulary and completed grammar. Learner-selected level, plus next-level reading; automatic proficiency assessment is not implemented.
- Local browser storage and JSON backup export; no account, multi-device sync or restore interface yet.

## Language content and next steps

Original starter material, approximate CEFR levels, not reviewed by a native-speaking editor. AI may produce inaccurate morphology or unnatural expressions. Before launching, commission native-speaker review, a full curriculum and a graded lexicon. Add pronunciation and audio, a placement test, multi-device accounts, a larger reviewed reading library, and more robust review scheduling (e.g. FSRS).

Reference reading for grammar: https://wakari.pro/en/grammar and https://www.uztili.com/uzbek-grammar?lang=en. OpenAI integration: https://developers.openai.com/api/docs/guides/structured-outputs.

Working name Qadam means step; trademark availability has not been checked.
