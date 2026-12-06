# GlucoGuide — Product Brief

**Status:** Working draft  
**Project:** LucidIntel  
**Product lead / website development:** Aisha  
**Last updated:** 6 December 2026

## 1. Problem to investigate

People may encounter diabetes education that is too technical, too long, difficult to access in their preferred language, culturally mismatched, or hard to evaluate for reliability. These are hypotheses to validate through interviews and research—not conclusions about all users in Kazakhstan.

## 2. Product hypothesis

A multilingual educational interface can help users understand selected, reliable information about type 2 diabetes by presenting:
- the original source text and its provenance;
- a plain-language explanation;
- carefully evidenced local context where appropriate;
- a translation in the selected language;
- visible AI-processing and human-review statuses.

## 3. Intended audiences to validate

1. Adults seeking understandable diabetes education for themselves or a family member.
2. Healthcare educators and professionals who explain diabetes information.
3. Student-led nonprofits and community organizations that distribute health education.

Do not assume one audience is primary until customer discovery supports that decision.

## 4. Core prototype journey

1. User chooses an educational topic.
2. User chooses country/context and preferred language independently.
3. User selects an audience/reading level if supported.
4. Interface displays the original source and its metadata.
5. Interface displays a simplified explanation and any adaptation/translation.
6. Interface displays source attribution, limitations, and separate AI/human review statuses.

## 5. Initial topic scope

- What is type 2 diabetes?
- Healthy eating (general education only)
- Physical activity (general education only)

## 6. Trust and review requirements

- Every substantive medical claim must be traceable to a credible source.
- Never invent citations, sources, reviewers, partnerships, or approval.
- AI processing is not medical review.
- Use explicit statuses such as Draft, AI processed, Expert review pending, and Expert approved.
- Only a qualified human reviewer can approve medical accuracy; approval applies to a specific content version.
- Preserve warnings, contraindications, quantities, and other clinically meaningful details from source material.
- Local food examples or cultural explanations require evidence and reviewer input.

## 7. Non-goals

The product must not diagnose, prescribe, recommend medication doses, provide individualized treatment plans, or replace a healthcare professional. Do not collect personal medical histories in the prototype.

## 8. Prototype pages

- Home
- Simplification Tool
- Resource Library
- Methodology & Safety
- Partners / Contact

## 9. Success criteria for the first prototype

- A user can complete the topic → country → language → result journey.
- Source attribution is visible and understandable.
- Demo content is unmistakably labelled as demo content.
- Review status cannot imply approval without a real reviewer decision.
- The interface works on mobile and supports keyboard navigation.
- No secret API keys or personal health data are stored in frontend code.

## 10. Open decisions

- Confirm exact backend endpoint and request/response schema with Flavia.
- Confirm approved source catalogue and source identifiers.
- Confirm target audience based on customer discovery.
- Confirm supported countries, languages, and reading levels.
- Confirm reviewer workflow, reviewer qualifications, and versioning.
- Confirm privacy, consent, and organizational review requirements before collecting research data.
