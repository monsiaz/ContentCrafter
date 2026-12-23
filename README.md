# ContentCrafter

A one-off Python script from 2024 that rewrites the SEO text of each page listed in a spreadsheet with the OpenAI API, for a content migration from one site to another.

## Input and output

Input: an Excel file, first sheet, one row per page, with the columns `company_name`, `source_document_id`, `target_document_id`, `seo_title`, `seo_description` and `seo_content_text` (HTML).

Output: `output.json`, a list with one entry per page. Each entry holds the cleaned source text, a rewritten text in HTML (`seo_content_text_GPT`) and a title and a meta description drawn at random from fixed French templates.

## Stack and requirements

- Python 3.9 or later
- pandas, openpyxl, openai, tiktoken, tqdm (`requirements.txt`)
- An OpenAI API key in `OPENAI_API_KEY`. `SOURCE_SITE_NAME` and `TARGET_SITE_NAME` are optional and name the two sites in the prompt and the titles. Variable names are in `.env.example`.

## Run

```bash
pip install -r requirements.txt
export OPENAI_API_KEY=...
python src/migrate_content.py pages.xlsx output.json
```

The script stops with a message when the key is missing. It writes `output.json` after each page and skips the pages already in it, so an interrupted run resumes.

## Result

Shape of one entry:

```json
{
  "company_name": "...",
  "source_document_id": 0,
  "target_document_id": "...",
  "source": { "seo_title": "...", "seo_description": "...", "seo_content_text": "..." },
  "target": { "seo_title_SPIN": "...", "seo_description_SPIN": "...", "seo_content_text_GPT": "..." }
}
```

The repository holds no sample data.

## Limits

- The prompt is in French and written for subscription cancellation pages. Model (`gpt-4o-mini`), temperature and the 9 worker threads are constants in the script.
- An API error is stored as the text of the page (`Error: ...`), not raised. Check the output before importing it.

## Licence

MIT, see `LICENSE`.
