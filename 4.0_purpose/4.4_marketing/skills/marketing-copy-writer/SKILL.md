---
name: marketing-copy-writer
description: >
  Use when someone wants ad copy or a marketing email written. Writes promotional copy in
  one of two modes. Ad mode writes three ad variations for a platform, Facebook by default.
  Email mode writes a send-ready marketing email for a list. Say which mode you want.
  Triggers include "write me an ad", "draft a marketing email", "write Facebook ads",
  "promote this product", "email my list about", "model this ad and write me three".
  Models a high-performing example first, then writes new copy to the user's product,
  audience, and tone.
metadata:
  version: "0.1.0"
---

# MARKETING COPY WRITER

Write ads and marketing emails by first modeling a proven example, then writing fresh copy to the user's product, audience, and tone.

## FILES

| File | What it holds |
| --- | --- |
| SKILL.md | The run: intake, both modes, output templates, character limits, rules, retro |
| reference/lessons.md | Lessons from past runs, read before every run |
## THE FLOW AT A GLANCE

1. Gather the missing inputs in one message of at most four questions, then wait.
2. If a swipe example was given, extract its model first.
3. Write the copy in the chosen mode: three ad variations plus a final, or one send-ready email.
4. Keep every field inside its character limit.

## PREFLIGHT

No tools or connectors needed.

Read reference/lessons.md first, every run. Lessons override the defaults below.

## INTAKE

Ask for what is missing, all in one message, at most four questions:

- What is being promoted? (product, offer, link)
- Who is the audience? (role, level, what they care about)
- What tone and voice? (and any copywriter or style to emulate)
- Is there a swipe example to model? If yes, analyze its structure, flow, sequence, and strategy first, and model that, not its content.

Stop rule: wait for the answers before writing. Ask one follow-up round only if a missing answer blocks the copy. After that, write with what you have and state each assumption in one line above the copy.

## STEPS

Run the mode the user named: Ad mode or Email mode.

### Ad mode

1. If a swipe ad is provided, extract its model: the structure, flow, sequence, and the parts that make it work. Present that model first.
2. Using the model and the inputs, write three ad variations for the target platform (Facebook by default), within that platform's limits in OUTPUT. Use no emojis unless the user asks for them.
3. Then rewrite the strongest ad, without the structural section labels, into a final form ready to paste.

### Email mode

1. If a swipe email is provided, analyze its structure and strategy and present a reusable model, without using its content.
2. Using the model and the inputs, write an email that promotes the user's product to their list and moves the reader to click through to the sales page.
3. Remove all the structural headings and deliver it in clean, send-ready email form. Use bold and italics to offset the important calls to action. Match the requested tone and language level (for example business-casual for executives), and keep the vibe engaging.

## OUTPUT

Ad mode:

```
MODEL (only if a swipe ad was given)
- [structure, flow, sequence, and what makes it work]

VARIATION 1
- Primary text: [copy]
- Headline: [copy]
- Call to action: [one action]
(repeat for VARIATION 2 and 3)

FINAL
[the strongest variation, rewritten without labels, ready to paste]
```

Email mode:

```
MODEL (only if a swipe email was given)
- [structure and strategy]

SUBJECT: [line]
PREVIEW: [line]

[send-ready body, with the call to action in bold]
```

### Character limits

Keep every field inside its platform limit. Meta recommends the lower figures; the hard caps come from its Marketing API. Email has no hard limit, so these are recommendations. Sources: Meta Business Help Center, Design specifications for carousel ads, https://www.facebook.com/business/help/1114358518575630 ; Meta Ads Guide, Facebook Feed image specs, https://www.facebook.com/business/ads-guide/update/image/facebook-feed ; Meta for Developers, Asset Feed Options, https://developers.facebook.com/docs/marketing-api/ad-creative/asset-feed-spec/options/ ; Mailchimp, Best Practices for Email Subject Lines, https://mailchimp.com/help/best-practices-for-email-subject-lines/ ; Litmus, The Ultimate Guide to Email Preview Text, 2024-11-08, https://www.litmus.com/blog/the-ultimate-guide-to-preview-text-support . Checked 2026-11-23.

| Platform and field | Limit |
| --- | --- |
| Facebook ad, primary text | 125 (carousel), 50 to 150 (feed); hard cap 1,024 |
| Facebook ad, headline | 40 (carousel), 27 (feed); hard cap 255 |
| Facebook ad, description | 25 (carousel); hard cap 255 |
| Email, subject line | 60 and no more than 9 words |
| Email, preview text | under 90 (shows 30 to 80 on most devices) |
| X post (standard account) | 280 characters |
| Instagram caption (organic post) | 2,200 characters |
| LinkedIn post (organic) | 3,000 characters |

## RULES

- Write in active voice
- Match the audience's language level: resonant, not stiff
- Lead toward one clear action
- No emojis unless the user asks for them
- Model a swipe example's structure and strategy, never its content
- Keep every field inside its character limit

## RETRO

