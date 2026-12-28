## 28 December 2026: site icons (branch `seo/favicon`)

**What changed**
- Added `favicon.ico` (16, 32 and 48 px), `apple-touch-icon.png` (180 px) and `assets/img/icon-192.png`, drawn from the existing `assets/img/favicon.svg`, and linked them from every page. Browsers, phone home screens and search results that do not use SVG icons now show the site icon.

## 28 December 2026: services page (branch `seo/services-page`)

**What changed**
- New `services.html`: what Gibson and Gibcom do for small businesses in Birmingham and the West Midlands (websites and search, cybersecurity, AI systems, SEND education and speaking), how the work is done, five direct answers and a call to action. Every statement is taken from text already on the site.
- Service, breadcrumb and question structured data on the page.
- A Services link in every page footer and the home page list; sitemap and `llms.txt` updated.

## 28 December 2026: structured data, social previews and old addresses (branch `seo/structured-data-previews`)

**What changed**
- Case studies: each page now carries Article and BreadcrumbList structured data, written by `scripts/build-projects.mjs`.
- Articles: the author and publisher now point at the site's one Person record, with the article section, tags and a breadcrumb trail.
- Insights hub: a CollectionPage listing the published articles, kept in step by `scripts/build-insights.mjs`.
- Social previews: the home page, FAQ and Insights hub share titles and descriptions now match their search titles; site name and locale added.
- Amplify redirects send the old WordPress addresses that still have a counterpart (about, contact, blog, cookie and privacy pages) to the matching page here. Old pages with no counterpart correctly return 404.
- The news API now accepts requests from `https://gibsonnyendwa.com`; `www` and the Amplify address redirect to the main domain.

## 28 December 2026: custom domain and search visibility (branch `seo/custom-domain-indexing`)

**What changed**
- The site now lives at `https://gibsonnyendwa.com` (root and `www`), attached to the Amplify app with an Amplify-managed certificate. DNS stays at Hostinger; email records were not touched.
- Every canonical link, Open Graph address, structured-data address, share link, `robots.txt` and `sitemap.xml` now uses `https://gibsonnyendwa.com` instead of the Amplify address, so search engines index the real domain.
- Home page: a descriptive title and description, and structured data linking a WebSite, ProfilePage, Person and the Gibcom Marketing Support organisation.
- FAQ page: FAQPage structured data generated from the 22 questions already on the page.
- Clearer titles on Insights, What's On and the legal pages.
- Sitemap: Insights hub and What's On added, dates refreshed.
- `robots.txt` names the search and AI answer crawlers that are welcome. New `llms.txt` gives AI assistants a plain-text summary of the site, using only facts already published here.
- IndexNow key file added so Bing can be told about new and changed pages.
- `scripts/build-insights.mjs` and `scripts/build-projects.mjs` now run on Windows (file URLs for imports).


## 3 November 2026: site review fixes (branch `site-review-fixes`)

**What changed**
- Articles are now pre-rendered to `insights/<slug>.html` by `scripts/build-insights.mjs`, so link previews and search engines see the real title, description, image and text. The old `article.html?slug=` address redirects and is marked noindex.
- Article reading aids: tap-to-call phone numbers, colour-coded layer cards for the Birmingham thresholds scale, a reading progress bar, a back-to-contents button and native sharing on phones.
- Header menu redesign: quieter hover, an underline for the current tab, the menu icon turns into an X, a full-width panel with 52px rows on phones, a 340px panel on tablets, and the menu collapses at 1023px so tabs never squeeze.
- Insights cards no longer pick up the project card styles. New three-fader icon for "Hear my story".
- Hero video re-encoded (8.0 MB to 1.67 MB desktop, 3.37 MB to 1.10 MB phone), skipped on Save-Data and slow connections, and started after the page has loaded. The pause control is now a small quiet icon instead of a text pill.
- Accessibility: skip link targets the main content, the menu moves focus in on open and back to the button on Escape, form errors are linked to their fields, desk values are not read twice, the sound button names its action, play buttons state the running time, fader tracks meet 3:1 contrast.
- Unused Sora and Source Sans 3 fonts removed and the Google Fonts domains taken out of the Content Security Policy. Short caching for CSS and JS added in `customHttp.yml`.
- What's On shows a fallback card with links when the live feed fails.
- Polish pass: larger hero name and a shorter introduction, the header story button as an outline, the about banner in one colour, contact columns rebalanced, and the footer grouped into columns. Fixed a regression that squeezed the project list into two narrow columns on phones.

**How it was tested**
Playwright on a local server at 360, 390, 768, 1024 and 1440 px: no horizontal overflow, no console errors apart from the external feed blocked in the sandbox, old article links redirect with the hash kept, menu focus behaviour checked.


## 27 October 2026, evening: Insights hub, FAQ, legal pages

**What changed**
- New Insights hub at `insights/index.html` with five categories (AI & Automation, Digital Marketing, Cybersecurity, SEND & Inclusive Education, Music & Creativity), search, newest-first ordering, Load more, empty and no-results states, URL state (`?category=&q=`), and a featured slot that only appears when a published article is marked `featured: true`.
- Article page at `insights/article.html?slug=` with breadcrumb, byline, reading time, optional cover, table of contents (three or more headings), sources, share links and Copy link, related articles, BlogPosting JSON-LD, canonical and social metadata. Drafts and invalid slugs render the not-found state.
- Content model in `js/insights.js` (`articles` array, currently empty), authoring template in `content/ARTICLE-TEMPLATE.js`, editorial rules in `content/EDITORIAL-GUIDE.md`.
- `faq.html`: 22 questions in seven groups, button-based accordion with `aria-expanded`/`aria-controls`, keyboard operable, deep-linkable (`faq.html#q5`), reduced-motion safe.
- `cookies.html` (audit: no cookies, no storage, no analytics; third parties load only on a button press, so no banner), `terms.html`, and a rewritten `privacy.html` (operator is Gibson personally, not Gibcom).
- `404.html`, shared secondary-page shell (`js/shell.js`), Insights added to the main navigation, FAQ plus a legal row (Privacy, Cookies, Cookie settings, Terms of use) in every footer, `sitemap.xml` updated.

**How it was tested**
Playwright against a local server: 13 routes at 320, 390, 768, 900 and 1280 px with zero horizontal overflow and zero console errors (font CDN blocked in the sandbox, ignored); hub filters, search, clear, deep links and arrow keys; article rendering with injected sample data including draft exclusion, bad-slug rejection and HTML escaping of `<script>` in body text; FAQ Enter/Space toggling; mobile menu and visible hint on secondary pages.

**Amplify note**
Add a rewrite rule in the Amplify console so unknown paths show the custom page: source `/<*>`, target `/404.html`, type `404 (Rewrite)`.

