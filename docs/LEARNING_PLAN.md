# Learning Plan

## Goal

Learn enough to design, build, explain, and debug the system. Learn in parallel with planning, but do not rush into the full application.

## Learning sequence

### 1. Python foundations

Be comfortable with:

- Variables and basic types.
- Lists and dictionaries.
- Conditions and loops.
- Functions and modules.
- Exceptions and error handling.
- Reading and writing files.
- Virtual environments and installing packages.

Checkpoint: explain a small Python program and trace how data moves through it.

### 2. How the web works

Learn:

- HTML elements and attributes.
- DOM structure.
- CSS selectors.
- URLs and query parameters.
- HTTP requests and responses.
- Common status codes, headers, and content types.
- JSON and basic API concepts.
- Browser Developer Tools: Elements and Network tabs.

Checkpoint: inspect a permitted practice page and identify where its title, price/text, and links appear.

### 3. Basic scraping

Learn:

- Sending HTTP requests.
- Parsing HTML with BeautifulSoup.
- Selecting elements.
- Extracting text and attributes.
- Following links and handling pagination.
- Normalizing whitespace and missing values.
- Saving structured data as JSON or CSV.

Checkpoint: collect a small, bounded dataset from a scraping practice site and explain each step.

### 4. Real-world reliability

Learn:

- Timeouts and retries.
- Backoff and request pacing.
- User-Agent and request headers.
- Caching and conditional requests.
- URL normalization and deduplication.
- Handling 403, 404, 429, and 5xx responses.
- Why some pages require JavaScript rendering.
- When a documented API or feed is preferable to HTML scraping.

Checkpoint: explain how the scraper behaves when a page is unavailable or its layout changes.

### 5. Crawling and architecture

Learn progressively:

- Difference between scraping and crawling.
- URL frontier and crawl depth.
- Concurrency versus parallelism.
- Asynchronous I/O.
- Queues and workers.
- Database fundamentals.
- API basics.
- Testing, logging, and metrics.
- Basic Docker concepts.

Checkpoint: draw the pipeline and explain what each component owns.

## Suggested free resources

Use official documentation as the source of truth:

- Python tutorial: https://docs.python.org/3/tutorial/
- MDN web development: https://developer.mozilla.org/en-US/docs/Learn_web_development
- MDN HTTP: https://developer.mozilla.org/en-US/docs/Web/HTTP
- Requests: https://requests.readthedocs.io/
- BeautifulSoup: https://www.crummy.com/software/BeautifulSoup/bs4/doc/
- Scrapy tutorial: https://docs.scrapy.org/en/latest/intro/tutorial.html
- Playwright Python: https://playwright.dev/python/
- FastAPI tutorial: https://fastapi.tiangolo.com/tutorial/
- PostgreSQL tutorial: https://www.postgresql.org/docs/current/tutorial.html
- Docker getting started: https://docs.docker.com/get-started/

Practice sites:

- https://books.toscrape.com/
- https://quotes.toscrape.com/

Use practice sites and sources that explicitly permit the intended access. Always check current terms and site policies before collecting data.

## Learning log

Record each session in `docs/learning-log/` using the learning log template. Write down what you understood, what remains confusing, and what you tested. Do not record only links watched or hours spent.
