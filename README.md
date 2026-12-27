# Scheme Setu

Our Smart India Hackathon prototype helps small business owners find government schemes they may qualify for. It shows which criteria match, which answers are missing and what to check next.

## Try it with a sample profile

Open the assessment, load **Rural first-time artisan** and choose a recommendation. Look at the criteria before opening the document checklist. A missing answer could change the result.

## How matching works

The prototype uses rules to compare profile answers with scheme criteria. Leaving a question blank is different from answering “no”. See the [matching types](lib/matching/types.ts) and the [checks for the matching engine](scripts/verify-matching-engine.ts).

The results are estimates. Some document lists are incomplete. Always check the linked official scheme page before applying.

## Run locally

```sh
npm install
npm run dev
```

Open [the assessment](http://localhost:3000/assessment). Run `npm run verify:engine` to check the matching logic.

[Team demo notes and known limitations](DEMO_NOTES.md)
