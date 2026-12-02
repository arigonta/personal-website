# AGENTS.md

## Project purpose

This repository contains Armadi Gonta's public personal portfolio. The primary audience is recruiters, engineering managers, and technology leaders evaluating Armadi for Senior iOS Engineer roles.

Keep the portfolio confident, precise, concise, and evidence-based. Do not invent metrics, responsibilities, technologies, dates, or product claims that are not documented here or in the resume.

## Personal positioning

- Name: Armadi Gonta
- Primary title: Senior iOS Engineer
- Location: Jakarta, Indonesia
- Experience: 7+ years
- Email: arigonta@gmail.com
- WhatsApp: +62 815 1082 2471. Always link as `https://wa.me/6281510822471` (international format, no leading zero, no plus sign). The shared `whatsappLink` constant in `app/page.tsx` carries a URL-encoded prefilled message; reuse it instead of hardcoding new WhatsApp URLs.
- LinkedIn: https://linkedin.com/in/arigonta
- GitHub: https://github.com/arigonta
- Public site: https://arigonta.github.io/personal-website/

Do not use "iOS Lead" or "Mobile Architect" as Armadi's primary headline unless Armadi explicitly asks to restore those titles. Leadership, architecture, and delivery ownership may still be described as capabilities or contributions.

## Canonical project facts

Use these facts as the source of truth. Preserve the distinctions between joining an established product and building one from scratch.

### Wondr by BNI

- Project period: June 2023 to present.
- Role: Senior iOS Engineer; core development team.
- Armadi helped build the iOS application from scratch.
- His involvement spans the initial proof-of-concept, architecture, app security, CI/CD, feature delivery, release readiness, production launch, production support, and continued development through the version currently available on the App Store.
- Do not describe this as joining midway through development.
- Prefer wording such as: "from inception to the current App Store release."

### Livin' by Mandiri

- Project period: September 2022 to June 2023.
- Role: Senior iOS Engineer working on an established product.
- Armadi joined during the middle of development and contributed specifically across releases R3 through R7.
- Contributions include feature development, stability improvements, analytics integration, iOS compatibility, and banking security requirements.
- Do not imply that Armadi created Livin' from scratch.

### MyTelkomsel

- Project period: April 2019 to October 2019.
- Role: iOS Engineer on the native refactor initiative.
- Armadi joined during development for the refactor from React Native to the first native iOS release, version 5.0.
- Contributions include native implementation, feature delivery, platform performance, and maintainability.
- Do not imply that Armadi owned MyTelkomsel from its original inception.

### SingHealth EMOS v4

- Project period: November 2024 to present.
- Product name: SingHealth EMOS v4. Do not call it SingHealth PBT.
- Role: Sole iPadOS Engineer; end-to-end delivery.
- Armadi independently built the iPad application.
- Contributions include iPadOS architecture, implementation, integration, quality, and release readiness for enterprise healthcare workflows.
- Prefer "iPadOS" over "iPad iOS" in polished copy.
- The SingHealth wordmark is near-black on transparent, so its card uses `markPill` (white pill) to stay legible on the dark card.

### Pegipegi

- Project period: November 2019 to April 2020.
- Role: iOS Engineer on an established consumer travel booking app.
- Armadi joined mid-development and contributed across iOS versions 2.9 through 3.4.
- Contributions include feature delivery and maintenance inside the existing codebase.
- Do not imply that Armadi built Pegipegi from scratch or owned the product.
- Pegipegi ceased operations and the iOS app is no longer listed on the App Store. Do not link to a store page. Its card is labeled "Archived".

### Allianz Inspire

- Project period: June 2020 to August 2022, during the Allianz Indonesia tenure.
- Product: Inspire, the Allianz Indonesia bancassurance sales application used by bank partner channels.
- Role: iOS Engineer, in-house, contributing through the version 2.4 release cycle.
- Contributions include native feature development and maintenance.
- Internal application with no public App Store listing. Do not fabricate a link; its card is labeled "Internal".
- The card uses the Allianz corporate logo, since Inspire has no public product mark.

### Kachimen

