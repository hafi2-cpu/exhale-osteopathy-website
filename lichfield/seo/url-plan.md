# Lichfield Osteopathic Practice: URL plan and redirects

Live site crawled 28 Oct 2026 (Rank Math sitemap, 26 URLs). Live permalinks end in a slash,
so staging uses `/%postname%/` too. Every live URL either keeps its address on the new site
or gets a 301 to the closest page.

## Kept (same URL on the new site)

| URL | Live title | New page |
|---|---|---|
| `/` | Lichfield Osteopathic Practice | Homepage |
| `/osteopathy/` | Osteopathy - LOP | Osteopathy (treatment template) |
| `/peadiatric-osteopathy/` | Peadiatric Osteopathy - LOP | Baby & Paediatric (Cranial) Osteopathy. Slug kept as spelt, it is the indexed URL |
| `/massage/` | Massage - LOP | Massage (treatment template) |
| `/pricing/` | Pricing — Lichfield Osteopathic Practice | Our Fees |
| `/contact/` | Contact — Lichfield Osteopathic Practice | Contact |
| `/meet-the-team/` | Meet The Team — Lichfield Osteopathic Practice | Meet the Team |
| `/hafi-rahman/` | Hafi Rahman — Lichfield Osteopathic Practice | Profile |
| `/david-brown/` | David Brown B.Sc. (Hons) Ost — Lichfield Osteopathic Practice | Profile |
| `/emma-thompson/` | Emma Thompson - LOP | Profile |
| `/zoe-goodwin/` | Zoe Goodwin - LOP | Profile |

## New pages (not on the live site)

| URL | Suggested title |
|---|---|
| `/about/` | About Us \| Lichfield Osteopathic Practice |
| `/new-patients/` | New Patients: Your First Appointment \| Lichfield Osteopathic Practice |
| `/physiotherapy/` | Physiotherapy in Lichfield \| Lichfield Osteopathic Practice |
| `/acupuncture/` | Acupuncture in Lichfield \| Lichfield Osteopathic Practice |
| `/laser-therapy/` | Laser Therapy in Lichfield \| Lichfield Osteopathic Practice |
| `/emre-tosun/` | Emre Tosun, Registered Physiotherapist \| Lichfield Osteopathic Practice |
| `/back-pain/` and the other 10 condition pages | <Condition> Treatment in Lichfield \| Lichfield Osteopathic Practice |

Note: `/about/` was a 404 on the live site, so it needs no redirect.

## Changed: 301 redirects to add at launch

| From (live) | To | Why |
|---|---|---|
| `/cmsms_teacher/freta/` | `/freta-teklesenbet/` | Old theme's "teacher" post type is not carried over; Freta becomes a normal page like the others |
| `/cmsms_teacher/emma-thompson/` | `/emma-thompson/` | Already redirects on live; keep it |
| `/cmsms_teacher/david/` | `/david-brown/` | Already redirects on live; keep it |
| `/cmsms_teacher/hafi/` | `/hafi-rahman/` | Already redirects on live; keep it |
| `/cmsms_teacher/zoe/` | `/zoe-goodwin/` | Already redirects on live; keep it |
| `/cmsms_teacher/` | `/meet-the-team/` | Theme archive page |
| `/cmsms_teacher_classes/registered-osteopath/` | `/meet-the-team/` | Theme archive page |
| `/cmsms_teacher_classes/massage-therapist/` | `/zoe-goodwin/` | Theme archive page |
| `/cmsms_classes_category/oteopathy/` | `/osteopathy/` | Theme archive page |
| `/cmsms_classes_category/paediatric-osteopathy/` | `/peadiatric-osteopathy/` | Theme archive page |
| `/cmsms_classes_category/massage/` | `/massage/` | Theme archive page |
| `/classes/` | `/osteopathy/` | Yoga theme demo page |
| `/timetable/` | `/contact/` | Yoga theme demo page (opening hours are on Contact) |
| `/blog/` | `/` | Only held the yoga demo posts |
| `/7-abdominal-exercises-if-you-have-a-bad-back/` | `/osteopathy/` | Yoga theme demo post |
| `/yoga-for-scoliosis-5-best-poses-for-spine-curvature/` | `/osteopathy/` | Yoga theme demo post |
| `/a-10-minute-morning-yoga-sequence-for-beginners/` | `/` | Yoga theme demo post |
| `/5-more-reasons-to-take-your-yoga-practice-outdoors/` | `/` | Yoga theme demo post |
| `/adding-yoga-strength-training-to-your-fitness-routine/` | `/` | Yoga theme demo post |
| `/these-are-the-most-popular-yoga-styles-in-the-world/` | `/` | Yoga theme demo post |
| `/acroyoga-for-beginners-3-poses-to-get-you-started/` | `/` | Yoga theme demo post |
| `/rest-and-digest-8-restorative-yoga-poses-for-digestion/` | `/` | Yoga theme demo post |
| `/the-truth-about-hot-yoga-explained-by-science/` | `/` | Yoga theme demo post |
| `/3-breathing-exercises-that-go-best-with-your-sleep-meditation/` | `/` | Yoga theme demo post |
| `/category/yoga/`, `/category/types-of-yoga/`, `/category/yoga-poses/` | `/` | Yoga demo categories |

