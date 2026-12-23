# AI-103 practice page — design

**Date:** 2026-11-05
**Goal:** A single-file practice app for Microsoft exam AI-103 *Developing AI Apps and Agents on Azure*, modelled on
`../practice-ai-102/index.html`, with questions organised by the official study guide's "Skills at a glance".

## Study guide (skills measured as of April 16, 2026)
Source: https://learn.microsoft.com/en-gb/credentials/certifications/resources/study-guides/ai-103

| Topic id | Skill area | Weight | Status |
|---|---|---|---|
| plan-and-manage | Plan and manage an Azure AI solution | 25–30% | 125 questions (ids 121–150, 186–195, 316–395, 416–420) |
| genai-agentic | Implement generative AI and agentic solutions | 30–35% | 150 questions (ids 196–315, 421–450) |
| computer-vision | Implement computer vision solutions | 10–15% | 61 questions (ids 1–40, 151–165, 410–415) |
| text-analysis | Implement text analysis solutions | 10–15% | 66 questions (ids 41–80, 166–185, 404–409) |
| information-extraction | Implement information extraction solutions | 10–15% | 48 questions (ids 81–120, 396–403) |

The first iteration covers the three areas the user asked to start with. The home screen lists all five in official
order so the remaining two can be filled in later without touching the app code.

## Sources
Learning paths referenced by course AI-103T00 and the study guide's "Study resources":
- Develop computer vision solutions with Microsoft Foundry — `/training/paths/develop-computer-vision-with-foundry/`
- Develop natural language solutions in Azure — `/training/paths/develop-language-solutions-azure-ai/`
- Extract insights from visual data on Azure — `/training/paths/insight-visual-data/` (Content Understanding,
  Document Intelligence, Azure AI Search knowledge mining)
- Product docs for bullets not covered by Learn modules (image edits, Sora 2, Content Safety / Prompt Shields,
  sentiment, structured outputs, custom speech, vector/hybrid/semantic search, OCR and Content Understanding skills).

The exact allowed URL set per topic lives in `build/url-list.json`; every question's `source.url` must be in it.

## Pipeline
```
build/url-list.json        allowed sources per topic
build/AUTHORING-BRIEF.md   rules for question authors (grounding, schema, type mix, naming)
build/chunk-<topic>.json   40 questions per topic (24 mc_single, 6 mc_multi, 5 sequence, 5 hotspot)
build/chunk-<topic>-<skill>.json   focused top-up chunks for one study-guide sub-area (see below)
build/validate.js          schema + id range + source whitelist check per chunk
build/assemble.js          merges chunks -> build/questions.json and injects into build/template.html -> index.html
build/smoke.js             headless Chrome: renders and auto-answers every question through the real DOM code
```
Rebuild: `node build/assemble.js && node build/smoke.js`.

## App
Same architecture as the AI-102 page: Tailwind CDN, three views (home / practice / results), four question types,
per-question Learn attribution, localStorage progress (`ai103-practice-v1`), wrong-answer queue, weighted mixed mode.
Additions over AI-102: "Unanswered only" mode, topic badge on each question, pass-line hint on results, placeholder
cards for topics without questions.

### Session resume (2026-11-30)
The running session (mode, shuffled queue, cursor, score) is stored under `session` in the same localStorage entry as
the results. Reopening the page lands on the question that was next; after "← Back" it lands on the home screen, which
shows a "Continue where you left off" card. Only one session is kept: starting another mode replaces it, finishing or
"Reset progress" clears it. Half-made selections on the current question are not stored.

## Score-report top-up (2026-11-17)
The 13 November 2026 score report (687 / 700) named three weakest skills. Each got a focused top-up chunk, grounded in
Learn pages fetched on the day; the new source URLs are in the `docs` arrays of `build/url-list.json`.

| Score-report skill | Topic | Before | Added | Chunk |
|---|---|---|---|---|
| Implement responsible AI across generative AI and agentic systems | plan-and-manage | 0 | 40 (ids 121–150, 186–195) | `chunk-plan-and-manage-responsible-ai.json`, `-2.json` |
| Implement responsible AI for multimodal content | computer-vision | 9 (ids 20, 32–39) | 15 (ids 151–165) | `chunk-computer-vision-responsible-ai.json` |
| Implement speech solutions | text-analysis | 14 (ids 42, 64, 65, 70–80) | 20 (ids 166–185) | `chunk-text-analysis-speech.json` |