- Product: Kachimen (カチメン), a Japanese AI interview practice and screening video analysis app published by CAC Corporation. App Store category: Education. On the App Store since October 2023.
- Project period: September 2025 to present, confirmed by Armadi.
- Role: iOS Engineer on an established product. Armadi joined after the app was already live and works alongside other engineers; do not imply he built it from scratch or owns it.
- Contributions include mock interview and training flows (camera, microphone, and speech permission handling, video playback), authentication and verification code flows, iOS 26 support, crash and stability fixes, and keeping behaviour aligned with the Android client.
- The exact version range Armadi contributed to is not documented, so the role line does not state one.
- Do not publish unreleased R&D work (for example the thermal reduction experiment), backend details, or client internals.
- The card uses the official app icon (`kachimen.png`, `markIcon`), taken from the client repository's AppIcon and matching the App Store artwork.
- No experience timeline row: the engagement's employer is not documented, the same as SingHealth EMOS v4.

### MyMeals NUHS

- Product: MyMeals NUHS, a patient meal ordering iPad app for NUHS (National University Health System, Singapore) institutions.
- Do not describe it as adapted from, based on, or sharing a platform with SingHealth EMOS v4. Armadi asked for the two cards to stand on their own.
- Project period: September 2026 to present, taken from the client repository's git history.
- Role: Sole iPadOS Engineer; end-to-end delivery. Armadi is the only committer on the iOS repository.
- Status: in UAT (staging builds), not yet in production. Badge: "In UAT". It is excluded from the "Products shipped" hero metric and the "Shipped to production" line until it goes live; then change the badge to "Enterprise" and raise the count.
- Contributions: NUHS brand theme and assets, patient onboarding, diet choices, meal and companion ordering, own meal (BYOF) handling, and feedback flows, iterated through UAT builds.
- Internal enterprise app with no public App Store listing. Do not fabricate a link.
- Do not publish backend endpoints, environments, signing or distribution details, patient data handling specifics, or the vendor and distribution partner names found in the client repositories.
- The card uses the official NUHS corporate logo (`nuhs.png`, `markTall`), taken from the app's own splash asset with the white background made transparent.
- No experience timeline row: the employer is not documented, the same as SingHealth EMOS v4.

### Restaurant POS (unnamed client)

- Project period: September 2026 to present. Active development, not released.
- Role: sole iPadOS Engineer, end-to-end delivery, in progress.
- Product: a point of sale iPad application for a restaurant client.
- The client is deliberately unnamed and the card carries no client logo. Armadi chose to anonymize it because the app is unreleased and the engagement is active. Do not add the client name, the client logo, a location, or a store link unless Armadi explicitly says the client has approved being named.
- Do not invent technical details for this card. Only architecture, implementation, and release readiness ownership are documented.
- Badge: "In development". It is not a shipped product, so it is excluded from the "Products shipped" hero metric.
- Because it has no logo, its `logo` is `null` and its `mark` is `markGlyph`, which renders an inline abstract tablet illustration instead of an `<img>`. Reuse this pattern for any future anonymized or logo-less project rather than drawing a stand-in brand mark.
- No experience timeline row is added for this engagement, the same way SingHealth EMOS v4 is not attributed to a company row.

## Public App Store links

Verified via the iTunes Search API. Use these exact URLs when linking project cards.

- Wondr by BNI: https://apps.apple.com/id/app/wondr-by-bni/id6499518320
- Livin' by Mandiri: https://apps.apple.com/id/app/livin-by-mandiri/id1555414743
- MyTelkomsel: https://apps.apple.com/id/app/mytelkomsel/id651412430
- Kachimen: https://apps.apple.com/jp/app/id6461690440 (Japan storefront; the short form redirects to the full localized URL)
- SingHealth EMOS v4 is an internal enterprise app with no public App Store listing. Do not fabricate a link; its card is labeled "Enterprise".
- Pegipegi, Allianz Inspire, MyMeals NUHS, and the Restaurant POS project have no public listing either. Do not fabricate links for them.

## Other resume facts

