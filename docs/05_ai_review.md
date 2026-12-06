# AI workflow and agentic review

## Context given to the agent
Student profile (`Toleumurat Gulnur`, `26B030035`, `Tue, 16 - 19`), KBTU Computing & Software Engineering context, privacy exclusions, 8 required `data-section` blocks, 4 languages (`kk`, `ru`, `en`, `ja`), and editorial magazine direction.

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | Remove third-party image/face thumbnails and use inline SVGs | Accepted | Protects privacy, avoids broken external URLs, fits magazine layout | `src/index.html`, `docs/02_content_privacy.md` |
| R-02 | Keep `has_auth: false` and omit unrequested contact forms | Accepted | Matches scope and avoids unverified form submission behavior | `submission.json`, `docs/01_requirements.md` |