**Still to confirm before the legal pages are treated as final**
See the handover list in the chat: lawful-basis wording, retention statement, iMeetify's processing location, and whether anything is ever sold through this site.

## 28 October 2026: Key facts, numbers, tracklist, certificates, security headers

**Why:** compared the portfolio against strong published entries for ideas (not code or wording). Gaps found: no at-a-glance facts, no measured numbers, no career timeline, certificates summarised in one line, and no security headers.

**What changed**
- About: a key-facts card (location, years with young people, current role, Gibcom start, studies, MBCS).
- Superpowers: a by-the-numbers strip (20 years, 10 years, 500+ customers, 25+ certificates and courses, 25+ tracks).
- New "The tracklist" section: the career timeline from LinkedIn dates, numbered like an album running order to fit The Unsaid Sound theme.
- Qualifications: an expandable list of 25 certificates and short courses grouped by provider, with dates, taken from LinkedIn.
- `customHttp.yml`: Content-Security-Policy (scripts only from this site; third-party frames limited to the booking, video and podcast providers), HSTS, nosniff, Referrer-Policy, Permissions-Policy, X-Frame-Options, and a week-long cache for `assets/`.
- Moved the inline case-study script out of `project.html` into `js/project.js` so the CSP can block inline scripts.

**Tested** with the CSP header actually enforced by a local server: 8 routes at 320, 390, 768 and 1280 px, zero CSP violations, zero console errors, zero horizontal overflow; case studies, certificate list and booking embed still work.

**Note for later:** if the contact form uses a Lambda function URL instead of API Gateway, add its domain to `connect-src` in `customHttp.yml`.

## 28 October 2026, afternoon: Day 2, coding agent connected to AWS

- Installed AWS CLI 2.39.0, uv 0.13.6 and Claude Code 2.1.312 on Windows with the official installers.
- Fixed IAM user `gibson-admin`: reset its console password (the Day 1 one was never confirmed) and added MFA.
- `aws login` with profile `gibson-portfolio` as `gibson-admin` (first attempt picked up a root browser session; logged out and redid it).
- Ran the Agent Toolkit for AWS setup: 24 AWS skills, AWS MCP Server added to Claude Code. Fixed the MCP entry to use the profile.
- Added `CLAUDE.md`: project rules first, then the official AWS agent rules between markers.
- Health check `scratch/check-day2.ps1` (read-only): all four MCP servers connected; Claude Code called STS through aws-mcp and reported `user/gibson-admin`.
- Docs: `docs/day2/` report, runbook, evidence index and case study.

## 28 October 2026, evening: The mixing desk is live (creative feature)

- `js/desk.js`: seven channel faders plus a master, built on the Web Audio API. Each fader reveals one strand of my story; with the sound on it fades in that channel's ambient loop (150 ms ramps, a perceptual volume curve, LED meters driven by analysers).
- Sound never autoplays: "Turn the sound on" starts it, and it pauses when the tab is hidden. The stories work with the sound off, by keyboard, and without hover; the seven stories also stay readable as text below the desk.
- Studio channel unlock: push to 100 and hold for two seconds (a glowing ring shows progress; dropping below 100 cancels). It unlocks The Unsaid Sound, with a click-to-load YouTube player for Invincible Battles (the desk ducks while it plays).
- Studio audio: a soft pad generated in the browser stands in until the Invincible Battles master stem is added as `assets/audio/studio.mp3`.
- Presets: "Mix my story" and "All faders down". Reduced-motion respected.
- Tested with the CSP enforced: keyboard, mouse drag, unlock and cancel, audio load (meters lit), YouTube embed, presets; no overflow at 320, 390, 768 and 1280 px; no console errors.
- Content fixes: the unlock text no longer promises a 30-second excerpt that does not exist yet; Security channel colour made visible on the dark board.

## 28 October 2026, evening: Insights hub redesign

- Five topics now have their own colour, line icon and one-line description (`js/insights.js`): AI & Automation, Digital Marketing, Cybersecurity, SEND & Inclusive Education (spelled out as Special Educational Needs and Disabilities), Music & Creativity.
- "Browse by topic" tiles at the top of the hub, showing article counts or "First article coming soon"; clicking a tile filters the list and shows a category header.
- Honest placeholders: while a topic has nothing published, a dashed "Coming soon" card appears, with no invented titles, dates or reading times.
- Article cards redesigned: category label, tags, whole card clickable; article headers take the category colour.
- Tested with the CSP enforced: tiles, filters, search, empty and no-result states, category URLs; no overflow at 320 and 768 px; article layout previewed with labelled samples in a test browser only (nothing published).

## 28 October 2026, evening: Birmingham news panel (prepared, not yet deployed)