- Current: PT Bank Negara Indonesia (BNI), Senior iOS Engineer / Sub Lead, New Maverick Digital Delivery, September 2024 to present. The internal job grade is "Manager, iOS Dev"; publish the Senior / Sub Lead framing instead.
- Accenture: Business & Integration Arch Specialist / Senior iOS Developer, September 2022 to August 2024. Do not publish "iOS Team Lead" as the public role line.
- Allianz Indonesia: iOS Engineer - Assistant Manager, June 2020 to August 2022.
- Earlier experience includes Pegipegi (Nov 2019 to Apr 2020), PHINCON, and PT Krakatau Information Technology. MyTelkomsel (Apr 2019 to Oct 2019) preceded the Pegipegi tenure.
- Timeline note: Livin' by Mandiri (Sep 2022 – Jun 2023) and the Wondr by BNI proof-of-concept onward (from Jun 2023) were delivered during the Accenture tenure; Wondr development continues under the BNI role (Sep 2024 – present).
- The employer for SingHealth EMOS v4 is not documented. Do not attribute it to any company row in the experience timeline.
- Core technologies include Swift, UIKit, SwiftUI, Combine, Objective-C, MVVM, MVP, VIPER, REST APIs, XCTest, XCUITest, Fastlane, Jenkins, GitHub Actions, CocoaPods, Swift Package Manager, and Firebase.

## Experience section copy

Each timeline role shows a one-line title, a short factual summary, and product chips linking the role to Selected Work. Canonical summaries (keep aligned with the facts above; do not add impact numbers):

- BNI: "Leading iOS delivery inside New Maverick Digital Delivery and continuing Wondr by BNI through the version on the App Store today, covering architecture, app security, CI/CD, release readiness, and production support." Chips: Wondr by BNI. This row is highlighted as the current role with a "Now" badge.
- Accenture: "Senior iOS engineer on banking engagements: Livin' by Mandiri across releases R3–R7, covering feature delivery, stability, analytics, and banking security requirements, then Wondr by BNI from its initial proof-of-concept into architecture, app security, and CI/CD foundations." Chips: Livin' by Mandiri, Wondr by BNI.
- Allianz Indonesia: "In-house iOS engineering for Allianz insurance products, including Inspire, the bancassurance sales application for bank partner channels, building and maintaining native features across the full development and release cycle." Chips: Allianz Inspire.
- Pegipegi · PHINCON · Krakatau IT: "Early career across travel, telco, and IT services: contributing to the MyTelkomsel refactor from React Native to its first fully native iOS release, then to the Pegipegi travel app across versions 2.9 through 3.4, with a focus on native implementation, platform performance, and maintainability." Chips: MyTelkomsel, Pegipegi.

Timeline rows are not links; do not add decorative arrows that imply clickability.

## Selected work section copy

