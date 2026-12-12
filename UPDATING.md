# BarkDigest daily update rules

The site is static: `public/index.html` renders `public/news.json`. Only `public/news.json` changes day to day.

## Each daily run
1. Search US news from the last 1–3 days for neighborhood barking-dog stories: noise complaints, barking ordinances (new, changed, paused, voted on), police/animal-control barking calls, court cases or fines over barking, HOA/landlord barking disputes, dog park or kennel noise fights, and viral neighbor-barking stories covered by real outlets.
2. Skip: non-US stories, dog attacks/bites with no barking angle, animal cruelty stories, product ads, generic how-to/legal-guide pages, and content farms that only rewrite other outlets.
3. For each new story add an object to `stories`:
   - `id`: short kebab-case slug, unique
   - `title`: our own headline (do not copy the publisher's)
   - `summary`: 1–2 sentences in our own words, no quotes from the article
   - `location`: "City, ST" or "Online (platform)"
   - `date`: YYYY-MM-DD of first publication
   - `url`: best original source
   - `sources`: every real outlet covering it ({name, url}); this count drives "Popular"
   - `tags`: 1–3 short tags
4. If an existing story gets new coverage, append to its `sources` instead of adding a duplicate.
5. Remove stories older than 60 days. (The page shows the last 30.)
6. Set `updated` to today's date (America/Los_Angeles).
7. Validate JSON, commit "Daily update YYYY-MM-DD", push to `main`. Cloudflare (Worker "barkdigest") deploys automatically.
8. If nothing new was found, still update `updated` and push.
