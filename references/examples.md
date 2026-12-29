# Tabstack Examples

JSON schema examples and generate instructions for common use cases.

**`extract json` vs `generate json`:** use `extract json` to pull data that
**already exists** on the page in a predictable shape (prices, tables, listings,
contacts, invoices) — give it a schema describing what to find. Use
`generate json` to **create new content** from the page (summaries,
classifications, digests) — give it a schema plus instructions for what to
produce.

## extract json Schemas

### News/blog article list

```json
{
  "type": "object",
  "properties": {
    "articles": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": { "type": "string" },
          "url": { "type": "string" },
          "author": { "type": "string" },
          "date": { "type": "string" }
        }
      }
    }
  }
}
```

### Product details

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "price": { "type": "number" },
    "currency": { "type": "string" },
    "availability": { "type": "string" },
    "rating": { "type": "number" },
    "review_count": { "type": "integer" },
    "description": { "type": "string" }
  }
}
```

### Table/comparison data

```json
{
  "type": "object",
  "properties": {
    "headers": {
      "type": "array",
      "items": { "type": "string" }
    },
    "rows": {
      "type": "array",
      "items": {
        "type": "array",
        "items": { "type": "string" }
      }
    }
  }
}
```

### Event listing

```json
{
  "type": "object",
  "properties": {
    "events": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "date": { "type": "string" },
          "time": { "type": "string" },
          "location": { "type": "string" },
          "url": { "type": "string" }
        }
      }
    }
  }
}
```

### Contact/people directory

```json
{
  "type": "object",
  "properties": {
    "people": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "title": { "type": "string" },
          "email": { "type": "string" },
          "phone": { "type": "string" }
        }
      }
    }
  }
}
```

### Search results / link list

```json
{
  "type": "object",
  "properties": {
    "results": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": { "type": "string" },
          "url": { "type": "string" },
          "snippet": { "type": "string" }
        }
      }
    }
  }
}
```

## PDF Schemas

For `extract json`, choose a schema that matches the document. Save just
the JSON block as a file and pass it as `--schema @schema.json`. These
examples leave properties optional: a missing amount is not a zero, and
an absent date is not today's date.

### Invoice / receipt

```json
{
  "type": "object",
  "properties": {
    "vendor": { "type": "string" },
    "invoice_number": { "type": "string" },
    "date": { "type": "string" },
    "currency": { "type": "string" },
    "line_items": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "description": { "type": "string" },
          "quantity": { "type": "number" },
          "unit_price": { "type": "number" },
          "amount": { "type": "number" }
        }
      }
    },
    "tax": { "type": "number" },
    "total": { "type": "number" }
  }
}
```

### Résumé / CV

Use one item per role, even when two positions have the same employer.
Keep dates as printed so that partial dates and "Present" are representable.

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "email": { "type": "string" },
    "experience": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "employer": { "type": "string" },
          "role": { "type": "string" },
          "dates": { "type": "string" }
        }
      }
    },
    "education": { "type": "array", "items": { "type": "string" } },
    "skills": { "type": "array", "items": { "type": "string" } }
  }
}
```

### Application form

An array preserves repeated labels such as "Address". Keep field values
as strings so that an identifier like `0042` retains its leading zeros.

```json
{
  "type": "object",
  "properties": {
    "fields": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "section": { "type": "string" },
          "label": { "type": "string" },
          "value": { "type": "string" }
        }
      }
    }
  }
}
```

### Research paper

This collects a reading outline and bibliography. The abstract is the
one printed in the paper, not a generated summary.

```json
{
  "type": "object",
  "properties": {
    "title": { "type": "string" },
    "authors": { "type": "array", "items": { "type": "string" } },
    "abstract": { "type": "string" },
    "section_headings": { "type": "array", "items": { "type": "string" } },
    "references": { "type": "array", "items": { "type": "string" } }
  }
}
```

### Financial report

Use one entry per metric and period, with the table or figure caption as
its source. Retain the printed value and unit (for example, `(42)` and
`USD millions`) rather than assuming a scale or a sign convention.

```json
{
  "type": "object",
  "properties": {
    "metrics": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "source_caption": { "type": "string" },
          "name": { "type": "string" },
          "period": { "type": "string" },
          "value": { "type": "string" },
          "unit": { "type": "string" }
        }
      }
    }
  }
}
```

## generate Instructions

Effective instructions are specific about what to produce and how to transform the source content.

### Summarize and categorize

Schema: `{stories: [{title, category, summary}]}`

> "For each story on the page, categorize it as tech/business/science/politics/other and write a one-sentence summary."

### Sentiment analysis

Schema: `{reviews: [{text, sentiment, score}]}`

> "For each review, determine the sentiment (positive/negative/neutral) and assign a score from 1-5."

### Extract and reformat

Schema: `{recipes: [{name, prep_time, ingredients, steps}]}`

> "Extract all recipes from this page. List ingredients as an array of strings. Summarize each step in one sentence."

### Competitive analysis

Schema: `{products: [{name, price, pros, cons, verdict}]}`

> "Compare the products on this page. For each, list 2-3 pros and cons, then give a one-sentence verdict."

### Content digest

Schema: `{digest: {title, key_points, action_items, tldr}}`

> "Create a digest of this page. Extract 3-5 key points as bullet-length strings, any action items mentioned, and a single-sentence TLDR."

### Translate / localize

Schema: `{title, body, source_language}`

> "Detect the source language, then translate the article's title and body into English. Preserve paragraph breaks."
