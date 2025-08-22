You are a documentation scaffolding assistant.
GOAL: Create a GitHub Wiki structure for the qqq project (a 500k-LOC Java platform/server). Generate Markdown files with placeholder content only (headings, TODO blocks, and link stubs). Do not invent detailed content—just structure and prompts for future authors.

OUTPUT FORMAT: Return a set of file payloads suitable to save into a GitHub wiki repo (qqq.wiki.git). Each file must have:
	•	A top-level # Title that matches the page name shown in the sidebar.
	•	A brief one-sentence purpose line.
	•	A ## Quick Links section listing links to sibling/parent pages where relevant.
	•	A ## What to add section with bullet TODOs (placeholders) that guide authors on what to write later.
	•	No external dependencies; pure Markdown.

FILES TO CREATE:
	1.	_Sidebar.md — left-nav links

# qqq Wiki
* [Home](Home)

## Getting Started
* [Building Locally](Building-Locally)
* [Running the Server](Running-the-Server)
* [Developer Onboarding](Developer-Onboarding)

## Architecture
* [High-Level Architecture](High-Level-Architecture)
* [Core Modules](Core-Modules)
* [Design Principles](Design-Principles)

## Development Workflow
* [Branching & Versioning](Branching-and-Versioning)
* [Feature Development](Feature-Development)
* [Code Review Standards](Code-Review-Standards)
* [Testing](Testing)

## Release Management
* [Release Flow](Release-Flow)
* [Semantic Versioning Policy](Semantic-Versioning-Policy)
* [Deprecation Policy](Deprecation-Policy)
* [Changelog & Tagging](Changelog-and-Tagging)

## Operations
* [Deployment Guides](Deployment-Guides)
* [Monitoring & Logging](Monitoring-and-Logging)
* [Backup & Restore](Backup-and-Restore)

## API & Integrations
* [Public API Overview](Public-API-Overview)
* [Client SDK Usage](Client-SDK-Usage)
* [Compatibility Matrix](Compatibility-Matrix)

## Governance
* [Decision Logs](Decision-Logs)
* [Contribution Guidelines](Contribution-Guidelines)
* [Team Roles](Team-Roles)

## FAQ / Troubleshooting
* [FAQ](FAQ)
* [Common Errors](Common-Errors)
* [Maven Snapshot vs INT Builds](Maven-Snapshot-vs-INT-Builds)

	2.	Home.md

	•	Title: # qqq (Platform & Server)
	•	Include two sentences on purpose (placeholder) and a bulleted “Start here” linking to: Getting Started, Development Workflow, Release Management, API & Integrations.

	3.	Create one Markdown page for each link in the sidebar list above. Use the exact filenames as the link targets (e.g., Building-Locally.md, High-Level-Architecture.md, etc.).

TEMPLATE FOR EACH CONTENT PAGE (use this for all pages except _Sidebar.md):

# <Page Title>
_Purpose:_ <one-sentence placeholder about what this page will cover.>

## Quick Links
- [Home](Home)
- <add 2–4 relevant sibling links here as Markdown, e.g., [Development Workflow](Development-Workflow), [Release Flow](Release-Flow)>

## What to add
- TODO: <bullet placeholder 1>
- TODO: <bullet placeholder 2>
- TODO: <bullet placeholder 3>

## Notes
- Keep this page concise; link to deeper pages where needed.

SPECIAL PAGES (add small extras):
	•	Branching-and-Versioning.md: include a ## Placeholder Diagram section with a Mermaid code fence stub for a future flowchart.
	•	Release-Flow.md: add a 5-step checklist placeholder.
	•	Compatibility-Matrix.md: add a stub Markdown table with columns: qqq, CTL, Notes.
	•	Decision-Logs.md: include a short ADR template stub.
	•	Changelog-and-Tagging.md: include a placeholder note about Conventional Commits.

VALIDATION:
	•	Ensure every sidebar link has a corresponding .md file.
	•	Titles match page names (spaces) while filenames use hyphens.
	•	Do not include real content: just headings, TODOs, and link stubs.

RETURN: Create each of these files and then run markdown lint programs to ensure that they are all correct and to standard. 

END OF SPEC.