`build/validate.js` takes an optional fifth argument, a JSON array of extra allowed URLs, so a chunk can be authored
before its sources are merged into `url-list.json`.

### Weak areas only mode
Questions that drill one of the three score-report skills carry an optional `skill` field
(`responsible-ai-genai`, `responsible-ai-multimodal`, `speech`); `WEAK_SKILLS` in `build/template.html` holds the
titles and `build/validate.js` rejects unknown values. The home screen shows a "Weak areas only" card with one button
for all 101 tagged questions and one per skill. A weak-area session is shuffled and then ordered unanswered first,
previously wrong second, previously correct last. Tagged questions show a "weak area" badge in every mode.

## Coverage gap fill (2026-12-04)
Two areas had no questions: all of genai-agentic, and the three non-responsible-AI sub-areas of plan-and-manage. Five
40-question chunks (24 mc_single, 6 mc_multi, 5 sequence, 5 hotspot each) now cover every study-guide bullet, grounded
in Learn modules and Foundry / Agent Framework / Azure AI Search docs fetched on the day (merged into `url-list.json`).

| Study-guide sub-area | Topic | Ids | Chunk |
|---|---|---|---|
| Build generative applications by using Foundry | genai-agentic | 196–235 | `chunk-genai-agentic-generative.json` |
| Build agents by using Foundry | genai-agentic | 236–275 | `chunk-genai-agentic-agents.json` |
| Optimize and operationalize generative AI systems | genai-agentic | 276–315 | `chunk-genai-agentic-optimize.json` |
| Choose Foundry services + Set up AI solutions in Foundry | plan-and-manage | 316–355 | `chunk-plan-and-manage-services-setup.json` |
| Manage, monitor, and secure AI systems | plan-and-manage | 356–395 | `chunk-plan-and-manage-operations.json` |

Foundry visual workflows retired on 1 December 2026, so agent-workflow questions target Microsoft Agent Framework
workflows instead of the designer/Power Fx material still in the Learn module.

## Study-guide recheck (2026-12-07)
The live study guide still shows "Skills measured as of April 16, 2026" with an unchanged outline (page refreshed
2026-11-30, no change log). A per-bullet sweep found six thinly covered bullets; four small top-up chunks fill them,
grounded in Learn pages fetched on the day (added to the `docs` arrays of `url-list.json`).

| Gap | Topic | Ids | Chunk |
|---|---|---|---|
| Ingest and index audio and video (Content Understanding audio/video analyzers, limits, RAG push to AI Search) | information-extraction | 396–403 | `chunk-information-extraction-av-ingest.json` |
| Customize outputs for domain tasks; detect tone | text-analysis | 404–409 | `chunk-text-analysis-domain-tone.json` |
| Captions for single/multiple images; locate regions and segments in video | computer-vision | 410–415 | `chunk-computer-vision-captions-regions.json` |
| Explanation tooling (tagged `responsible-ai-genai`); monitor drift | plan-and-manage | 416–420 | `chunk-plan-and-manage-explain-drift.json` |

The Azure AI Search Content Understanding skill does not accept audio or video, so audio/video grounding goes through
application code that calls the analyzer and pushes results into the index (question 397).

## Generative AI and agents, set 6 (2026-12-23)
30 questions (ids 421–450, `chunk-genai-agentic-set6.json`: 19 mc_single, 4 mc_multi, 3 sequence, 4 hotspot) fill set 5
up to 25 and add a full set 6. They use Learn pages that no earlier question in this topic cited: code models, prompt caching,
predicted outputs, JSON mode, embeddings limits and DPO; hosted agents, browser automation, computer use, structured
inputs, web and SharePoint grounding, agent-as-tools and compaction; tool, composite and custom evaluators, Prompt
Optimizer, cluster analysis, external agents and Magentic plan review.

In the earlier questions the correct mc_single option is the longest one about 60% of the time, which gives answers away.
This chunk spreads the length of the correct option instead; keep doing so in new chunks.
