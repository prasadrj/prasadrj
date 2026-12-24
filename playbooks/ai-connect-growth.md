# AI Connect — a creator-led adoption sprint

**Independent portfolio proposal | Prasad Joshi | 25 December 2026**

Prepared for discussion with TensorPass. This is an AI-assisted proposal, not commissioned work, an upstream contribution, or evidence of an implemented campaign.

## 1. Product understanding

AI Connect is TensorPass's open-source SDK for adding AI capabilities to websites using visitors' own supported AI accounts through AI Wallet. According to the project documentation, this avoids per-answer inference charges and provider-key management for the site operator; the visitor's provider usage limits still apply. Website-specific data and actions can be exposed through an MCP server. A site key and the documented onboarding flow matter for the experience. Claims should be validated with the team before publication.

Primary source: [AI Connect README](https://github.com/tensorpass/aiconnect/blob/36a1f3906167ba91d0970a7b9c45154d6bd4f519/README.md), reviewed 25 December 2026; [documentation](https://tensorpass.app/docs); [official example](https://github.com/tensorpass/aiconnect/tree/main/examples/web-components). No live SDK integration was performed for this proposal.

## 2. Market hypothesis: two audiences, one adoption loop

| Segment | Job to be done | Likely objection to investigate | Message to test |
| --- | --- | --- | --- |
| Website founders and independent SaaS builders | Add useful AI features without absorbing visitor inference charges | Setup effort, visitor compatibility, reliability | Add AI without taking on a model bill for every visitor answer |
| Developer educators and technical creators | Explain a credible, reproducible project to their audience | Tutorial friction and unclear differentiation | Show the actual flow from site to wallet to provider |
| Website visitors | Use AI features on a site through a supported account | Why connect an account? What about permissions and usage limits? | Know what you're connecting before the first answer |

The cost claim refers specifically to site-side inference, not all implementation or operating costs. The hypotheses above are not findings from interviews.

## 3. Alternatives and positioning

- **Site-funded chat:** familiar experience, but the operator owns the inference budget and implementation choices.
- **Copy-paste AI workflows:** visitors already use their own assistant, but manually transfer information between experiences.
- **AI Connect:** integrates visitor-account AI into the website; the adoption challenge is making the connection and first useful answer understandable.

Avoid saying that AI Connect is universally cheaper, faster or safer. Explain the actual mechanism, prerequisites and trade-offs. The comparison is a conceptual positioning exercise, not a feature audit of named competitors.

## 4. Funnel and measurement design

| Stage | Proposed observable event | Diagnostic question |
| --- | --- | --- |
| Discovery | Relevant creator video or article engagement | Which problem attracts the right audience? |
| Consideration | Qualified click to documentation or demo | Does the benefit survive the click? |
| Setup | Visitor opens the documented connection or site-owner quickstart | Where do visitors or builders get stuck? |
| Activation | First successful answer or verified sample integration | Did the user experience real value? |
| Repeat | Return usage or second meaningful session, if measurable | Does the experience create a reason to return? |

**Proposed north-star candidate:** first successful AI interaction on an integrated site, subject to feasibility and consent. Track builder setup separately from end-user activation. GitHub stars are awareness signals, not proof of activation. Use aggregate, permissioned measurement; never collect credentials or private conversation content for marketing analytics.

## 5. 14-day pilot

| Days | Deliverable | Learning goal |
| --- | --- | --- |
| 1–2 | Review current docs, examples and public issues; align with product team | Confirm supported use case and real friction |
| 3–4 | Reproduce the official demo with appropriate access; record only authorized screens | Establish an accurate demonstration |
| 5–6 | Draft three short-form hooks, one annotated walkthrough and one FAQ | Compare cost-led vs use-case-led narratives |
| 7–9 | Publish approved content and recruit a small, relevant creator cohort | Measure qualified clicks and recurring questions |
| 10–12 | Compare funnel signals and gather feedback | Identify the largest actionable drop-off |
| 13–14 | Present a learning memo and next sprint brief | Continue, revise or stop each experiment |

Do not set fabricated numerical targets before a baseline. Creator participation, outreach and campaign spend would require team approval.

## 6. Three creative concepts

### A. The website owner's question
**Hook:** What if visitors could use AI on your website without your site paying for every answer?
**Visual sequence:** website AI feature → concept diagram of visitor account connection → actual approved demo answer → documented setup path.
**CTA:** Explore the official quickstart.
**Test:** Compare the cost-led opening with a practical-use-case opening. Hold audience, length, visual body and CTA constant.

### B. The developer educator's walkthrough
**Hook:** Here's how a website can use an AI account its visitor already has.
**Visual sequence:** site → AI Wallet connection → supported provider → real example output. Use actual screen recording only after verifying the current flow.
**CTA:** Try the official example.
**Test:** Compare a narrated explanation with an annotated screen walkthrough.

### C. The visitor's trust question
**Hook:** Why is this website asking you to connect an AI account?
**Visual sequence:** show the real connection prompt and explain the account choice and usage implications using approved documentation.
**CTA:** Read how the connection works.
**Test:** Assess whether explanatory content improves qualified setup completion or reduces recurring questions, where measurable.

## 7. Creator brief template

- Audience: builders or technical creators with relevant AI/web development content.
- Deliverable: a factual short walkthrough and a source link.
- Required: disclose prerequisites and use verified claims; indicate any sponsorship if applicable.
- Excluded: unsupported savings numbers, fake testimonials, synthetic product demonstrations presented as real, or promises of universal provider access.
- Measurement: qualified visits, tutorial completion signals, useful questions and approved conversion events.
- Approval: technical review before publication.

## 8. What I would bring

My prior experience combines short-form scripts, AI-assisted content production, audience growth and creative iteration. For this opportunity, I would apply that workflow to technically reviewed product storytelling and creator discovery, with feedback from the product and developer teams.

This document is a proposal for discussion, not a claim of completed TensorPass work.