The yoga posts are template filler (author shown as an email address, an "oral health myths" excerpt
on a back-exercise post). Rebuilding them would not help rankings, so they are redirected, not copied.

## SEO titles and descriptions (to set in Rank Math or Yoast at launch)

Live titles are kept where they already say what the page is. The "- LOP" ones are expanded,
since "LOP" means nothing in search results. Descriptions that were empty or theme filler
("Home|No breadcrumbs") are replaced with page summaries written from the page's own content.

| URL | Title | Description |
|---|---|---|
| `/` | Lichfield Osteopathic Practice | Osteopaths and massage therapists in Lichfield since 1983. Osteopathy, cranial and baby osteopathy, and sports massage at 30 Rotten Row. Book online. |
| `/osteopathy/` | Osteopathy in Lichfield \| Lichfield Osteopathic Practice | (live) At Lichfield Osteopathic Practice, we provide professional osteopathy in Lichfield to help reduce pain, improve movement, and support long term musculoskeletal health. |
| `/peadiatric-osteopathy/` | Baby & Paediatric Osteopathy in Lichfield \| Lichfield Osteopathic Practice | (live) gentle, specialist osteopathy for babies and infants |
| `/massage/` | Sports & Deep Tissue Massage in Lichfield \| Lichfield Osteopathic Practice | (live) expert deep tissue and sports massage in Lichfield |
| `/pricing/` | Our Fees \| Lichfield Osteopathic Practice | Osteopathy and massage fees at Lichfield Osteopathic Practice: initial consultation, follow-up appointments and 60 or 90 minute massage. Book online. |
| `/contact/` | Contact \| Lichfield Osteopathic Practice | Find Lichfield Osteopathic Practice at 30 Rotten Row, Lichfield, WS13 6JB. Call 01543 252673. Parking outside and a few minutes' walk from the city centre. |
| `/meet-the-team/` | Meet the Team \| Lichfield Osteopathic Practice | Meet the osteopaths and massage therapist at Lichfield Osteopathic Practice, and see which days each practitioner is in clinic. |
| team profiles | live titles, with "- LOP" expanded | live descriptions (the opening of each bio) |

Rank Math is the SEO plugin on the live site. Using the same plugin on staging lets its
settings and redirects be exported and imported.

## Launch checklist
- [ ] Staging: Settings → Reading → "Discourage search engines" ticked until launch, then unticked.
- [ ] Permalinks `/%postname%/` (trailing slash, matches live).
- [ ] All redirects above added (Rank Math → Redirections), then test each one.
- [ ] Titles and descriptions set per page.
- [ ] XML sitemap submitted in Search Console after launch.
- [ ] LocalBusiness schema: Lichfield Osteopathic Practice, 30 Rotten Row, Lichfield, WS13 6JB, 01543 252673.

## Done on staging (23 Nov 2026)
- Rank Math is installed in Advanced mode. The account connection was skipped, and the Redirections module is on.
- Titles and meta descriptions are set on all 31 pages, using `seo/titles.json` and Rank Math's `updateMeta`.
- All 30 redirects above are live in Rank Math → Redirections, and each one was tested. Also added:
  - `/paediatric-osteopathy/` → `/peadiatric-osteopathy/`
  - `/physio/` → `/physiotherapy/`
  - `/sports-massage/` → `/massage/`
- Every one of the 26 URLs in the live sitemap now exists on staging or redirects.
- Alt text is set on every photo in the media library.
- Checked on all 31 pages: one H1 each, no broken internal links, and still noindex.
- The homepage keeps the live site's "osteopathy for all ages, open 6 days a week" wording, with keyword links to the treatment and condition pages.

## Launch notes (added 1 Dec 2026)
- [ ] Remove noindex/nofollow: untick Settings → Reading → "Discourage search engines", then check the robots meta on a few pages.
- [ ] Submit the sitemap (`/sitemap_index.xml`) in Google Search Console.
- [ ] Massage page: add 2 or 3 genuine Google reviews (massage or Zoe) to the hidden "What our patients say" section, then unhide it.

