# Docs to Markdown: Convert a docs site to Markdown for LLM and RAG

**BATTStudio** tools on the [Apify Store](https://apify.com/heyiambk). This repository is a public landing page. It does not contain Actor source code.

**Live page:** https://heyiambk.github.io/battstudio-apify-tools/

**Docs to Markdown** converts a documentation site into clean Markdown for LLM and RAG work. Raw HTML is a poor source for retrieval: navigation, footers and chrome get mixed into the text. [Docs to Markdown](https://apify.com/heyiambk/docs-to-markdown) crawls a docs site through `sitemap.xml` and in-scope links, keeps the article body, and can also emit RAG chunks and an `llms.txt` / `llms-full.txt` bundle.

## Pricing

The live Store pricing lists **one event: $0.001 per successfully converted page** (US$1 per 1,000 pages). Failed, blocked, empty, out-of-scope and duplicate pages are free. `llms.txt` and `llms-full.txt` are free. There is no Actor Start event, no AI cost, and no API key to add.

Examples at that rate: a 3-page test costs US$0.003, a 50-page guide costs US$0.05, and a 300-page docs site costs US$0.30 for one crawl.

## How it works

The Actor is HTTP only. It does not open a browser. By default it stays on the same host and under the same path prefix, and it respects `robots.txt`. It is built for documentation and help-centre pages that return HTML over HTTP (Docusaurus, MkDocs, Sphinx, GitBook, Mintlify and similar). It does not log in. Linked PDFs and login-walled pages are skipped or returned as free error rows. This is a documentation converter, not a search-ranking or traffic promise.

### A short first run

This example matches the Actor’s own input prefill:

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

- [AI Visibility Checker: ChatGPT, Perplexity, Gemini & Claude](https://apify.com/heyiambk/ai-answer-visibility) — $0.04 per answer check, or $0.01 with your own OpenRouter key. Failed or empty answers are free. The Store also lists a $0.00005 Actor Start event.
- [Bluesky Scraper & Mention Monitor](https://apify.com/heyiambk/bluesky-search-monitor) — $0.001 per post. No login. The Store also lists a $0.00005 Actor Start event.
- [Hacker News Jobs Scraper: Who Is Hiring](https://apify.com/heyiambk/hn-who-is-hiring) — $0.0015 per job. Emails and usernames are left out on purpose. The Store also lists a $0.00005 Actor Start event.

## FAQ

**How much does Docs to Markdown cost?**  
$0.001 per documentation page successfully converted to Markdown. That is the only event in the live Store pricing. Failed, blocked, empty, out-of-scope and duplicate pages are free.

**Do I need an API key?**  
No. Start the Actor from the Apify Store with one or more documentation URLs.

**Does this promise search rankings or traffic?**  
No.

**Does this work on any website?**  
No. It is built for documentation and help-centre pages that return HTML over HTTP.

Prices are as listed on the Apify Store at the time of publication. No email signup.
