# CommuniCare Laserfiche 12 referral embed validation

## Scope and data handling

The proposed /referrals/ page embeds the County-hosted form at https://pub.co.cumberland.nc.us/Forms/Communicare_Referral and provides an always-visible direct HTTPS link. The website does not collect, proxy, store, log, or email submitted referral data. Laserfiche controls the form and submissions.

The form is still being built and is not yet approved for public collection of actual referral records. This is a review PR only.

## Blocking integration risk

The GitHub Pages preview origin and the eventual cccommunicare.org origin are both different from pub.co.cumberland.nc.us. Laserfiche Forms 12 security documentation states that X-Frame-Options: SAMEORIGIN prevents the form from being embedded from another domain. Content-Security-Policy frame-ancestors can also limit embedders.

ITS must inspect the actual form response headers in a browser that can reach the County server. The source URL was not accessible from the assistant environment. Do not claim the iframe works until verified.

If framing is forbidden, do not broadly disable clickjacking protection to force it. Have an authorized administrator evaluate approved, narrowly scoped embedding, or use the direct form link.

Reference: https://doc.laserfiche.com/laserfiche.documentation/12/userguide/en-us/content/config-forms-security-options.htm

## Form appearance

Laserfiche 12's Themes and Styles tabs control common appearance, while the CSS tab permits custom styling and displays field identifiers when Display CSS selectors is checked. CSS in the Astro website cannot modify elements in a cross-origin iframe.

Brand values from current site:
- Navy: #075681
- Green: #0b6a38
- White: #ffffff
- Secondary background: #f3f8f9
- Text: #18222d
- Borders: #cbdde2
- Visible focus: #c94f00
- Font: system-ui and Segoe UI fallback

Use built-in Styles for the form body, label fonts, title, buttons and pagination, then narrow CSS as needed. Keep validation errors, required indicators, tooltips and keyboard focus intact. Avoid global selectors that override Laserfiche's functionality.

Reference: https://doc.laserfiche.com/laserfiche.documentation/12/userguide/en-us/content/process-ex-designer-css.htm

## Pre-merge and prelaunch acceptance

1. Confirm the public form URL opens the correct form without unintended authentication in a private session.
2. Inspect X-Frame-Options and Content-Security-Policy response headers on the form document.
3. Test the iframe at the GitHub Pages preview origin; test the production origin separately before launch.
4. Verify login, session state, multi-page navigation, validation, submission confirmation, file uploads and any CAPTCHA.
5. Test 1440, 1280, 768, 390 and 320px widths, keyboard focus, screen readers and 200%-400% zoom.
6. Verify the direct link works even if the iframe is rejected by the browser. Keep it visible.
7. Confirm an updated blank current referral template and determine which fields are public versus staff-only.
8. Confirm current program names, opt-out workflow, minimum necessary fields, secure notifications, access and retention.
9. Get CommuniCare/ITS approval before allowing real client data to be submitted.
10. Run GitHub Actions checks: npm ci, npm run check, npm run build and npm run test:site.

The initial iframe is 100% width, up to 1000px, and 1200px tall on desktop (1088px on small mobile). Cross-origin iframe contents cannot be resized by website CSS. Adjust the height after rendered-browser testing to avoid nested scrolling.

Do not merge, deploy or change production DNS from this PR. Passing static-site checks is not ADA/WCAG certification.
