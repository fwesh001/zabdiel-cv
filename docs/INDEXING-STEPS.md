# Indexing steps — zabdiel.cv + zabdiel.tech (2026-12-20)

Prep done live: favicon, robots.txt, sitemap.xml, llms.txt, IndexNow key file
(300a521bdc8875db3bd26dfc39da42b7.txt) on both hosts, canonical/OG/JSON-LD.
IndexNow pinged api.indexnow.org for both hosts — HTTP 202 accepted (not a guarantee of indexing).

## Google Search Console (browser, signed in zabdielfwesh001@gmail.com)
1. search.google.com/search-console — check if zabdiel.tech property exists (user says portfolio indexed there).
2. Add property zabdiel.cv: prefer Domain property (DNS TXT at ola.cv) — copy TXT value, add at ola, verify. Fallback URL-prefix https://zabdiel.cv/ with HTML tag/file (needs redeploy with token).
3. Sitemaps → submit https://zabdiel.cv/sitemap.xml ; for tech submit https://www.zabdiel.tech/sitemap.xml
4. URL Inspection → https://zabdiel.cv/ → Request Indexing. Same for https://www.zabdiel.tech/ and /cv.html
5. Note: request indexing ≠ instant; days typical.

## Bing Webmaster Tools (browser)
1. bing.com/webmasters — sign in (Google account option works).
2. Import from Google Search Console (fastest, auto-verifies + brings sitemaps), select zabdiel.tech + zabdiel.cv.
   Fallback manual add + verify via meta tag / XML file / CNAME (needs token redeploy or DNS).
3. Sitemaps → submit both sitemap.xml URLs if not imported.
4. URL Submission → submit https://zabdiel.cv/ , https://www.zabdiel.tech/ , https://www.zabdiel.tech/cv.html
5. IndexNow section should show key submissions (202 already sent).

## ChatGPT claim — verdict
Partly true. Bing is a named third-party provider for ChatGPT Search, so Bing indexing helps eligibility.
But OpenAI's documented gate is its own OAI-SearchBot crawler: allow it in robots.txt (done) or site won't show in ChatGPT Search answers. GPTBot = training only, separate. ChatGPT-User = user-triggered fetch. No submission guarantees citation; robots changes take ~24h to propagate per OpenAI.
