# SouthWest Broward Memory Disorder Clinic website (swbrowardmdc.org)

A static website. Plain HTML, CSS and a little JavaScript. No build step, no framework, no database.

## What is in this folder

* index.html : the whole site. A Home view (default) and an Outreach gallery view (address ends in #outreach).
* images/ : logo files (SVG and PNG), building photos, team portraits, outreach photos, white paper cover.
* docs/ : the white paper PDF linked from the home page.

Keep index.html, images and docs together in the same folder. All links are relative.

## Preview

Double click index.html. It opens in any browser. Fonts load from Google Fonts and fall back to Georgia and system fonts if offline.

## Put it on the web

Any static host works. Upload the contents of this folder (index.html, images, docs) to the host's root.
Easy options: Netlify (drag and drop the folder), Cloudflare Pages, GitHub Pages, Vercel, or any ordinary web host over FTP.

Domain: swbrowardmdc.org is already registered. Add it to the host as a custom domain and set the DNS records the host asks for
(usually an A or ALIAS record for the main name and a CNAME for www). Turn on HTTPS. Redirect www to the main name.
Also consider registering southwestbrowardmdc.org and southwestbrowardmemory.org and redirecting them to the main site.

## Before launch (required)

1. Replace every bracketed placeholder in index.html: [PHONE NUMBER], [STREET ADDRESS], [CITY], [ZIP], [DATE], [DAYS AND HOURS],
   [VIDEO: Caregivers Day] and its description. Search the file for "[" to find them all.
2. The contact form is a visual mock. It sends nothing. Connect it to a HIPAA compliant form service that will sign a Business Associate Agreement.
   Collect only name, phone number and best time to call. Do not collect medical details through the website.
3. Add the pages the Important notices section refers to: Notice of Privacy Practices, website privacy policy, nondiscrimination notice with language
   assistance, and an accessibility statement.
4. Do not install advertising or tracking pixels (for example Meta or Google Ads) on this site.
5. Replace the Caregivers Day video placeholder in the Outreach view with a YouTube or Vimeo embed once the video is ready.
6. Do not change the wording about designation. Until the clinic is formally designated, the site must not say it is state designated, funded or sponsored by the
   Florida Department of Elder Affairs. The organization's attorney should approve all designation, privacy and disclaimer wording.
7. Check permissions for every outreach photo and for the white paper PDF in docs/. The people shown, partner organizations and photographers should have
   agreed. The white paper may still need edits before it is public. The founder will confirm.

## Good to have

* A WCAG 2.2 AA accessibility check. Spanish and Haitian Creole versions.
* The building comparison slider on the home page compares today's photo with a concept rendering. Keep the "concept rendering" caption.
* The PDF in docs/ is about 7.8 MB. Compress it if page speed matters.
* Add an absolute og:image tag and a sitemap once the final address is live.

## Brand

Colors: deep purple #2A1544, primary purple #5B2A8C, light #EEE5F6, page #F7F3FA, gold accent #F2B84B.
Fonts: Source Serif 4 (headings) and Source Sans 3 (text).
