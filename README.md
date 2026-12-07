# kant.dev studies: raw data

Raw data of three studies by [kant.dev](https://kant.dev) on how websites
treat AI crawlers and AI agents. One row per domain, CSV, UTF-8, comma
separated, header in the first row. Licensed
[CC BY 4.0](LICENSE): use, share, and adapt the data, including
commercially, as long as you credit kant.dev and link the study.

| Study | Measured | Sample | File | Post |
| --- | --- | --- | --- | --- |
| [AI crawler blocking](#1-ai-crawler-blocking-on-the-most-linked-websites) | 2026-08-26 | 800 most-linked domains worldwide | [`data/ai-crawler-blocking-2026.csv`](data/ai-crawler-blocking-2026.csv) | [EN](https://kant.dev/en/blog/how-many-sites-block-ai-crawlers/) · [DE](https://kant.dev/blog/how-many-sites-block-ai-crawlers/) |
| [AI visibility of German websites](#2-ai-visibility-of-german-websites) | 2026-10-26 | 1,000 most-linked .de domains | [`data/ai-visibility-german-websites-2026.csv`](data/ai-visibility-german-websites-2026.csv) | [EN](https://kant.dev/en/blog/ai-visibility-german-websites/) · [DE](https://kant.dev/blog/ai-visibility-german-websites/) |
| [Agent readiness of German websites](#3-agent-readiness-of-german-websites) | 2026-11-08 | the same 1,000 .de domains | [`data/agent-readiness-german-websites-2026.csv`](data/agent-readiness-german-websites-2026.csv) | [EN](https://kant.dev/en/blog/ai-agent-readiness-german-websites/) · [DE](https://kant.dev/blog/ai-agent-readiness-german-websites/) |

The data holds domain names and machine-measured results of their public
homepages, robots.txt, and llms.txt. No personal data, no page content.
Each study measured every site once; a site may look different today.

## How to cite

> Kant, Philipp (2026). kant.dev studies: AI crawler blocking, AI
> visibility, and agent readiness of websites. kant.dev.
> https://github.com/philippkant/kant-dev-studies

GitHub's "Cite this repository" button reads the same from
[`CITATION.cff`](CITATION.cff). When you quote a number, link the post
it comes from.

## 1. AI crawler blocking on the most-linked websites

**What:** whether robots.txt blocks 14 AI crawlers, and whether the site
publishes an llms.txt.
**When:** 26 August 2026.
**Sample:** the top domains of the Majestic Million (a ranking by
backlinks), retrieved on 26 August 2026. 800 served a parseable
robots.txt; 287 further domains did not within the timeout and are in
the file with `robots_ok = False`.
**How:** each domain's `/robots.txt` was fetched and parsed into
User-agent groups. A bot is fully blocked when its own group contains
`Disallow: /`, and partially restricted when its group lists other
Disallow paths. `User-agent: *` rules are not counted. `/llms.txt` was
probed separately and counted when it returned non-HTML content.
X-Robots-Tag headers, firewall rules, and JavaScript gates are invisible
to this method.

**Headline numbers** (from the post, all shares of the 800 domains):

- 26.6% fully block at least one AI crawler; 33.2% address AI bots in any form.
- GPTBot (OpenAI training) is blocked by 19.2%, OAI-SearchBot (ChatGPT search) by 8.0%.
- CCBot 20.8%, ClaudeBot 18.5%, Google-Extended 16.6%, PerplexityBot 15.0%.
- 12.9% publish an llms.txt.

**Columns** (1,087 rows):

| Column | Values | Meaning |
| --- | --- | --- |
| `rank` | 1 to 1087 | Position in the Majestic Million |
| `domain` | text | Domain |
| `robots_ok` | True / False | A parseable robots.txt was served; False rows are not part of the 800 |
| `block_gptbot`, `block_oai-searchbot`, `block_chatgpt-user`, `block_claudebot`, `block_anthropic-ai`, `block_claude-web`, `block_perplexitybot`, `block_google-extended`, `block_ccbot`, `block_bytespider`, `block_amazonbot`, `block_applebot-extended`, `block_meta-externalagent`, `block_facebookbot` | `full` / `partial` / empty | The bot's own User-agent group disallows `/` (`full`) or other paths (`partial`); empty means no group of its own restricts it |
| `llms_txt` | True / False | `/llms.txt` returned a non-HTML file |

The post's percentages are the count of `full` among the 800 rows with
`robots_ok = True`.

## 2. AI visibility of German websites

**What:** whether AI answer engines can reach a homepage, read its text,
and tell who runs it.
**When:** 26 October 2026.
**Sample:** the 1,000 highest-ranked .de domains in the Majestic Million,
retrieved on 26 October 2026. 852 could be audited. 148 could not: 68
answered with HTTP 403, 65 did not respond in time or failed at DNS or
TLS, 15 returned other errors.
**How:** each homepage was fetched once by the engine behind the free
[AI Visibility Check](https://kant.dev/en/tools/ai-visibility-check/),
with `/robots.txt`, `/llms.txt`, and `/sitemap.xml`; same code and
scoring as the public tool. Schema is read from JSON-LD only. AI crawler
blocking follows the rule of study 1 and was measured on the 833 parseable
robots.txt files, including those of sites whose homepage could not be
audited.

**Headline numbers** (from the post, shares of the 852 audited sites
unless noted):

- Median AI visibility score: 72 of 100.
- 60.4% have no Organization or Person schema; 26.5% use sameAs links.
- 27.0% of the 833 sites with a parseable robots.txt fully block at least
  one AI crawler; GPTBot 21.8%, OAI-SearchBot 5.3%.
- 138 sites (16.6%) block GPTBot but leave OAI-SearchBot open.
- 4.0% serve fewer than 80 words without JavaScript; the median is 1,241 words.
- 24.3% have no H1; 5.9% publish an llms.txt.

**Columns** (1,000 rows; the page columns are empty where `audited = False`):

| Column | Values | Meaning |
| --- | --- | --- |
| `tld_rank` | 1 to 1000 | Position among .de domains in the Majestic Million |
| `domain` | text | Domain |
| `audited` | True / False | The homepage could be fetched and audited |
| `score` | 0 to 100 | AI visibility score of the public tool |
| `band` | strong / fair / weak | Score band |
| `jsonld` | True / False | The homepage has JSON-LD |
| `entity_schema` | True / False | JSON-LD contains an Organization or Person node (any schema.org subtype) |
| `sameas` | True / False | The entity has sameAs links |
| `website_schema` | True / False | JSON-LD contains a WebSite node |
| `h1` | none / one / multiple | Number of H1 headings |
| `meta_description` | pass / warn / fail | 50 to 170 characters / other length / missing |
| `og_tags` | pass / warn / fail | og:title, og:description, og:image: all three / some / none |
| `words_in_html` | number | Readable words in the served HTML, before JavaScript |
| `canonical` | True / False | A canonical link with an href |
| `sitemap` | True / False | `/sitemap.xml` exists or robots.txt names a sitemap |
| `llms_txt` | True / False | `/llms.txt` returned a non-HTML file |
| `main_landmark` | True / False | The page has a `<main>` element |
| `robots_txt` | True / False | A parseable robots.txt was served |
| `blocks_gptbot`, `blocks_oai-searchbot`, `blocks_claudebot`, `blocks_perplexitybot`, `blocks_google-extended`, `blocks_ccbot` | True / False / empty | The bot's own User-agent group contains `Disallow: /`; empty without a parseable robots.txt |

The file has six of the AI crawlers. The post's "at least one AI crawler"
share also counts Bytespider, meta-externalagent, Applebot-Extended, and
Amazonbot, which are not in the file.

## 3. Agent readiness of German websites

**What:** whether an AI agent in the browser (ChatGPT agent, Gemini in
Chrome, Claude for Chrome, Perplexity Comet) can find, name, and use a
homepage's controls.
**When:** 8 November 2026.
**Sample:** the same 1,000 .de domains as study 2. 971 homepages could be
opened; 29 failed on DNS, certificates, timeouts, or blocks. 41 showed
fewer than five controls (redirect or consent pages) and are not scored
in the post, which leaves 930.
**How:** the engine behind the free
[AI Agent Readiness Check](https://kant.dev/en/tools/agent-readiness-check/)
opened each homepage in headless Chrome, waited for network idle plus one
second, then read the DOM, the accessibility tree, axe-core rules, and
layout shift. Cookie banners were not closed: the data is the first
impression an agent gets.

**Headline numbers** (from the post, shares of the 930 scored sites unless
noted):

- Median score: 79 of 100. Only 30.5% are free of fake buttons, unnamed
  controls, unlabeled fields, and invisible layers.
- 52.3% have fake buttons (clickable, but no button and no link); 16.9% have ten or more.
- 41.0% have controls without an accessible name.
- On 65.7%, a visible layer (usually the cookie banner) covers controls on load.
- 17.3% have a Cumulative Layout Shift above 0.1.
- 6.0% publish an llms.txt; one site reliably declares a WebMCP tool.

**Columns** (1,000 rows; empty where `checked = False`):

| Column | Values | Meaning |
| --- | --- | --- |
| `tld_rank` | 1 to 1000 | Position among .de domains in the Majestic Million (same list as study 2) |
| `domain` | text | Domain |
| `checked` | True / False | The homepage could be opened |
| `score` | 0 to 100 | Agent readiness score of the public tool |
| `band` | strong / fair / weak | Score band |
| `interactive` | number | Visible interactive elements in the rendered page |
| `fake_buttons` | number | Elements that act clickable (pointer cursor or click handler) but are no button, link, or form field |
| `unnamed` | number | Interactive elements without an accessible name (axe-core) |
| `unlabeled` | number | Form fields without a label (axe-core) |
| `tiny` | number | Visible controls smaller than 8 x 8 px |
| `ghost_covered` | number | Controls in the first screen covered by an invisible layer |
| `banner_covered` | number | Controls in the first screen covered by a visible layer, usually a consent banner |
| `buttons` | number | Visible `<button>` elements |
| `buttons_no_pointer` | number | Visible `<button>` elements without a pointer cursor |
| `cls` | number | Cumulative Layout Shift measured during load |
| `forms` | number | Visible forms with at least one field |
| `webmcp_tools` | number | WebMCP tools the page declared in this run |
| `llms_txt` | True / False | `/llms.txt` returned a non-HTML file |

The file has a score for all 971 opened pages. The post's percentages
use the 930 rows with `checked = True` and `interactive` of 5 or more.
Two rows show WebMCP tools; the post counts one, because the second
site reported four tools in this run and none on two repeats.

## Changes

- 2026-12-07: study 2, the 148 rows with `audited = False` had one
  stray empty field, which moved `robots_txt` and the `blocks_*` values
  one column to the right. Fixed here and in the copy on kant.dev; no
  value changed.

## About

Measured and published by Philipp Kant at [kant.dev](https://kant.dev).
kant.dev is a technical partner for AI agents, MDM/PIM, and business
automation, building digital systems that connect data, tools, and
workflows. The checks behind the studies are free at
[kant.dev/tools](https://kant.dev/tools/). Questions or corrections:
open an issue here or write via [kant.dev](https://kant.dev/en/#contact).
