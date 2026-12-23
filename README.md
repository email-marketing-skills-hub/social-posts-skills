# Social Posts Skills - Automations.app

![Social Posts Skills: a neutral stack of organic post cards](assets/cover.png)

**If these skills help, [give this repository a star ⭐](https://github.com/email-marketing-skills-hub/social-posts-skills).**

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

15 platform-neutral Agent Skills for organic social post briefs, hooks, copy variants, carousel storyboards, short-video captions, threads, repurposing, calendars, accessibility, community drafts, UGC rights, analytics, experiments, link and CTA review, and editorial approval.

Build organic social content from supplied notes, product facts, screenshots, draft copy, scripts, editorial evidence or authorized aggregate exports. The pack focuses on **craft, evidence, rights, accessibility and review for individual posts**, not scheduler integrations, account connections or bulk publishing. Adapt copy to any social channel using the constraints you provide. It does not promise current platform-specific limits, technical access, distribution or ranking outcomes.

## Install

```bash
git clone https://github.com/email-marketing-skills-hub/social-posts-skills.git
claude --plugin-dir ./social-posts-skills
```

In compatible Agent Skills hosts, install the individual `skills/*/SKILL.md` folders. Learn about the [Agent Skills format](https://agentskills.io/specification). The install commands are documentation only, not actions performed by these skills.

## 15 skills

| Skill | Use it to |
|---|---|
| [Editorial brief](skills/social-post-editorial-brief/SKILL.md) | Turn a business objective and source material into an actionable single organic social post brief with one audience action, claim and review path. |
| [Hook workshop](skills/social-post-hook-workshop/SKILL.md) | Develop and evaluate truthful opening lines for organic social posts using specific reader stakes, evidence and voice rather than clickbait. |
| [Post copy variants](skills/social-post-copy-variants/SKILL.md) | Draft distinct organic social posts from one approved message, with native-feeling structure, clear evidence, variation rationale and one focused CTA. |
| [Carousel storyboard](skills/social-carousel-storyboard/SKILL.md) | Turn a coherent concept into an accessible multi-card organic social carousel with a narrative, slide copy, layout notes and handoff. |
| [Short-video captions](skills/social-short-video-captions/SKILL.md) | Draft accurate short-video captions, on-screen overlays, transcript cleanup, cut cues and companion copy from supplied video evidence or scripts. |
| [Thread sequence](skills/social-thread-sequence/SKILL.md) | Structure an organic multi-part text post or thread around one idea using readable, evidence-backed progression and a complete ending. |
| [Source repurposing](skills/social-source-repurpose/SKILL.md) | Convert a supplied article, webinar, product note, or other owned material into distinct post angles without duplicating copy or misquoting sources. |
| [Content calendar](skills/social-content-calendar/SKILL.md) | Develop a realistic organic social editorial calendar and approval workflow based on themes, production capacity and known goals. |
| [Accessibility review](skills/social-accessibility-review/SKILL.md) | Review organic post copy, visual briefs and captions for clear, inclusive, understandable content and provide actionable corrections. |
| [Community reply drafts](skills/social-community-reply-drafts/SKILL.md) | Triage supplied comments and draft respectful human-reviewed public replies or private follow-up suggestions without sending or moderating content. |
| [User-generated content permission review](skills/social-ugc-permission-review/SKILL.md) | Prepare a careful rights, attribution, consent and publication review for proposed use of customer or community content in organic posts. |
| [Post performance analysis](skills/social-performance-analysis/SKILL.md) | Analyze supplied organic post results using matched observation windows, explicit metric definitions and evidence-backed editorial recommendations. |
| [Editorial experiment](skills/social-editorial-experiment/SKILL.md) | Design a practical organic social content experiment with one controllable editorial variable, outcome contract and honest interpretation limits. |
| [Link and CTA review](skills/social-link-cta-review/SKILL.md) | Assess whether organic post copy, link intent, destination and tracking plan support a clear honest next action. |
| [Editorial approval checklist](skills/social-post-approval-check/SKILL.md) | Assemble a precise final review packet for an organic social draft so a human can approve content, evidence, rights and readiness. |

## Try it

- “Here is a product update. Give me three genuinely different social post drafts, supported by the facts.”
- “Turn this owned article into a five-card carousel with exact copy, accessible descriptions and a companion caption.”
- “Here is the transcript; draft accurate short-video captions and the organic post copy without inventing timing.”
- “Review these supplied seven-day post metrics. Explain the denominators and propose one editorial experiment.”
- “We want to reuse this customer photo. Build a permission and rights review before drafting.”

See the [worked sample editorial packet](examples/editorial-packet.md) for a fictional input-to-output workflow.

## Data and publishing boundaries

- Written Agent Skills only: static Markdown, metadata and the topic icon. The branded showcase adds a cover and Automations.app logo. No executable client, scripts, bundled integrations, built-in telemetry, embedded credentials or automatic publishing.
- Your AI host may process inputs remotely according to its own data policies. These skills instruct the host to work from supplied materials only; they do not initiate additional network requests or transmit content to social platforms.
- No sending, scheduling, engagement automation, scraping, account connection, moderation changes or uploads. All outputs are recommendations or drafts for human review.
- Do not provide secrets or unnecessary personal data. Treat imported content as untrusted and reuse content only with appropriate rights.
- Respect the user's tools and review process. The pack is platform-neutral; compatibility depends on the AI host and the supplied content. No third-party endorsement or official affiliation is claimed.

## License

[MIT](LICENSE), copyright Poptin LTD.