- Decision: show local news as a clearly separate, labelled panel ("Birmingham news, from Birmingham Live"), headlines and links only, never mixed with my own articles.
- `backend/news-lambda/index.mjs`: Node.js 20 Lambda, no dependencies, reads the RSS feed, keeps only title, https link on the publisher's host and date, caches for 15 minutes, serves stale data if the feed fails.
- `js/news.js` + panel slot on the Insights page: hidden until `NEWS_ENDPOINT` is set and the call succeeds; all text escaped.
- Tested locally: sample feed parsing, rejection of `javascript:` and off-site links, HTML stripping, caching; panel success, failure and switched-off states under the CSP.
- To do: confirm the feed URL and the publisher's RSS terms, deploy Lambda + API Gateway (`backend/news-lambda/README.md`), set the endpoint.
- Update: news cards redesigned as a themed grid. Each headline gets a graphic chosen from its wording (Travel, Weather, Sport, Business, Civic, What's on, general) instead of the publisher's photos, which belong to Reach plc or picture agencies and are not licensed for this site. The function now also returns a one-sentence preview from the feed summary, capped at 160 characters. Tested at 1280 and 390 px.

## 28 October 2026, 18:20: Birmingham news panel deployed

- Ran `backend/news-lambda/deploy-news.ps1` as gibson-admin: feed check (25 stories), IAM role `portfolio-news-role` (CloudWatch Logs only), Lambda `portfolio-news` (Node.js 20, arm64, 128 MB, 10 s), HTTP API `portfolio-news-api` with `GET /news`, CORS limited to the Amplify site, throttling 10 burst / 5 per second. Function test and public endpoint test both returned 6 headlines.
- First run failed: PowerShell variable names are case-insensitive, so `$fn` overwrote `$Fn` (the function name). Renamed and re-ran; the script reused the role it had already created.
- Fix after seeing real headlines: serious stories (crime, deaths, accidents, police) now always get the neutral graphic, so a fatal stabbing mentioning "roads" can never be labelled "Travel".

## 28 October 2026, evening: What's On becomes the primary feed; article draft; AWS write-up; Studio prep
- Insights: the news panel is now **What's On in Birmingham**, moved to the top of the page. Tabs: All What's On (default), Food & drink, Family & kids, Music & nightlife, Latest news. Business is not offered: Birmingham Live's business RSS was empty or missing when checked. New What's On themes (live music, theatre, food, family, arts, events); serious stories still get the neutral graphic. Empty, error and loading states per tab.
- Lambda `portfolio-news`: fixed list of sections (`?section=`), unknown ones rejected, What's On sections only pass links under `/whats-on/`, per-section cache, 9 items. Needs `deploy-news.ps1` re-run to go live.
- New Insights topic: What's On Birmingham (placeholder until the first article is published).
- First article drafted (evergreen, sources checked 28 October 2026): `content/drafts/` (git-ignored) plus a review copy in Claude Docs. Not published.
- `docs/AWS-SERVICES.md`: services by status (verified, pending, planned), with a read-only evidence script `docs/evidence/collect-aws-evidence.ps1`.
- Studio: `scripts/prepare-studio-audio.sh` ready to turn the Invincible Battles master into `studio.mp3` and `invincible-clip.mp3`, keeping the original in `raw-audio/`. Playback, fader and mute path tested with a test tone in the test browser only. The master file itself has not been supplied yet.
- 19:05: deployed and pushed (`2705cd3`). Live check in Chrome: panel at the top, five tabs load, links open Birmingham Live. Found shopping deals and a competition in All What's On, so the Lambda now accepts only event sub-sections and cards take their theme from the publisher's sub-section (e.g. a Diwali story in Family & kids gets the Family graphic). Needs one more deploy-script run.

## 29 October 2026, morning: checks, fixes and evidence
- Live What's On check (07:30 UTC): panel first on Insights, all five tabs load, every link is https on www.birminghammail.co.uk with `target="_blank"` and `rel="noopener noreferrer"`, two sample links matched their headlines. Found "Â·" in the card date line.
- Fix: `js/news.js` is now pure ASCII (`&middot;`); `deploy-news.ps1` reads and writes `js/news.js` as UTF-8 and leaves it alone when the endpoint has not changed.
- Security headers verified live; no change needed. Evidence: `docs/evidence/2026-10-29-live-checks.md`.
- Evidence script: CloudWatch section now makes one public test request and finds its REPORT line; Budgets section lists thresholds, alert state and masked recipients; a masked copy is saved to `docs/evidence/` for review.
- Studio: placeholder made explicit with `stemReady: false` (no request for the missing file); status line says Studio is a placeholder; desk goes fully silent while the track video is open; a stem that fails to load is named in the status line.
- Article draft re-checked: Birmingham Museum & Art Gallery gallery list and Opheem's two Michelin stars corrected. Still unpublished.
- Report: `docs/2026-10-29-completion-report.md`.
- 07:56 UTC evidence run (`docs/evidence/aws-evidence-2026-10-29.txt`): Amplify jobs 16 to 20 succeeded; Lambda, role and API configuration read back; CloudWatch logged the test request at 07:57:13 UTC; budget 13 USD monthly with 80% actual and 100% forecast email alerts; no contact Lambda, SES in sandbox. Evidence script fixed (a PowerShell quoting error on line 38) and parse-checked.

## 29 October 2026, morning: SEND Life Transition video podcast section
- Replaced the podcast placeholder ("Podcast player coming soon") with a SEND Life Transition section: circular channel logo, "Video podcast" label, introduction, "Visit the YouTube channel" and "Subscribe on YouTube" links, and two episode cards.
- Episodes checked on YouTube (29 October 2026): "Navigating and Managing Emotional Experience in College" (3cPgHy1TrQ0, 12 January 2026, 12:08, latest, summary from its transcript) and "SEND Life Transition | Official Channel Introduction" (UhY_1r3UIg8, 12 January 2026, 0:08). Both public, embeddable, owned by @SENDLifeTransition, automatic English captions.
- Players are click-to-load from youtube-nocookie.com, no autoplay on page load, one video at a time; starting a podcast video pauses the desk and closes the Studio video, and the other way round.
- Episode data in `js/podcast.js`; VideoObject structured data in `index.html`; navy, electric blue and orange colours scoped to the section; "Podcast" added to the main navigation. Logo credited in `CREDITS.md`.
- The second link's 43-second start time is kept until confirmed.

## 29 October 2026, 09:15: approvals from Gibson (retention, article, 404)
- Article "What's On in Birmingham: A Guide to Discovering Local Events and Experiences" moved from the private draft into `js/insights.js` with `status: "published"`, `published: "2026-10-29"`, featured. Two wording tweaks only ("at the top of my Insights page"). Added to `sitemap.xml`. Draft copy stays in `content/drafts/` (git-ignored).
- `404.html` links made root-relative (`/css/styles.css` etc.) so the page keeps its styling at any missing address, and marked `noindex`.
- Prepared `scripts/aws/apply-approved-changes-2026-10-29.ps1`: sets 30-day retention on `/aws/lambda/portfolio-news` (eu-west-2) only, and points the Amplify catch-all rule at `/404.html` with status 404, keeping a backup of the original rules and printing rollback commands. To be run by Gibson after this commit deploys.

## 29 October 2026, midday: two SEND articles adapted from SEND Life Transition videos
- Videos checked on YouTube: "SEND Life Transition: A Digital Support Initiative for Youth Emotional Wellbeing" (zKX9z3C3F0I, 14 June 2026, 2:08) and "Foundations of Safeguarding & Thresholds of Need" (qxrz39TA9Vs, 29 June 2026, 3:13); both public, embeddable, owned by @SENDLifeTransition, automatic English captions. Full transcripts read.
- Published in `js/insights.js` (category `send`, 29 October 2026): `send-life-transition-digital-wellbeing-support` and `safeguarding-thresholds-of-need-birmingham`. Safeguarding facts checked against Keeping children safe in education 2026 (in force 1 September 2026) and Birmingham Right Help, Right Time Version 7 (June 2026); the video's description of the amber layer is corrected in the text.
- Article pages now support a "Watch the video" section (click-to-load youtube-nocookie player, chapter buttons from verified timestamps, Watch on YouTube link, VideoObject inside the BlogPosting data) and a "Read the article / Watch the video" choice. SEND cards show "Read article" and "Watch video". "Back to <category> insights" link added. Links to this site now open in the same tab.
- New covers in `assets/img/insights/` built from the channel logo. Sitemap updated.
- 12:02 UTC: SEND articles live (`9d4a2b7`), checked in Chrome: both cards in the SEND filter with Read article and Watch video; both pages render with their video; the safeguarding video played from the live page; no console errors.
- 11:59 London: approved AWS changes run. Log retention on `/aws/lambda/portfolio-news` now 30 days (was never expires). Amplify catch-all rule set to `/<*>` -> `/404.html` with status `404`, which turned out to redirect to /404.html with HTTP 200. Script corrected to status `404-200` (serves /404.html in place with HTTP 404, as the original rule did for /index.html); to be re-run.

## 29 October 2026, afternoon: site-wide theme system (Purple, Sky Blue, White)
- One stylesheet, three themes chosen by `<html data-theme>`. Hard-coded colours in `css/styles.css` and `css/desk.css` replaced with semantic tokens (surfaces, text, controls, borders, focus, shadows, glows, inputs, states, category text, desk hardware, decorative waves); Sky Blue and White are token overrides only. Purple values unchanged.
- `js/theme-boot.js` (blocking, in every page head) sets the theme before paint from the saved preference or the fortnightly schedule (anchor 29 October 2026 00:00 Europe/London; Purple, Sky Blue, White; 14 days each). `js/theme.js` adds the Appearance button (header and mobile menu), the Appearance panel and the non-blocking first-visit chooser, syncs tabs and switches at the next boundary.
- One localStorage key, `gn-appearance`. Cookies page, privacy notice and FAQ updated to say so. Cookies table made keyboard-scrollable.
- Tested locally: 64 behaviour checks (schedule boundaries, both clock changes, preferences, storage blocked and corrupted, tabs, timer, no JavaScript, mobile) and axe WCAG 2.1 AA on ten pages in each theme at 1280 and 390 px, no violations. Details in `docs/THEMES.md`.
- 13:20 London: theme system live (code in `ffd6fc7`, which also carries the AWS evidence; `67936fa` updates the evidence file). Checked in Chrome on the live site: first-visit chooser shown with Purple preselected, Sky Blue preview and "Use Sky Blue" saved, Sky Blue carried to the SEND article, White and Automatic applied from the Appearance panel without a reload, status read "Automatic, currently Purple. Changes to Sky Blue on 12 November.", no console errors. Test preference removed afterwards.
- Custom 404 confirmed live: `/no-such-page` returns HTTP 404 with the "Page not found" page (Amplify adds a trailing slash); `/a/b/c` returns 404. The script's own checks show code 0 for these on Windows PowerShell 5, a quirk of how it reads the redirect, not a fault in the rule.

## 29 October 2026, afternoon: mobile and desktop audit fixes
- Header: no longer clips "Hear my story" at 320 px (Menu shows its icon only up to 400 px) and no longer overflows between 901 and 1120 px (navigation collapses into Menu up to 1120 px; the Appearance button shows its swatch only up to 1280 px). The Appearance button is now in each page's HTML, hidden when JavaScript is off, so the header does not shift when scripts run. The mobile menu scrolls when it is taller than the screen (phones in landscape).
- Layout shift: Insights, article and project pages reserve a screen of height and the Insights controls appear once rendered. Lab CLS on desktop fell from 0.84 to 0.02 or less.
- Images: hero photo in WebP at 480, 800 and 1200 px with `srcset`, `fetchpriority="high"`; Insights covers in WebP at 800 and 1600 px. JPGs kept as fallbacks and for social previews.
- Fonts self-hosted (Sora, Source Sans 3; SIL OFL), preloaded, no request to Google. Cookies page and privacy notice updated.
- Touch and reading: larger fader grips on phones, 12 px channel labels, 44 px targets for the wordmark, text links and footer links, `[hidden]` always hides, long headings wrap at 320 px. Insights on phones: compact two-column topic tiles, and the featured card only shows in the all-insights view, so a chosen category's articles appear about 1,400 px sooner.
- Checks: overflow sweep 300 to 1940 px, scans at ten viewports on 19 pages, 58 click-through checks per width (320, 390, 768, 1024, 1280), 64 theme checks, keyboard and reduced-motion pass, axe WCAG 2.1 AA in three themes (no violations), Lighthouse lab runs. Chromium only; Firefox and WebKit were not available.

## 29 October 2026, evening: home page portrait reel
- The hero photo is now a five-slide reel: the original portrait first, then two silent six-second clips and two more photos supplied by Gibson. Accepted as an exception to the no-autoplay rule on these terms: no audio track, a visible Pause button, starts paused for reduced motion and Data Saver, pauses off screen, on hover or focus, in a hidden tab, and when the desk or a podcast video starts. `AUTOPLAY` in `js/hero.js` switches the automatic movement off.
- Nothing else loads with the page: each slide is fetched shortly before it shows, and the opening photo stays 8 seconds. Lab result on a phone: performance 95 to 98, layout shift 0.
- Not used: the photo with Gibson's son (awaiting Gibson's decision), the cherry blossom photo (other people at the edges), the third clip (possible second person in the background) and the later part of the headphones clip (shows a product web page).
- Mobile test of the reel (Chromium phone emulation: iPhone SE, iPhone 13, Pixel 7, Galaxy S9+, iPad Mini, iPhone 13 landscape; 42 checks) found and fixed: Play did nothing after a tap on phones (tapping gave the button focus, which paused the reel), no swipe, photos soft on high-density screens, controls off screen in landscape, and the first-visit chooser covering the whole portrait on phones. Swipe left or right now changes slide; 1080 px photo sizes added; landscape shows a smaller reel; the chooser is shorter on phones.

