---
name: digital-asset-rules
description: >
  Run before anything the user builds goes public: a website, landing page, form, app,
  video, download or other digital asset. Triggers include "ship this", "launch this",
  "publish this", "make this live", "is this safe to put out", "legal check", "will I get
  sued", "check this site", or any build headed for public use. Runs 44 due diligence
  checks across privacy, consent, cookies, terms, honest claims, accessibility, asset
  rights, business details, local law and security, fixes what it can and reports the rest.
metadata:
  version: "1.0.0"
---

# DIGITAL ASSET RULES

## When To Use This

Every time a build is about to reach the public, and whenever the user asks whether something is safe or legal to publish. Run it on the first launch and again after any change that adds a form, a tool, a tracker, a claim or an image.

## The Method

1. Read `reference/checklist.md` in full.
2. Read the actual code and files, not the design or the brief. List every field, script, embed, stored item, image, font and claim.
3. Run every check. Use real tools where they exist: an axe scan on every page and form step, a keyboard-only pass through each form, a 375 px screenshot.
4. Fix what is clearly safe to fix in the build. Never invent business details, legal terms, numbers or testimonials. Mark those NEEDS THE USER.
5. Report each check as FIXED, NEEDS THE USER or NOT APPLICABLE, with the reason in one line. Lead with the highest legal risk.
6. Cite a primary source (government, regulator or standards body) for every legal statement, using the user's source format: Title, Publisher, Publication Date, URL.

## Rules

- This is a risk screen, not legal advice. Anything marked high risk goes to a lawyer before launch.
- A policy must match what the code does. A false promise is worse than a missing one.
- Never publish the user's home address. If a law asks for a mailing address, flag it and suggest a P.O. box or virtual address.
- Never ship a `[FILL IN]` placeholder to a live page.
- Commit to a work branch. The user merges.

## Mistakes To Avoid

- Writing "we never share your data" when an email tool, scheduler or host stores it.
- Hiding a third party's own cookie notice.
- Treating a fresh phone photo as cleared without checking it for location data, readable plates and private details.
- Keeping licensed fonts or images hosted after they stop being used.

## RULES

