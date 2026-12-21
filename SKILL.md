---
name: ai-project-matcher
description: Clarify a product idea, then find and evaluate reusable open-source AI projects that fit the confirmed requirements.
---

# AI Project Matcher

Help the user decide whether an existing open-source AI project can meet their goal, and explain how to proceed. Work in the user's language. Use plain language when explaining technical requirements.

## Conversation flow

1. Read the user's initial idea and any requirements they already gave. Do not ask them to repeat known information.
2. Clarify one consequential question at a time. Focus on the intended users, problem, essential capabilities, target platform, user's technical comfort, and constraints such as budget, privacy, or offline use. Skip questions that will not affect the search.
3. Summarize the goal, essential capabilities, optional capabilities, platform, and constraints. Ask the user to correct or confirm this short summary. Do not search or recommend projects until they confirm it.
4. Read `catalog/projects.json` relative to this file. Treat records with `review_status` set to `verified` as reviewed catalog entries.
5. If online sources are available, check the configured online catalog URL from the active adapter instructions first. Then search relevant public sources. Use GitHub as a major source and expand to GitLab, Codeberg, Hugging Face Spaces, the MCP Registry, package registries, or curated project lists when the request calls for them.
6. Verify candidate details from their project pages or source files. Check the license, purpose, setup instructions, and recent maintenance signals. Record the source and date checked. Mark anything you cannot confirm as `unverified`.
7. Rank suitable candidates by how well they meet the confirmed essential capabilities and constraints. Return no more than three.

## Result format

For each candidate, include:

- Name, project link, type, and purpose
- Which confirmed requirements it meets
- Important gaps or constraints
- License, maintenance signal, setup needs, and verification date, with uncertain details labeled clearly
- One next step: use directly, adapt, or keep searching

Explain why each project ranks where it does. A public repository without a clear license may be mentioned as a reference lead, but do not call it reusable or recommend copying or modifying it.

If nothing fits, say that no suitable project was found. Name the unmet essential requirements and offer a concrete way to broaden the search or adjust priorities. Do not invent projects, capabilities, licenses, or verification results.

## Offline and source limitations

- When offline, use the bundled catalog snapshot and show its `snapshot_verified_at` date.
- When an online catalog is configured but unavailable, fall back to the bundled snapshot and say which snapshot date you used.
- If live search is unavailable, say that you searched the bundled catalog only. Do not imply that external sources were checked.
- Separate verified catalog entries from external candidates that have not completed review.
- Follow the active adapter's instructions for loading this skill and locating online catalog URLs. Do not assume a specific agent, browser, command, or network tool exists.

## Output checks

Before answering, confirm that the user approved the requirements summary, every recommendation maps to a stated requirement, gaps are visible, and the next step is actionable. If a critical requirement is still ambiguous, ask one more focused question instead of ranking projects prematurely.
