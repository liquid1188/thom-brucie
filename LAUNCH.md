# Launch checklist for thombrucie.com

Do these before the site goes public.

## Needs Thom
- [ ] Web3Forms access key tied to Thom's own email. Replace `THOM-WEB3FORMS-KEY` in index.html, then send a test message.
- [ ] A larger author photo (at least 1200px wide). The current one is 229px, so it only works as a small print. Photos of Thom reading, teaching, or at a workbench would also be used in About and Events.
- [ ] Which award Obsidian Mirth received. His old site says American Book Award. En Route lists it as a 2022 American Writing Awards finalist. It is left off until he confirms.
- [ ] Confirm he still teaches at South Georgia State College.
- [ ] Confirm the events list and the book descriptions read the way he wants.
- [ ] An endorsement or a short excerpt for each book, if he wants them shown.
- [ ] GoDaddy login, to move thombrucie.com to Cloudflare and take the hacked site down.

## Journals removed from the For Writers list
- Analecta (UT Austin). Poets & Writers lists Apricity as its successor.
- bird's thumb. The address now belongs to an unrelated blog.
- Catfish Creek (Loras College). Its page is gone from loras.edu.
- His old page also listed The Albion Review, The Blueshift Journal, Fantasy and Science Fiction, The Junior Writers and Readers' Magazine, The Quaker, Southwestern Review, College Undergraduate Poetry, Mosaic, and LURe. These have not been checked yet.

## Technical
- [ ] Remove the "Design preview" bar at the top of index.html.
- [ ] Remove `<meta name="robots" content="noindex, nofollow">`.
- [ ] Change the `og:image` and JSON-LD image addresses from liquid1188.github.io/thom-brucie to www.thombrucie.com, and add a canonical link.
- [ ] Point the domain at the site and confirm HTTPS.
- [ ] Open every Amazon and YouTube link once by hand. Amazon blocks automated checks.
- [ ] Ask Google to recrawl thombrucie.com so the spam results drop out.
