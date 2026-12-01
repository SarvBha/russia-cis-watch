# Russia & CIS Watch for India: setup (about 30 minutes, no coding)

1. Create a free account at github.com and click New repository (name: russia-cis-watch, Public).
2. Click "uploading an existing file" and drag in everything from this folder, including the hidden .github folder.
3. Get an API key at console.anthropic.com (add a few dollars of credit).
4. In your repo: Settings > Secrets and variables > Actions > New repository secret.
   Name: ANTHROPIC_API_KEY   Value: your key.
5. Settings > Pages > Source: "Deploy from a branch", Branch: main, Folder: /docs. Save.
6. Actions tab > "Update monitor" > Run workflow. After a few minutes your site appears at
   https://YOUR-USERNAME.github.io/russia-cis-watch/

It then refreshes by itself every 6 hours.

To change what is tracked: edit feeds.json (sources) and keywords.json (words that make an item relevant).
If a source shows "WARN" in the Actions log, its feed link is wrong or blocked. Tell me and we will fix it.

## How the filter works (keywords.json)
- "india_always": anything mentioning India (or India-focused groups) is kept.
- "countries_of_interest": Pakistan, Bangladesh, China, Afghanistan, Nepal, Sri Lanka, Bhutan, Myanmar, Maldives, Iran.
  These are kept only if the item ALSO contains a word from "context" (visit, talks, defence, terrorism, border, etc.).
  This stops everyday China or Iran news from flooding the site.
- To add a country, add a new line under "countries_of_interest". To make the filter stricter or looser, edit "context".
- The website has a "Mentions" dropdown to filter by country.