## Speed settings (staging, 1 Dec 2026)
- Elementor > Settings > Performance: Load Google Fonts Locally = on (no requests to fonts.googleapis.com).
- SiteGround Optimizer > Frontend > CSS: Minify, Combine and Preload Combined CSS = on. Pages now load 2 stylesheets.
- Customizer Additional CSS: phone header rule (logo 30px tall up to 480px) so the menu button no longer runs off 390-430px screens.
- These settings carry over in a full-site migration; check they are still on after launch.

## Google tools (decided 1 Dec 2026)
- The current live site has no Search Console or Analytics, so there is nothing to carry over.
- At launch: new Search Console Domain property and new GA4 property, under the same Google login and Analytics account as Exhale (separate properties). Link GA4 to the same Google Ads account. Add a cookie banner for Analytics.
- Pricing: laser uses Exhale's prices (£75 initial with laser, £40 for 25 mins, £210 for a course of 6). Acupuncture is part of the session at no extra charge.
- Reviews: static section in Exhale's style on the homepage, osteopathy, massage and area pages, using genuine Google reviews (data/reviews.json, copied 1 Dec 2026, 23 reviews at 5.0). The Widgets for Google Reviews plugin was used to fetch them and is now deactivated; reactivate it to fetch newer reviews.

## Area pages (built 1 Dec 2026, publish 2 to 4 weeks after launch)
- /osteopath-tamworth/ (467), /osteopath-burntwood/ (468), /osteopath-whittington-alrewas-fradley/ (469), /osteopath-rugeley-armitage/ (470). Titles and descriptions are in seo/titles.json.
- Linked from the footer ("Areas we cover") and the contact page.
- At launch: set these 4 pages to Draft, and rebuild the footer and contact page with window.LOP_AREAS = false so the links are hidden.
- 2 to 4 weeks after launch, once the "osteopath lichfield" ranking is steady: publish the 4 pages, rebuild footer and contact without that flag, and request indexing in Search Console.
- Also then: add Tamworth, Burntwood, Whittington, Alrewas, Fradley, Shenstone, Rugeley and Armitage as service areas on the Google Business Profile.
- Drive times on the pages are approximate ("about 20 minutes"); check them before publishing.
- Shenstone is covered by Lichfield (villages page), not Exhale (decided 1 Dec 2026).

## Site check (1 Dec 2026)
- 36 pages checked at 390, 768, 1024 and 1366px: nothing wider than the screen, all 35 internal links and 136 images load, one H1 per page, no placeholder text or em dashes.
- The phone team cards are a deliberate swipe row (next card peeks in).
- WordPress "Sample Page" (id 2) set to Draft; it drops out of the sitemap when Rank Math refreshes its sitemap cache.
- The 404 page is the theme's plain default ("The page can't be found"). Optional: a branded 404 with links to treatments, booking and contact.

## Hosting, email and privacy (1 Dec 2026)
- Live site: SiteGround (35.214.82.122). Staging: SiteGround, different server (35.214.23.206). Domain DNS on SiteGround nameservers.
- Email: Google Workspace (MX smtp.google.com, SPF include:_spf.google.com). Old SiteGround antispam MX records (priority 10 to 30) also present; leave them alone at launch, tidy later.
- A google-site-verification TXT already exists: check for an existing Search Console property before creating a new one.
- Migration method: copy the new site into the live site's existing SiteGround space (SiteGround Migrator), so the domain, SSL and DNS stay put. Full backups of both sites first.
- Privacy policy published on staging at /privacy-policy/ (page 3), linked in the footer; data controller Walsall Osteopathic Clinic Ltd. ICO registration number not shown yet.
- Cookie banner: add with GA4 at launch (analytics only after consent).

## Final audit (7 Dec 2026)
- Live site: no GA4, GTM, Ads or other tracking scripts; Search Console verified by DNS TXT (unaffected by migration).
- Redirects added: /category/* and /tag/* (old yoga demo archives) -> homepage. All 26 live sitemap URLs and 30+ legacy URLs resolve in one step.
- Area pages: /osteopath-whittington/ (469, was /osteopath-whittington-alrewas-fradley/, never live), /osteopath-alrewas/ (494), /osteopath-fradley/ (495), /osteopath-shenstone/ (496). Shared template sections make pages 71-91% alike; cut shared sections and give Burntwood and Rugeley local detail before publishing them.
- Cliniko (Lichfield business): online services are osteopathy (£75/£60), paediatric (£75/£65), massage 60 (£60) and 90 (£80) only. No physio, laser, acupuncture or 30-minute massage online. Practitioners listed for osteopathy: Hafi, Emma, Freta (not David).
- Site copy: Freta and Emma book online; David and Hafi profile buttons are "Call to book" (phoneOnly in practitioners.json).
- Sitemap cache: Rank Math only refreshed after re-saving Sitemap settings. Re-save after launch.
