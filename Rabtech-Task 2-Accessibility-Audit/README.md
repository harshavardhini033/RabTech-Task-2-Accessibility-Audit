# RabTech Task 2 - Accessibility Baseline & Repository Architecture Audit

## Project Overview
This project focuses on conducting an accessibility audit of a public website and creating a structured monorepo-style project skeleton.

## Objectives
- Perform a website accessibility audit using Google Lighthouse.
- Test keyboard-only navigation.
- Identify and document five accessibility issues.
- Create a monorepo structure.
- Document project architecture and testing procedures.

## Audited Website
https://www.w3.org/WAI/demos/bad/before/home.html

## Audit Summary
- Lighthouse Accessibility Score: 50
- Keyboard navigation manually tested.
- Five accessibility issues identified and documented.

## Key Accessibility Findings
1. Images missing alternative text.
2. Form controls missing associated labels.
3. Links without discernible names.
4. Insufficient colour contrast.
5. Missing HTML language attribute.

## Project Structure

- `client/` – Frontend starter page.
- `server/` – Backend documentation and planned responsibilities.
- `docs/` – Accessibility audit report and architecture documentation.
- `test/` – Testing checklist and documentation.

## Architecture Tree

RabTech-Task-2-Accessibility-Audit/
│
├── client/
│   └── index.html
│
├── docs/
│   ├── accessibility-audit.md
│   └── architecture.md
│
├── server/
│   └── README.md
│
├── test/
│   └── README.md
│
└── README.md


## Technologies and Tools
- HTML5
- Visual Studio Code
- Google Chrome
- Google Lighthouse
- GitHub

## Local Setup
1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Navigate to the `client` folder.
4. Open `index.html` in a web browser.

## Documentation
- Accessibility Audit: `docs/accessibility-audit.md`
- Architecture: `docs/architecture.md`
- Testing: `test/README.md`

## Implementation Status
The monorepo starter structure and project documentation have been created. Backend/API functionality is planned for future development.