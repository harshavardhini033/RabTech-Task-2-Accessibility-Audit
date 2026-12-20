RabTech Task 2 – Accessibility Audit

Project Overview

This project focuses on conducting an accessibility baseline audit of a public-facing website using Google Lighthouse and manual keyboard-only navigation.

The audit identifies accessibility barriers, evaluates their impact on users, and provides remediation recommendations to improve accessibility and usability.

Audited Website: W3C Before (Inaccessible) Demo
Website URL: https://www.w3.org/WAI/demos/bad/before/home.html
Audit Tool: Google Chrome Lighthouse
Accessibility Score: 50/100
Manual Testing: Keyboard-only navigation

Objectives

- Evaluate the website's accessibility using Google Lighthouse.
- Perform manual keyboard-only navigation testing.
- Identify accessibility and architecture-related issues.
- Document issues with severity, impact, and remediation recommendations.
- Create a monorepo-style project structure.
- Document architecture, folder responsibilities, and local setup instructions.

Technologies and Tools Used

- HTML5
- Google Chrome
- Google Lighthouse
- Visual Studio Code
- Git and GitHub
- Keyboard-only navigation testing

Accessibility Audit Results

The Lighthouse accessibility audit recorded a score of 50/100.

Seven accessibility findings were documented:

No.| Accessibility Issue| Severity
1| Images Do Not Have Alternative Text| High
2| Select Elements Do Not Have Associated Labels| High
3| Links Do Not Have Discernible Names| High
4| Insufficient Colour Contrast| High
5| HTML Element Does Not Have a Language Attribute| Medium
6| Touch Targets Do Not Have Sufficient Size or Spacing| Medium
7| Document Does Not Have a Main Landmark| Medium

Each finding includes:

- Issue description
- Severity
- User impact
- Remediation recommendation
- Supporting evidence

Keyboard Navigation Testing

Manual keyboard-only navigation was performed using the Tab key.

Observed Results:

- Interactive links and controls were reachable using the Tab key.
- Visible focus indicators were observed.
- Basic keyboard navigation was working during the manual check.

Refer to the "Evidence" folder for supporting screenshots.

Architecture and Folder Responsibilities

This project follows a monorepo-style structure.

- Client: Contains the frontend entry point ("index.html").
- Server: Contains server-side responsibilities, current status, and future scope documentation.
- Docs: Contains the accessibility audit report and architecture documentation.
- Test: Contains testing checklist, testing methods, test environment, and test status information.

Refer to "docs/architecture.md" for detailed architecture boundaries, local setup, and the first vertical feature slice.

Local Setup Instructions

1. Clone or download this GitHub repository.
2. Open the project folder in Visual Studio Code.
3. Navigate to the "client" directory.
4. Open "index.html" in a web browser.
5. Refer to the "docs" directory for audit and architecture documentation.
6. Refer to the "test" directory for testing information.

No additional package installation is required to view the static HTML entry point.

First Vertical Feature Slice

The first documented feature slice focuses on the accessibility audit workflow.

1. Client: Provides the frontend entry point through "client/index.html".
2. Server: Documents server-side responsibilities and the planned processing boundary.
3. Documentation: Records accessibility findings and remediation recommendations.
4. Testing: Documents testing methods, checklist, and results.

This demonstrates how the project separates its responsibilities across the monorepo structure.

Evidence and Documentation

The repository includes:

- Completed Accessibility Audit Report (DOCX).
- Accessibility audit documentation (Markdown).
- Architecture documentation.
- Lighthouse accessibility score screenshot.
- Seven accessibility issue evidence screenshots.
- Keyboard Tab navigation screenshot.
- Project structure and setup documentation.

Future Improvements

- Implement the documented accessibility remediation recommendations.
- Improve semantic HTML and accessible form controls.
- Enhance keyboard navigation and focus management.
- Add automated accessibility testing.
- Expand the client and server implementation.
- Perform a follow-up Lighthouse audit.

Conclusion

This project establishes an accessibility baseline for the selected public-facing website and documents seven accessibility findings through Lighthouse and manual keyboard testing.

It also provides a monorepo-style project skeleton with separate client, server, documentation, and testing directories.

The audit findings, evidence, architecture documentation, and recommendations provide a foundation for future accessibility improvements.

References

- "W3C Web Accessibility Initiative" (https://www.w3.org/WAI/)
- "Web Content Accessibility Guidelines (WCAG)" (https://www.w3.org/WAI/standards-guidelines/wcag/)
- "Google Lighthouse Documentation" (https://developer.chrome.com/docs/lighthouse/)

---

RabTech Academy – Task 2
Accessibility Baseline & Repository Architecture Audit
