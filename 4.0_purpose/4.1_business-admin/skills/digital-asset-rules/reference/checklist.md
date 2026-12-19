# PUBLIC LAUNCH CHECKLIST

Run this before anything we build goes public: a website, landing page, form, app, video or download. Claude runs every check, fixes what it can, and reports the rest as FIXED, NEEDS THE USER or NOT APPLICABLE. This is a risk screen, not legal advice. A lawyer signs off on anything marked high risk.

## 1. Know what it collects

1. List every field, form, upload, embed, script and stored browser item. Read the code, not the design.
2. For each piece of personal data, write down why we need it. Cut or make optional anything we cannot justify.
3. Name every service that receives the data (email tool, scheduler, host, automations, call recorder) and where it stores it.
4. Confirm no form sends data before the person agrees to it, and that no secret key ships in browser code.

## 2. Say it truthfully

5. A privacy policy exists, is linked from every page and every form, and matches what the code actually does.
6. No promise we cannot keep. "We never share" is false if a tool stores the data. "Deleted the same day" is a promise we must meet every time.
7. Every form has a short notice at the point of collection: what we collect, why, and a link to the policy.
8. Quebec: the policy names the person in charge of personal information with a title and contact.
9. Data stored outside Canada is disclosed.

## 3. Consent

10. Marketing email consent is a separate, unticked box (or a clearly labelled sign-up), never bundled with the main purpose.
11. Every consent request names the sender, gives a mailing address plus email, phone or website, and says the person can unsubscribe.
12. We store the consent wording, date and time with the record.
13. Contacts who did not consent never receive marketing email. Check the email tool's segments, not just the form.

## 4. Cookies and tracking

14. List every cookie, pixel, analytics tool and storage key, live and in code.
15. No analytics or ad tracking runs before consent for EU, UK and Quebec visitors. If we add any, we add a consent banner first.
16. Never hide a third party's own cookie notice (for example Calendly's).
17. A cookie policy lists what we store, why and for how long.

## 5. Terms and money

18. Terms of use exist and are linked in the footer.
19. If anything is sold or paid for on the page, a refund policy states the terms in plain words before payment. If payment happens elsewhere, the terms point to the signed agreement.
20. Governing law and the business's legal name and address appear in the terms.

## 6. Honest claims

21. Every number, result and claim has proof we could show a regulator. Past results are labelled as past results, not promises.
22. No fake, paid-without-disclosure or invented reviews or testimonials. Every quote is real, used with written permission, and shown in full context.
23. No placeholder copy, sample names or "coming soon" claims ship as if they were real.
24. Brand names we mention are used only to describe, not to imply a partnership.

## 7. Accessibility (WCAG 2.1 AA as our bar)

25. Run an automated scan (axe) on every page and every form step. Zero violations.
26. Every image has alt text that says what matters, or empty alt if it is decoration.
27. Text contrast at least 4.5:1, large text and controls at least 3:1.
28. Every form works with a keyboard alone: Tab, Space, Enter, visible focus, labels tied to inputs, errors announced to screen readers.
29. Buttons and links say what they do. Icon-only buttons have an accessible name.
30. The page works at 375 px wide with no sideways scroll, and respects reduced motion.
31. Video has captions.

## 8. Rights to everything we publish

32. Every photo, illustration, font, icon, music track and video clip has a licence or a written release on file. Commissioned photos need a licence from the photographer.
33. Remove any font or asset file we host but do not use or do not have a web licence for.
34. People shown on screen gave permission.

## 9. Business details

35. Legal business name and contact email are on the site. A mailing address, when a law asks for one, is a P.O. box or virtual address, never a home address.
36. Copyright line uses the legal name.

## 10. Local law screen

37. Canada: PIPEDA for privacy, CASL for email, Competition Act for claims.
38. Quebec visitors: Law 25 for privacy, and the Charter of the French Language if we offer services in Quebec (French version of the site).
39. Ontario: AODA website rules bind companies with 50 or more employees. We meet WCAG anyway.
40. EU and UK visitors: GDPR and cookie consent.
41. United States: check the state privacy law thresholds (California applies above about US$26.6M revenue or 100,000 consumers).

## 11. Security and hygiene

42. HTTPS only, security headers set, no secrets in the repo.
43. Private pages carry noindex and stay out of the sitemap.
44. Test every form end to end once with a test address, then delete the test record.

## Sources

- Getting consent to send email, Innovation, Science and Economic Development Canada, accessed 2026-11-26, https://ised-isde.canada.ca/site/canada-anti-spam-legislation/en/getting-consent-send-email
- Compliance and Enforcement Information Bulletin CRTC 2012-548, CRTC, 2012-10-10, https://crtc.gc.ca/eng/archive/2012/2012-548.htm
- Act respecting the protection of personal information in the private sector (P-39.1), Légis Québec, current consolidation, https://www.legisquebec.gouv.qc.ca/en/document/cs/p-39.1
- Responsabilité des entreprises, Commission d'accès à l'information du Québec, accessed 2026-11-26, https://www.cai.gouv.qc.ca/protection-renseignements-personnels/information-entreprises-privees/responsable-protection-renseignements-personnels-entreprise
- Médias sociaux, sites Web et documents publicitaires, Office québécois de la langue française, accessed 2026-11-26, https://www.oqlf.gouv.qc.ca/francisation/entreprises/memo-assistant-francisation/publications/fiche-medias-sociaux-sites-web-doc-publicitaires.pdf
- How to make websites accessible, Government of Ontario, accessed 2026-11-26, https://www.ontario.ca/page/how-make-websites-accessible
- Updated Monetary Thresholds in CCPA, California Privacy Protection Agency, effective 2025-01-01, https://cppa.ca.gov/regulations/cpi_adjustment.html
- Guidelines 2/2023 on Technical Scope of Art. 5(3) of ePrivacy Directive, European Data Protection Board, 2024-10, https://www.edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf
- Web Content Accessibility Guidelines (WCAG) 2.1, W3C, 2023-09-21, https://www.w3.org/TR/WCAG21/
