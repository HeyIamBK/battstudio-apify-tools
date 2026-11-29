# Convert docs sites to Markdown for LLM and RAG

**BATTStudio** tools on the [Apify Store](https://apify.com/heyiambk). This repository is a public landing page. It does not contain Actor source code.

**Live page:** https://heyiambk.github.io/battstudio-apify-tools/

## Docs to Markdown

Raw HTML is a poor source for retrieval: navigation, footers and chrome get mixed into the text. [Docs to Markdown](https://apify.com/heyiambk/docs-to-markdown) crawls a documentation site and returns clean Markdown, with optional chunks and an llms.txt file.

- **Price:** $0.001 per successfully converted page
- **Failed, blocked, empty and duplicate pages are free**
- No API key required
- Uses sitemap.xml when available, then in-scope links
- By default stays on the same host and under the same path prefix, and respects robots.txt

This is a documentation converter, not a search-ranking or traffic promise.

### A short first run

```json
{
  "startUrls": [
    "https://docs.python.org/3/tutorial/introduction.html"
  ],
  "maxPages": 3
}
```

[Run Docs to Markdown on Apify](https://apify.com/heyiambk/docs-to-markdown)

## Other live Store actors

- [AI Answer Visibility Checker](https://apify.com/heyiambk/ai-answer-visibility) — check whether AI answer engines mention a brand for the prompts buyers ask. $0.04 per answer check, or $0.01 if you add your own OpenRouter key. Failed or empty answers are free.
- [Bluesky Search & Mention Monitor](https://apify.com/heyiambk/bluesky-search-monitor) — search public Bluesky posts by keyword, hashtag or account, or monitor new mentions. $0.001 per post. No login.
- [Hacker News Who Is Hiring Jobs Parser](https://apify.com/heyiambk/hn-who-is-hiring) — turn monthly “Who is hiring?” threads into structured job rows. $0.0015 per job. Emails and usernames are left out on purpose.

## FAQ

**How much does Docs to Markdown cost?**  
$0.001 per documentation page successfully converted to Markdown on the Apify Store. Failed, blocked, empty and duplicate pages are free.

**Do I need an API key?**  
No. Start the Actor from the Apify Store with one or more documentation URLs.

**Does this promise search rankings or traffic?**  
No.

Prices are as listed on the Apify Store at the time of publication. No email signup.