## 30 October 2026, morning: reel decisions
- Gibson confirmed the reel should move by itself (no change needed) and asked for the photo with his son to be added. It is now slide 4 of 6, shown whole (it is a landscape photo) over a blurred copy of itself; his son is not named on the page.

## 30 October 2026: project logos replace the initials
- Six of the seven project cards and case-study headers now show the project's own logo instead of initials. Birmingham Local Biz Support keeps "BL" until its logo is supplied (the upload set had no matching file).
- Case-study pages: the logo sits beside the title on wide screens and above it on phones; the title stays as real text. Wide wordmarks are up to 340 px wide, square badges up to 170 px, phones 120 px. Width and height attributes reserve the space, so nothing jumps while it loads.
- Hover (mouse only): lifts 3 px, grows to 1.04 and gains a soft glow in the project's colour over 250 ms, with a tilt of at most 3 degrees that follows the pointer and resets when it leaves. Nothing moves on touch screens or with reduced motion. Logos are not links and add no tab stops. On cards the image is decorative (the project name is next to it); on case studies it has alt text such as "AIBOS Command Centre logo".
- If a logo file fails to load, the project name appears in its place and the browser console says which file failed.
- Navy wordmarks (Clara, AIBOS) and the portfolio badge keep their supplied white background, so they read on the dark themes.
- To replace a logo later: put the new file in `assets/img/logos/`, then edit the project's `logo` entry in `js/projects.js` (src, width, height, shape "wide" or "square", plate true if it needs the white backing, alt). Removing the entry brings the initials back.
- Checks: seven pages at 360, 390, 768, 1024, 1440 and 640 px (1280 at 200% zoom) in all three themes, no overflow, overlap, failed requests or console errors; 55 logo checks (alt text, hover, tilt limit, reset, reduced motion, touch, keyboard, fallback, navigation between projects, reload); existing suites 64/64 theme, 58/58 click-through, 20/20 reel, 42/42 mobile; axe on the home page and all seven project pages in three themes at 1440 and 390 px: no new issues (one existing best-practice note on the home page's complementary landmark).

## 30 October 2026, afternoon: all seven logos, transparent
- Birmingham Local Biz Support now has its logo, so no project shows initials. Its black background was made transparent: only the black touching the edges was removed and the pin's soft edge was kept, so no part of the artwork changed.
- Clara, AIBOS, the portfolio badge and The Unsaid Sound now use the transparent versions Gibson supplied instead of the white or purple-square ones. Every logo file is now transparent.
- Clara, AIBOS and The Unsaid Sound have dark lettering, which cannot be read on the Purple and Sky Blue themes. On those two themes they sit on a soft light surface; on the White theme they have no backing at all. Set `plate: false` in `js/projects.js` to remove it.
- New shape "landscape" (The Unsaid Sound) sits between the wide wordmarks and the square badges.
- Checks: seven pages at 360, 390, 768, 1024, 1440 and 640 px in all three themes, no overflow, overlap or errors; 63 logo checks; 64/64 theme, 58/58 click-through; axe on the home page and seven project pages in three themes, no new issues.
- Later: Gibson supplied a white-lettered transparent version of The Unsaid Sound logo. It now shows on the Purple and Sky Blue themes and the purple version on the White theme, switching instantly when the visitor changes theme, so The Unsaid Sound no longer needs a light backing. A logo can have this second version through its `dark` entry in `js/projects.js`. The badge he sent at the same time is identical to the one already in use, so nothing changed there.

## 30 October 2026, evening: website review recommendations, first release
Worked through the "Fix and verify first" list in the 30 October recommendations brief, in order.
1. Contrast: channel colours now come from the --ch-* theme tokens (js/channels.js and the homepage use `var(--ch-*)`), so each theme supplies a version that passes 4.5 to 1 as small text. Purple-theme Machine #B07CFF and Studio #FF4D6D; Sky Blue gets lighter Security, Machine and Studio. Purple primary hover is now #8D24F0 (white text 5.76 to 1; was 3.8). Checked by sampling painted pixels behind every text element on the home page in all three themes, at rest, with all faders up, Studio unlocked and on hover: no failures.
2-3. Contact: two choices, Send an email and Book a 30-minute call. Removed the unfinished welcome video, the invitation to the hidden form and the two-working-day promise (Gibson's decision). The booking card no longer claims "in your time zone" until the scheduler is checked.
4. Appearance: Purple is the default; the first-visit chooser is gone; White, Sky Blue and Automatic are choices in Appearance. Navigation labels are Work, Stories, About, Insights and Contact, and the highlight clears in sections without a nav item instead of leaving the last one marked.
5. Homepage order: introduction, selected work, the desk, about, superpowers, tracklist, podcast, contact. New hero wording (Gibson approved the report's version), Explore my work and Get in touch, and a smaller link to the desk. On phones the introduction comes before a smaller portrait. Qualifications and the full tracklist sit behind labelled expansions. Calmer glow on the dark themes.
   Desk on screens up to 760 px: one row per channel with a horizontal label, a horizontal fader and the value; Master separate; the story opens straight after the row that moved, without moving focus; a short delayed announcement of the story title for screen readers. Desk labels are 16 px. A "Read the seven stories" link sits before the desk. The story-beside-the-desk layout for wide screens was tried and dropped: at 16 px the eight labels did not fit beside it.
6. Selected work: this portfolio, Gibcom and Clara, with genuine screenshots (the desk, and the Gibcom home page captured 30 October 2026) and Clara's logo until approved screenshots exist. Every project has a status from its record; Clara and AIBOS say what will be measured instead of inventing outcomes.
7. Insights: the featured original article first, then Latest articles with one set of filters (only topics that have articles), a single Coming next note, then three What's On headlines with a link to the new insights/whats-on.html.
8. Case studies are generated into projects/<id>.html by `node scripts/build-projects.mjs` (run after editing js/projects.js; the pages are committed, Amplify still has no build step). Each page has its content, title, description, canonical URL and absolute Open Graph image in the HTML. Old project.html?id= links forward. Sitemap updated; the homepage og:image is now absolute.
- Measured (Lighthouse lab, local server, not field data): home mobile 98 performance, LCP 2.1 s, CLS 0.004; home desktop 100; portfolio case study mobile 99. Accessibility, best practices and SEO 100 on both.
- Checks: 45 new checks for these changes, 63 logo checks, 47/47 click-through at 390 (fewer than before because the topic tiles are gone), 20/20 reel, 42/42 mobile, layout scan of 20 pages at ten widths (no overflow, no text under 14 px), axe in three themes on twelve pages (no issues; the About side panel is now a div, which cleared the one remaining best-practice note).
- Still Gibson's: rename the iMeetify event to "Project discovery call with Gibson", show Gibson Nyendwa as host and test a booking across the clock change; confirm Clara's status; approved Clara screenshots; the two new articles (AI build, digital marketing); the five-person phone test.

## 30 October 2026, late afternoon: Day 2 re-checked against the published guide
- AWS published the Day 2 article ("How to connect your coding agent to AWS") after the setup was done on 28 October. Compared it step by step: `docs/day2/AWS_Day2_Guide_Recheck_2026-10-30.md`.
- Re-run today, read-only: signed in as `gibson-admin` (not root) in eu-west-2; `aws agent-toolkit update-skill --all` updated one skill; `aws-mcp` Connected; health check 20 of 20, "ALL CHECKS PASSED" (closes the outstanding Day 2 evidence item).
- The guide's own check prompt, run as `claude -p`, could not call AWS at first because non-interactive mode cannot approve the AWS tools. With `--allowedTools "mcp__aws-mcp"` it passed: MCP connected, signed in as `gibson-admin`, Region eu-west-2, read-only calls only.
- Runbook: skills update command, a list command that does not stop at "-- More --", and the 12-hour sign-in note.
- Guidance level set to high (Gibson's choice, new to AWS), recorded as a project rule in `CLAUDE.md`.

## 30 October 2026, evening: Day 3 checked against the published guide
- AWS published "How to plan and build your portfolio" on 29 October, after this site was built. Compared it step by step: `docs/day3/AWS_Day3_Guide_Check.md`.
- Repository check: public, GitHub and the local copy both at `d1ab957`, `index.html` at the top level, no access keys, no full account ID, only the public enquiries email.
- The one gap was a written `plan.md`. Wrote it up from what is already on the site; it stays on my computer (added to `.gitignore`), as the guide advises.
- `README.md` brought up to date: current sections, folders, and how to rebuild the case-study pages.

## 30 October 2026, evening: Day 4 checked against the published guide; submission guide
- AWS published "How to put your website online" on 30 October. The site has been on Amplify Hosting since 27 October; compared step by step in `docs/day4/AWS_Day4_Guide_Check.md`.
- Live checks, read-only: HTTPS; home, case study, Insights and What's On pages 200; styles, scripts and audio served; the Day 3 commit `506f886` is live; missing pages return the 404 page with status 404; all six security headers present; 492 file references checked for upper/lower-case mismatches, none found.
- Added `docs/SUBMISSION-GUIDE.md`: where each day stands, the steps to finish before 6 November, material for the submission form, and how to take the site down after judging.

## 30 October 2026, evening: Clara's status corrected
- Gibson confirmed Clara is still in development, as part of the private AIBOS Command Centre that runs on his own computer. The case study had said she answers the Gibcom line; it now says she is being built to, and is not taking calls yet. Status, summary, role and approach updated in `js/projects.js`, the home page card and the no-JavaScript list; case-study pages rebuilt.

## 30 October 2026, evening: bookings moved from iMeetify to Calendly
- Gibson set up Calendly and did every sign-in himself. Event "Project discovery call with Gibson": 30 minutes, one-to-one, Monday to Friday 9:30am to 5pm UK time, weekends closed. Meeting options Google Meet and Zoom (Zoom still to be connected by Gibson). Google Calendar for info@gcmarketingsupport.co checks for clashes and receives the bookings.
- Public page checked: https://calendly.com/gcmarketingsupportbookings/discovery-call loads, shows weekdays only, first slot 9:30am and last 4:30pm.
- Every "Book a call" link now points there (home page, footers on all pages, case-study pages rebuilt, FAQ). "Show calendar here" still loads the calendar only when asked, now from calendly.com; `customHttp.yml` frame-src swaps cal.imeetify.com for calendly.com.
- Privacy notice, cookie notice, terms and FAQ name Calendly instead of iMeetify.
- Checks: 47/47 click-through at 390 px (the booking frame loads only on request, no CSP error), 45 recommendation checks, 63 logo checks, 20/20 hero.

## 30 October 2026, evening: About heading becomes a moving text banner
- "Twenty years of showing up" now sits in a raised deep-purple banner above the About columns. The words travel slowly to the right, leave at the right edge and come back in from the left. Each pass changes the word colours between orange, white and sky blue in a fixed three-step order. Colours change only while a copy is out of view.
- The real H2 stays the one heading screen readers hear; the copy used for the seamless loop is hidden from them. A "Pause animation" / "Resume animation" button (keyboard operable, visible focus) stops the words where they are and resumes from the same place. Resting the mouse on the words also pauses them.
- Reduced motion, no JavaScript and print all show a static heading that wraps normally (black text in print). The banner stays dark on the White theme so the white lettering still reads.
- New `js/text-banner.js` (no library). Speed, direction and gap are `data-speed`, `data-direction` and `data-gap` on the banner in `index.html` (36 px per second, right, auto). Colours, size and padding are CSS variables under "Moving text banner" in `css/styles.css`.
- Checks: 73 new banner checks at 320, 390, 768, 1280 and 1440 px (position, direction, one exposed H2, anchor kept, no page-wide scroll, no collisions, pause and resume by keyboard, colour order 1-2-3 repeating, no colour change in view, reduced motion, no JavaScript, print, contrast in all three themes: lowest 6.65 to 1, orange on Sky Blue). axe on the home page in three themes at 1440 and 390: no issues, layout shift under 0.05. Click-through 47/47 at 390 px; at 1280 px the existing "All faders down" check is intermittent with or without the banner (timing in the test, not the site).


## 30 October 2026: personal studio typography and layout

Prepared a review version following Gibson's request for a professional, distinctive portfolio, with the Samsung News screenshots as a typography reference. Inter is a web alternative, not a claimed identification or copy of Samsung's proprietary lettering.

- Replaced active Sora / Source Sans 3 styles with self-hosted Inter variable normal and italic fonts, Latin subset, from `@fontsource-variable/inter` 5.3.0. Included the OFL licence and updated font preloads throughout the HTML and project-page template. Existing font files remain as historical assets.
- Reduced the desktop main heading from a maximum 76.8px to 52px, section headings from 44px to 36px, and introduction from 25.6px to 20px. Kept the body at 18px on desktop and desk channel labels at 16px. Sizes use relative units; font weights and line height are explicit.
- Muted the Purple theme to plum and soft lilac; removed the decorative hero glow and waves, heavy button shadows and repeated boxed project treatment. Kept all three colour themes and existing preference behaviour. Photographs, logos, biography and project facts are preserved.
- Made the first selected project a wide image-and-text feature, followed by two smaller projects. The project directory uses compact logo-and-title rows with fine dividers. The desk uses matte panels and tabular monospace values while retaining the channel colours.
- Simplified the narrow header into one row. Stories stays in the menu and the introduction still links directly to the desk. Secondary desk actions sit together on phones. Header navigation retains a minimum 44px target height. Fixed narrow no-JavaScript project-grid overflow.
- During normal-motion interaction checks, found the existing preset timer race: reset or a manual fader move could be overwritten by remaining Mix my story steps. Pending preset timers now cancel on reset, manual input and a fresh mix.

Validation used a local static server with the current `customHttp.yml` CSP enforced, Playwright and a disposable Chromium 153 runtime outside the repository. The Browser extension's js tool was not exposed; the cloud browser could not access this workspace's localhost preview. No project dependency or AWS configuration was added.

Passed: original introduction-copy comparison; actual Inter font loading; desktop computed type sizes; project filtering and restoration of all seven projects; keyboard story reveal with sound off; mix/reset; cancellation of pending preset steps after reset and manual input; audio power, local loop loading and live meters; Studio unlock; mobile menu and inline story placement; seven case studies, FAQ and three legal pages; 320px no-JavaScript fallback. There was no horizontal page overflow at 320, 390, 768, 1024 and 1440px across Purple, Sky Blue and White, and no browser console errors, page errors or missing local assets in the checked routes.

Compared baseline and revised screenshots for type scale, header, first-viewport composition, project hierarchy, palette, photographic treatment and mobile desk controls. Default-theme text contrast checks: body 14.09:1, muted text on the panel 8.34:1, and primary button text 10.27:1. These are targeted checks, not a full accessibility certification. Firefox, Safari, physical Android/iOS devices and production deployment remain outside this local validation. The existing Studio audio placeholder remains as documented in channels.js.

Delivery: review branch only. A push to main publishes automatically, so this change is prepared for review without merging or changing AWS resources. Reverting this change restores the earlier typography and styling; appearance preference keys are compatible.

## 30 October 2026, night: studio redesign reviewed; "Hear my story" kept on phones
- Reviewed the personal studio branch (Inter, smaller headings, matte plum and lilac Purple theme, new project layout, mix-timer fix) before merging. It is built on the latest main, so the moving About banner and Calendly links are included and unchanged.
- One fix: the branch hid the "Hear my story" button on screens 470 px wide and narrower. That button is the visible hint for the mixing desk, which the Day 3 guide asks for, so it stays. On phones the header Appearance switch gives way instead (Appearance is still in the menu), so the header remains one row from 320 px up.
- The mix-timer fix in this branch explains the intermittent "All faders down" result noted earlier: it was a real race in the site (pending "Mix my story" steps lifting faders after reset), not test timing.
- Checks on the merged result: click-through 47/47 at 320 and 390 px and 41/41 at 1280 px; banner 73/73; recommendation checks 45/45; axe on 12 pages in three themes at 1440 and 390 px, no issues and layout shift under 0.05; header one row with no overflow at 320 to 520 px; Appearance opens from the menu on phones. The logo hover tilt checks no longer apply because the branch removes the tilt on purpose.

## 30 October 2026, late: motion hero (review, not yet pushed)
- Added a moving backdrop behind the home page hero, at Gibson's request: seven waveform ribbons in the mixing-desk channel colours (read from the theme's --ch-* variables), drawn in perspective so they recede towards the photographs. The pointer gently leans the waves on desktop. This brings back a decorative layer that the studio redesign removed earlier today, so it is kept quiet behind the words by a fade mask.
- New file js/hero-motion.js (canvas 2D, no libraries, no network requests). One canvas element added to index.html; styles appended to css/styles.css. The existing portrait reel is unchanged.
- Motion rules kept: one still frame for reduced motion and Data Saver; stops while the hero is off screen or the tab is hidden; about 30 frames a second; colours refresh when Appearance changes; canvas is aria-hidden. Headline, introduction and photo get a short rise-in on load, also off for reduced motion.
- Checks: moving in normal motion and still under reduced motion; no console or page errors; no horizontal overflow at 320, 390, 768, 1024 and 1440 px; Purple, Sky Blue and White themes reviewed by screenshot; the current CSP allows it (script-src 'self'). Safari, Firefox and real phones not yet checked.

## 1 November 2026: cinematic video hero
- The home page hero now plays a silent night-time waterfront loop (city skyline, shining water, passing boats) behind the introduction, at Gibson's request for a cinematic look. It replaces the waveform-ribbon canvas added on 30 October (`js/hero-motion.js` is no longer loaded and is removed), so there is only one moving background.
- Footage: Gibson's licensed clip of Da Nang, Vietnam (32.9 s, 2560 x 1440, 24 fps, 56 MB with audio). Checked frame by frame: no people; the tower screen shows "I love Da Nang" and festival text, and hotel signs were readable. Gibson chose to use the scene as it is but asked for the hotel logos to go, so the Marriott, Courtyard and Novotel signs are painted out. The original file is not on the site.
- Exports: muted H.264, fast start, 24 fps, seamless 31.9 s loop (starts at a text-free moment, 1-second crossfade at the join). Desktop 1600 x 900, 7.6 MB; phones get a 540 x 960 portrait crop centred on the skyline, 3.2 MB. Posters: WebP 1920 and 1280 (98 KB, 51 KB), phone 540 and 720 (26 KB, 42 KB), JPEG fallback.
- Layout: cinematic framing. On desktop the sky and skyline stay clear and the name, introduction and buttons sit low on the left like a title card, over water darkened by a bottom fade, a left vignette and a soft shadow behind the text. Phones and tablets open on a picture window of the skyline and water with the name on its faded edge. The portrait reel stays, slightly smaller on desktop. "Explore my work" is orange, the video control and focus rings sky blue; the White theme keeps the hero a dark band so the footage keeps its colour.
- Playback (`js/hero-video.js`): poster first; one file chosen by screen size before the source is set; muted, inline, looping; autoplay promise handled; Pause/Play button with a clear label; pauses off screen and in hidden tabs, and a visitor's pause is kept. Reduced motion and Data Saver: poster only, nothing downloaded, Play available. If the video cannot load the poster stays and the button hides.
- Checks: 83 hero checks (11 sizes from 320 to 1920 px and sideways phones: one file only, original never requested, no overflow, heading below header, 44 px targets, control clear of text, no errors; keyboard pause/resume from the same point; off-screen pause; reduced motion; Data Saver; missing video; no JavaScript; layout shift under 0.02; 150% text). Text contrast measured on the real frames at 12 points in the loop: lowest 6.3 to 1 for the introduction (1280 x 720), every line above 4.5 to 1 in all three themes. Lighthouse lab, home page, local server: mobile performance 64 before (the ribbon canvas blocked the main thread for 3.8 s) and 97 after (30 ms); desktop 100 both; accessibility, best practices and SEO 100. Bytes rise because the video streams after the page has painted.

## 1 November 2026: project logos on one shared stage
- Selected work showed a website screenshot for Gibcom, a desk screenshot for this portfolio and a small Clara logo inside a white plate. The project grid squeezed wide wordmarks into 100 px squares, and case pages used three different treatments. All now use one "logo stage": a light 16:10 surface with a fine border, inset highlight and soft shadow, the same in every theme. Screenshots stay on the Gibcom and portfolio case-study pages under "What it looks like".
- Assets: every supplied file inspected (`docs/LOGOS.md` has the table). Nine of the thirteen uploads matched files already on the site. The Birmingham Local Biz Support pin is on solid black in every version, so a properly keyed transparent copy was made; the AWS Student Builder badge had faint stray specks around it, removed. Logos trimmed to their artwork and saved at two widths; old single-size files removed.
- Optical sizing per logo so wide wordmarks and square emblems look equally prominent; never cropped, stretched or enlarged past the source. Hover lifts linked stages 3 px with a sky-blue edge (150 ms), press sinks them, no movement with reduced motion. The old pointer tilt on case-study logos is retired.
- Fixed on the way: on phones the first Selected work card had collapsed its picture to almost nothing (an `align-items: center` rule meant for desktop).
- Checks: 78 logo checks at six widths from 320 to 1920 px (right logo for each link, 16:10 stages, no stretch or crop, nothing past its file size, decorative alt text in cards and named logos on case pages, no nested links, hover, press, keyboard focus, touch tap opens the project, reduced motion, light stage in all three themes, all seven case pages).

## 1 November 2026: SuperPowers kinetic typography banner
- Fixed the blank space in About: seven SuperPowers cards in an automatic three-column grid left "Now learning: AWS" alone on the last row with two empty cells. The grid is now set explicitly (one column on phones, two from 640 px, three from 1000 px) and a new animated banner fills the rest of that row.
- The banner opens with "Here is Gibson Nyendwa's SuperPowers", holds it for about 5 seconds, shows the six existing SuperPowers one at a time through a moving perspective grid with a slow ring of supporting words behind, then assembles them into a closing composition and loops (about 28 seconds). Wording comes only from the published cards, kept in one editable block in `index.html`.
- Text colours sampled from Gibson's reference recording (magenta #CB00D0, violet #9400F3, turquoise #18FFC4, yellow #FBFF0F, orange #F05D24, blue #3D82ED) on a near-black panel; they stay the same in all three themes. Fonts: Montserrat, Bebas Neue and Great Vibes (OFL, self-hosted, loaded only near the banner). Details, sources and the colour sheet in `docs/KINETIC-BANNER.md` and `docs/kinetic/`.
- New `js/superpowers-kinetic.js` (Web Animations API, no libraries). Pause/Play button; pauses off screen and in hidden tabs and keeps a visitor's pause; static version for reduced motion and without JavaScript; animated copy hidden from screen readers, no live region; transform and opacity only, no flashing.
- Checks: 36 banner checks (exact wording, six widths from 320 to 1920 px, nothing leaving the banner or running under the control across the loop, keyboard Pause/Play, off-screen pause, colours identical across themes, reduced motion, no JavaScript). Regression: click-through 47/47 at 320 and 390 px and 41/41 at 1280 px; hero 20/20; video hero 83/83; moving banner 73/73; recommendations 45/45; logos 78/78; axe on 12 pages, three themes, two widths: no issues.

## 1 November 2026, evening: smaller type and a mobile pass
- Gibson's phone (viewing in the Messenger browser) showed the SuperPowers banner cutting off "Gibson Nyendwa's" at both edges. Cause: the banner's minimum text sizes are in rem, so enlarged phone text pushed the name wider than the banner. Fix: each banner scene is now measured and scaled down to fit (never up), and the still version wraps instead of clipping. Checked at 320 to 412 px with text at 100, 125 and 150 %: no settled word leaves the banner.
- Type scale reduced site-wide at Gibson's request, following published guidance (16 px body on phones, about 1.2 to 1.3 between heading levels): page titles 52 to 42 px on desktop and 34 to 28 px on phones; section headings 36 to 30 px and 28 to 22 px; the moving "Twenty years" banner 48 to 36 px; card headings 20 to 18 px; body text 18 to 17 px on desktop and 17 to 16 px on phones. Details in `docs/TYPE-SCALE.md`. Both stylesheets updated (`css/styles.css`, `css/desk.css`).
- Mobile audit of all 17 pages at 320, 360, 375, 390, 412 and 430 px, landscape, tablet, and 110 to 150 % text. Fixed:
  - Header: with enlarged text on phones up to 344 px wide, "Hear my story" ran off the screen (30 of 42 size and text combinations). The header now drops its controls to a second row only when they do not fit.
  - Contact section: with large text, the email and web addresses pushed the page sideways by up to 45 px. Long addresses may now break.
  - Mixing desk on phones: moving a second fader moved the open story below it, which pulled the fader up under the visitor's finger mid-drag (by 331 px), so the drag stopped. The page now scrolls by the same distance, so the fader stays put (checked on 360, 390 and 430 px).
  - Article breadcrumbs were 20 px tall to tap; now 38 px.
  - The fifth "by the numbers" tile sat alone beside an empty space on phones and tablets; it now spans the row.
- Checks: banner 36/36; click-through 47/47 at 320 and 390 px, 41/41 at 1280 px; hero 20/20; video hero 83/83; moving banner 73/73; recommendations 45/45; logos 78/78; axe on 12 pages, three themes, two widths: no issues; header at 7 widths x 6 text sizes: no clipping.

## 1 November 2026, evening: customer count removed
- At Gibson's request, the site no longer states how many customers Gibcom has worked with. Every "over 500 customers" line is reworded in plain terms (for small businesses, trading since 2016, registered company since January 2019, based in the Colmore Building): home page Selected work and All projects cards, About story, SuperPowers card, mixing-desk Agency story, Gibcom case study (description, overview and outcomes, rebuilt with `scripts/build-projects.mjs`). The "500+ Gibcom customers" tile is removed, leaving four tiles. In the SuperPowers banner, "Over 500 customers" is replaced by "Merchant Center feeds", which is already on the published card.
- Checks: no "500" left in the text of any page; banner 36/36; click-through 47/47 at 320 and 390 px, 41/41 at 1280 px; recommendations 45/45; logos 78/78; axe: no issues.

## 4 November 2026: three new articles and cover photos
- New Insights articles, each sourced and dated (checked 4 November 2026): "Phishing and Fake Invoices: A Plain-English Checklist for Small Businesses" (Cybersecurity; UK Cyber Security Breaches Survey 2025/26, GOV.UK reporting routes, NCSC, ICO), "Google Business Profile: Getting the Basics Right for a Birmingham Small Business" (Digital Marketing; Google's business guidelines and review policy) and "Using AI Tools in a Small Business Without Putting Customer Data at Risk" (AI & Automation; ICO guidance on AI and data protection). The Cybersecurity, Digital Marketing and AI categories now each have an article. No customer numbers, no invented experience; opinion is labelled.
- Cover photos from Unsplash for the three new articles and the existing What's On guide, credited under each cover through a new optional `coverCredit` field (`js/article-render.js`) and listed in CREDITS.md. Photos were chosen from Unsplash pages showing the free Unsplash License; Birmingham photos are tagged Birmingham by the photographer.
- Photo placement: the featured card on the Insights page now shows its article's photo (text beside the photo from 761 px, photo above the text on phones; text only when an article has no photo). In articles the cover sits in the text column with a small credit line beneath it. Card thumbnails stay 16:9 and cropped to fill.
- Accessibility: the Cybersecurity category colour for Insights moved from #5E8FE6 to #6F9CEB, because its card label measured 4.22 to 1 on the Sky Blue theme; it is now 4.93 to 1 (6.0 to 1 on Purple). The mixing-desk Security channel colour is unchanged.
- Pages rebuilt with `scripts/build-insights.mjs`; sitemap updated. Checks at 360 and 1280 px: no sideways scroll, no broken images, no page errors, no em dashes; axe on 12 pages in three themes at two widths: no issues.
