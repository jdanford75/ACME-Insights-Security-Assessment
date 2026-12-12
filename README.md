# ACME Insights — Web Application Security Assessment

**Academic security assessment | November 2026 | Jack W. Danford Jr.**

**CSIS-3333 capstone grade:** 400/400 (100%)

## Overview

I assessed an intentionally vulnerable web application supplied for an Austin Community College cybersecurity capstone. The fictional client, ACME Insights, needed a plain-language assessment of browser-accessible information and search-input handling before considering comparable functionality for sensitive use.

**Scope:** A local instructional environment only. This was not a production penetration test or an assessment of a real business. The instructor-provided application and challenge materials are not redistributed here.

## Work performed

- Prepared an Ubuntu-based local testing environment with a Vite frontend, Java service, and PostgreSQL in Docker.
- Used Firefox Developer Tools to examine browser storage, document content, application routes, form properties, and search-field behavior.
- Documented nine challenge-code discovery paths, grouped by common weaknesses rather than claiming nine independent vulnerability classes.
- Reproduced JavaScript execution through unsafe handling of search input in the test browser, consistent with a DOM-based cross-site scripting issue. Cross-user delivery and persistence were **not** established.
- Used OWASP ZAP for passive traffic analysis and `curl` to corroborate missing response security headers on the local development server.
- Developed qualitative risk assessments, business-impact explanations, recommended controls, proposed owners, and verification criteria.

## Tools and concepts

| Tools | Security concepts |
| --- | --- |
| Firefox Developer Tools | Client-side exposure, DOM, browser storage, input handling |
| OWASP ZAP (passive analysis) | HTTP traffic, alerts and evidence validation |
| curl | Independent HTTP header verification |
| Ubuntu, Docker Compose, npm, Gradle | Local test environment preparation |
| OWASP Top 10 | Vulnerability classification and remediation priorities |

## Findings at a glance

| Area | Observed result | Proposed corrective direction |
| --- | --- | --- |
| Client-delivered values | Challenge markers recoverable from storage, page content, routes, metadata, or form values | Do not rely on hiding or encoding browser-delivered information for confidentiality |
| Diagnostics | Client-side debug content and query-controlled output | Remove unnecessary diagnostic content and validate release artifacts |
| Search rendering | JavaScript executed from a crafted input in the local browser | Render ordinary input as text; validate the fix with normal and adversarial test cases |
| Development-server headers | Local response lacked selected security headers in ZAP and `curl` checks | Review appropriate headers in the intended deployment configuration |

**Assessment judgment:** Moderate overall risk in the supplied local exercise, driven by unsafe search rendering and repeated browser-content exposure. The nine discovery records individually had limited observed disclosure impact.

## Limitations and integrity

- This was a bounded academic exercise on a local application; no production customer impact was demonstrated.
- No verified data theft, backend compromise, unauthorized third-party access, or deployed exploit was claimed.
- Passive ZAP alert categories were **not** treated as confirmed independent vulnerabilities.
- Proposed remediation was not implemented or independently retested during the assessment.
- Specific challenge flags, instructor-owned application code, and screenshots disclosing challenge answers are intentionally omitted from this public-facing summary.
- AI assistance was used for source interpretation and report editing; I gathered and documented the runtime observations.

## What I learned

A defensible assessment separates observations from assumptions, reproduces the behavior, records limitations, and gives stakeholders testable corrective actions. It also explains technical weaknesses in terms of decisions that business and application owners can make.

*Supporting complete academic report and original evidence are retained privately, subject to course-sharing rules.*
