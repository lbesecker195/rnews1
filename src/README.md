# `src`

The scripts that write articles and translate them.

- `frontmatter.mjs`: Reads and writes an article's front matter, and quotes it
  safely.
- `google-news-crawler.py`: Finds the day's stories on Google News and writes
  articles from them, with tags and a post for each.
- `openai.mjs`: Asks OpenAI for a translation, with retries.
- `translate-content.mjs`: The command: translates each English article into the
  other languages.
- `walk.mjs`: Finds the articles and the languages in `content/`.

## See it live

- [AI news site builder](https://app.rnews1.com/): the service that writes and translates news now
- [artificial intelligence news](https://www.rnews1.com/category/ai): one of the sections that began here
