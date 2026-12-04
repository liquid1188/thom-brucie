# Launch checklist for thombrucie.com

Do these before the site goes public.

## Needs Thom
- [ ] Web3Forms access key tied to Thom's own email. Replace `THOM-WEB3FORMS-KEY` in index.html, then send a test message.
- [ ] A larger author photo (at least 1200px wide). The current one is 229px, so it only works as a small print. Photos of Thom reading, teaching, or at a workbench would also be used in About and Events.
- [ ] Read the book descriptions and the events list once and say if anything is off.
- [ ] A short excerpt from each book, and endorsements for the books other than Obsidian Mirth. En Route's page for Obsidian Mirth already has five endorsements and a Prairies Book Review notice. One line from James Likoudis is on the site now. Ask Thom which others to feature.
- [ ] A few sentences from Thom to open the For Writers section.
- [ ] GoDaddy login, to move thombrucie.com to Cloudflare and take the hacked site down.

## Checked on Dec 3, 2026
- South Georgia State College lists Thom as Professor of English in its 2022 faculty listing and not in 2024 or 2025, so the site says he taught there.
- Obsidian Mirth is listed by En Route as a 2022 American Writing Awards finalist in Fiction, Inspirational. That is what the site shows. His old site said American Book Award, which nothing else supports.
- Eight of nine Amazon links open the right book. The Children of Slate Kindle link was dead and is removed.
- Journals dropped from his old list because they are gone or unreachable: Analecta, bird's thumb, Catfish Creek, The Albion Review, The Blueshift Journal, The Junior Writers and Readers' Magazine, Southwestern Review, Mosaic, LURe.

## Technical
- [ ] Remove `<meta name="robots" content="noindex, nofollow">`.
- [ ] Change the `og:image` and JSON-LD image addresses from liquid1188.github.io/thom-brucie to www.thombrucie.com, and add a canonical link.
- [ ] Point the domain at the site and confirm HTTPS.
- [ ] Play the three YouTube trailers once. They cannot be checked from here.
- [ ] Ask Google to recrawl thombrucie.com so the spam results drop out.
