---
name: automation-feasibility-analyzer
description: Analyze any website to determine what can and cannot be automated. Provides detailed breakdowns of automatable vs. non-automatable functionalities with clear technical and UX-based reasons. Use when: analyzing website automation, test automation feasibility, RPA planning, or determining if a web task can be handled by an agent.
---

# Automation Feasibility Analyzer

This skill helps you provide a high-fidelity analysis of a website's automation potential.

## Analysis Workflow

1.  **Reconnaissance**: Use `read_url_content` or `browser_subagent` to explore the site's structure.
2.  **Functionality Mapping**: Identify key user journeys (Login, Search, Checkout, Form Submission, etc.).
3.  **Feasibility Scoring**: For each journey, determine if it can be automated using standard tools (Playwright, Puppeteer).
4.  **Constraint Identification**: Reference [automation-constraints.md](references/automation-constraints.md) to identify specific blockers for non-automatable parts.

## Reporting Template

When providing an analysis to the user, use the following structure:

### 1. Executive Summary
- **Overall Feasibility**: (High/Medium/Low)
- **Primary Tool Recommendation**: (e.g., Playwright)

### 2. Automatable Functionalities (Green List)
- **[Feature Name]**: Briefly explain why it's easy to automate.
- **[Feature Name]**: Note any specific selectors or patterns that would work.

### 3. Non-Automatable or High-Risk Functionalities (Red List)
| Functionality | Reason for Constraint | Technical Detail |
| :--- | :--- | :--- |
| **Payment Gateway** | Anti-fraud / 3DS | Triggers reCAPTCHA or phone verification. |
| **Biometric Auth** | Hardware Requirement | Requires physical FaceID/Fingerprint. |
| **Canvas Drawing** | No DOM Selectors | Content is rendered as a bitmap. |

### 4. Mitigation Strategies (Yellow List)
For items that are "difficult" but not "impossible", suggest:
- **API Integration**: "Automate via backend API instead of UI."
- **Human-in-the-loop**: "User handles the CAPTCHA, agent handles the rest."
- **Wait Strategies**: "Use advanced auto-waiting for dynamic components."

## Critical Advice
- **Do not guess**: If you are unsure about a CAPTCHA, use `browser_subagent` to visit the site and confirm.
- **Be Specific**: "It can't be automated" is bad. "It uses a cross-domain iframe which prevents selector injection" is good.
- **Check for Anti-Bot**: Look for `_cf_bm` (Cloudflare) or similar cookie/headers in browser logs if possible.