- Heading: "Built from scratch, or joined mid-flight." The section deliberately distinguishes products Armadi helped build from the ground up from established apps he joined and contributed to. Do not flatten this back into a single "products built" claim.
- Each project carries an explicit `badge` shown in the card header: "App Store ↗" for linked apps (Wondr, Livin', MyTelkomsel, Kachimen), "Enterprise" for SingHealth EMOS v4, "Archived" for Pegipegi, "Internal" for Allianz Inspire, "In UAT" for MyMeals NUHS, "In development" for the Restaurant POS project. Do not derive the badge from whether a link exists. Badges listed in `UNRELEASED_BADGES` in `app/page.tsx` keep a card out of the "Shipped to production" line.
- Cards for products joined mid-development state the exact scope in the role line (releases, or version ranges such as "v2.9 – v3.4").

## Services section copy

Section "03 / Services" sits between Core capabilities and the contact footer. It advertises Armadi's freelance and contract availability without displacing the Senior iOS Engineer positioning, so keep it after the work, experience, and capability sections.

- Heading: "Building products for your business."
- Intro note: freelance and contract projects taken on alongside full-time engineering work, delivered with the same architecture, security, and release discipline as the enterprise products.
- Four service cards, defined by the `services` array in `app/page.tsx`:
  1. Mobile · "iOS & Android apps"
  2. Web · "Websites & web apps"
  3. Business systems · "Web ERP & internal tools"
  4. Advisory · "Consulting & support"
- CTA panel headline: "Have something in mind? Let's talk." Engagement chips: Project based, Monthly retainer, Technical consultation.
- CTA buttons: WhatsApp (primary) and an email brief (outline). WhatsApp is presented as the fastest channel.
- Do not publish rates, day rates, or fixed prices unless Armadi supplies them.
- The Android and web/ERP offerings are service commitments Armadi chose to advertise. Do not move them into the resume, experience timeline, or Core capabilities, which stay iOS-focused and evidence-based.

## Footer copy

- Headline: "Let's build your next iOS product."
- Eyebrow: "Let's connect · Open to senior iOS opportunities and freelance projects."
- Primary CTA is the email button (arigonta@gmail.com), followed by outline buttons for WhatsApp, the resume PDF, LinkedIn, and GitHub.
- Facts column: Location "Jakarta, Indonesia · GMT+7"; Currently "Senior iOS Engineer / Sub Lead at PT Bank Negara Indonesia (BNI)"; Open to "Senior iOS engineering roles, freelance product builds, and meaningful conversations".
- Keep the facts column aligned with the resume facts above when roles change.

## Hero metrics

The hero metric strip reads "7+ years delivering mobile products", "6 enterprise product domains", and "7 products shipped to production". The "products shipped" count covers released products only, so MyMeals NUHS (in UAT) and the in-development Restaurant POS project are excluded. Update the count when a project actually ships.

The six domains are banking, insurance, healthcare, telco, travel, and HR tech (Kachimen). They are named once, in the hero intro paragraph, and the metric strip stays numeric so the two never drift apart. Do not list a partial subset of the domains anywhere.

## Content rules

- Site copy is written in professional English unless Armadi explicitly requests Indonesian.
- Never use em dashes (—) anywhere in site copy, headings, roles, or metadata. Armadi considers them an AI-writing tell. Rewrite with commas, colons, periods, or middle dots (·). Date and release ranges use an en dash (e.g. "Jun 2023 – Present", "R3–R7").
- Use first-person copy only in the hero/introduction. Project cards should use concise factual descriptions.
- Avoid unsupported impact numbers and exaggerated claims.
- Keep company and product capitalization exact: Wondr by BNI, Livin' by Mandiri, MyTelkomsel, SingHealth EMOS v4, and Kachimen.
- Keep the resume download and contact links working.
- Do not add confidential implementation details, internal endpoints, credentials, client data, or unreleased product information.
- Never commit tokens, passwords, private keys, or GitHub credentials. If a credential appears in chat or terminal output, instruct the user to revoke it immediately.
- `app/layout.tsx` embeds JSON-LD Person structured data and a GoatCounter analytics script (site code `arigonta`). Keep both when editing the layout. The Person schema also carries `telephone` and a `makesOffer` list mirroring the four services; keep it in sync with the Services section.
- `metadataBase` already carries the `/personal-website/` base path. Asset paths inside `metadata` must therefore be written relative to it (`/og.jpg`, not `/personal-website/og.jpg`), otherwise Next appends the base path twice and the resulting URL 404s. This previously broke the Open Graph image, so after changing metadata, check the generated `out/index.html` and confirm the `og:image` URL resolves.

## Visual direction

- Premium dark editorial portfolio.
- Palette: near-black backgrounds, cobalt blue, and electric cyan.
- Typography: Geist for display/body and Geist Mono for technical labels.
- The hero is typographic: eyebrow, oversized headline, intro, actions, and a metric column separated by a rule. There is no device mockup. The previous hero rendered an invented banking app with fabricated figures ("System health 99.9%"), which contradicted the evidence-based rule above, so do not reintroduce a simulated product UI.
- Directly under the hero, a "Shipped to production" line names the released products as plain text, linking the four with public App Store pages. It is derived from the `projects` array, so a product joins it automatically once it has a logo and its badge is no longer in `UNRELEASED_BADGES`.
- Do not use App Store screenshots. They are marketing composites, not app screens: they carry baked-in slogans, brand-coloured backgrounds, pre-drawn device frames, award badges, and in Livin’s case Bank Mandiri’s OJK regulatory disclaimer, which on a personal site would imply an endorsement that does not exist. MyTelkomsel’s current screenshots also show a much later version than the one Armadi worked on.
- Selected Work leads with the first `FEATURED_COUNT` projects (currently 2) as full width, two column cards: Wondr by BNI and SingHealth EMOS v4, the two Armadi owned end to end. The rest stay in the compact two column grid. Changing `FEATURED_COUNT` is enough to refeature; the orphan-spanning rule adapts on its own.
- `.projectCard` and `.projectCardFeatured` have equal specificity, so the featured rules must stay after the base card rule in `app/globals.css` or the two column layout silently reverts to flex.
- Uppercase mono is reserved for chrome and true metadata: section numbers, dates, the card index, the ROLE label, and the eyebrow. Product types, tags, chips, capability labels, service labels, nav links, and footer facts read as normal sentence case sans.
- Sections and cards fade and rise once on scroll via an IntersectionObserver in `app/page.tsx`. The `reveal` class is only ever added by that script, so content stays visible without JavaScript, and the script exits early under `prefers-reduced-motion`.
- Generous spacing, restrained motion, and strong readability still govern everything.
- Project cards use official product logos stored in `public/logos/`. Each entry in the `projects` array carries a `mark` class (`markDefault`, `markPill`, `markIcon`, `markTall`, `markWide`, `markBlock`) that controls logo sizing and background in `app/globals.css`. Do not reintroduce positional `:nth-child` logo rules, which break whenever a project is added or reordered.
- Logos that are dark on transparent (Livin', Pegipegi) sit on a white pill so they stay legible on the dark card. The Allianz mark ships with its own blue block and needs no pill.
- `pegipegi.png` and `allianz.svg` were sourced from Wikimedia Commons, because neither app has a live App Store listing to pull artwork from.
- The primary navigation sits in a full-bleed sticky bar (`.navBar`) so it stays reachable down a long page. A small inline IntersectionObserver in `app/page.tsx` sets `aria-current` on the nav link for the section in view. Anchor offsets are handled with `scroll-padding-top`, so keep it in sync if the bar height changes.
- Text below roughly 9px is reserved for the decorative phone mock. Real copy, labels, chips, and dates stay at 9px or larger and at or above a 4.5:1 contrast ratio on their background.
- Selected Work is a two column grid. When the count after the featured cards is odd the last card gets `projectCardWide` and spans the full row, so no card is left stranded beside an empty cell. Ordering after the featured pair: App Store linked apps first (Livin', MyTelkomsel, Kachimen), then the unlinked ones (Pegipegi, Allianz Inspire, MyMeals NUHS, Restaurant POS).
- Preserve responsive behavior and `prefers-reduced-motion` support.
- Do not replace official logos with generated approximations.

## Important files

- `app/page.tsx`: page content and project data.
- `app/globals.css`: all primary styling and responsive behavior.
- `app/layout.tsx`: metadata, icons, and social preview configuration.
- `public/logos/`: project logo assets.
- `public/og.jpg`: social preview image (1200x630, keep under ~300 KB so WhatsApp renders the preview).
- `public/favicon.svg`: "AG." monogram in the site palette.
- `app/not-found.tsx`: branded 404 page.
- `public/robots.txt` and `public/sitemap.xml`: SEO files pointing at the GitHub Pages URL.
- `public/Armadi_Gonta_Resume.pdf`: downloadable resume.
- `.github/workflows/deploy-pages.yml`: GitHub Pages deployment workflow.
- `next.config.ts`: static export and GitHub Pages base path.

## Build and validation

The machine requires Node.js 22. When Homebrew Node 20 is the default, run commands with:

```bash
PATH=/opt/homebrew/opt/node@22/bin:$PATH npm run build:github
```

The GitHub Pages build must produce the static `out/` directory successfully before changes are pushed.

For the original Sites/Cloudflare-compatible build, use:

```bash
PATH=/opt/homebrew/opt/node@22/bin:$PATH npm run build
```

Do not treat the existing Cloudflare worker-only types as part of the GitHub Pages static application.

## Git and deployment

- Repository: `git@github.com:arigonta/personal-website.git`
- Default branch: `main`
- GitHub Pages URL: https://arigonta.github.io/personal-website/
- Every push to `main` triggers `.github/workflows/deploy-pages.yml`.
- Confirm the GitHub Actions workflow succeeds after pushing deployment-related changes.
- Use normal, descriptive commit messages. Do not add AI attribution, GPT/Codex co-author lines, or generated-by badges unless Armadi explicitly requests them.
- Preserve user changes and do not rewrite published history.

## Definition of done

A portfolio change is complete only when:

1. The requested content is factually aligned with this file.
2. The static GitHub Pages build succeeds.
3. Changes are committed and pushed to `main` when deployment was requested.
4. The GitHub Pages workflow succeeds.
5. The public URL is reported to Armadi.
