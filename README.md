---
license: cc-by-4.0
language:
- en
tags:
- psilocybin-integration
- psychedelic-integration
- taxonomy
- educational-resources
- knowledge-graph
pretty_name: Psilocybin Integration Public Taxonomy and Educational Reference Dataset
size_categories:
- n<1K
configs:
- config_name: taxonomy
  data_files: data/taxonomy.json
- config_name: questions
  data_files: data/questions.jsonl
- config_name: editorials
  data_files: data/editorials.jsonl
- config_name: public_scenarios
  data_files: data/public_scenarios.jsonl
- config_name: glossary
  data_files: data/glossary.jsonl
- config_name: faq
  data_files: data/faq.jsonl
- config_name: methods_and_tools
  data_files: data/methods_and_tools.jsonl
- config_name: journals_and_media
  data_files: data/journals_and_media.jsonl
- config_name: ai_eval_prompts
  data_files: data/ai_eval_prompts.jsonl
- config_name: book_metadata
  data_files: data/book_metadata.json
---

# Psilocybin Integration Public Taxonomy & Educational Reference Dataset (v1.0.0)

**Release status:** the December 22, 2026 snapshot is prepared for version 1.0.0, with taxonomy and question records refreshed from live public sources. Published December 22, 2026: [GitHub v1.0.0 release](https://github.com/mallan67/psilocybin-integration-taxonomy/releases/tag/v1.0.0) and [Zenodo version DOI 10.5281/zenodo.25522898](https://doi.org/10.5281/zenodo.25522898). The [concept DOI 10.5281/zenodo.25522897](https://doi.org/10.5281/zenodo.25522897) identifies all versions. The canonical live inventory is [discovery.json](https://www.mayaallan.com/discovery.json) and the [English sitemap](https://www.mayaallan.com/sitemap-en.xml). A versioned archival release is a snapshot, not a separate live source.

A structured, machine-readable index of the **public educational material** published by Maya Allan on [mayaallan.com](https://www.mayaallan.com/?utm_source=github&utm_medium=referral&utm_campaign=taxonomy-v1&utm_content=author-intro), author of [*Psilocybin Integration Guide: 40 Real Scenarios for Navigating What You See, Feel & Experience*](https://www.mayaallan.com/books/psilocybin-integration-guide?utm_source=github&utm_medium=referral&utm_campaign=taxonomy-v1&utm_content=book-intro).

It is meant for search engines, AI assistants, researchers, educators, and developers who want a clean map of the site's public taxonomy, questions, essays, glossary, FAQs, reflection tools, journals, and media, with canonical links back to each page.

## What is included

Every record comes from content that is already publicly published on mayaallan.com (the public `/discovery.json` and `/feed.json` feeds, the public Markdown representations of published pages, public page metadata, and the site's public content files). The taxonomy and all 317 question records were verified against the live discovery feed, English sitemap and public Markdown on 22 December 2026. The remaining content fields retain the 19 December 2026 snapshot; their page inventory was checked where applicable.

| File | Records | Contents |
|---|---:|---|
| `data/taxonomy.json` | 29 subjects, 97 reading topics, 7 layers, 16 hubs, 74 clusters | The site's public discovery taxonomy, with links between subjects, topics, layers, hubs, clusters, essays, and questions. |
| `data/questions.jsonl` | 317 | Published English question pages: slug, question, short answer, section headings, cited sources, subject/topic/cluster/hub ids, publication date (where known), last-modified date, canonical URL. |
| `data/editorials.jsonl` | 21 | Published essays and blog articles: slug, title, summary, tags, section headings, subject/topic ids, dates, canonical URL. |
| `data/public_scenarios.jsonl` | 9 | The 9 scenario guides the author approved for public release: slug, title, public summary, tags, keywords, topic/cluster ids, dates, canonical URL. Metadata and summaries only. |
| `data/glossary.jsonl` | 23 | Public glossary terms: term, alternate names, category, definition, related terms, canonical URL. |
| `data/faq.jsonl` | 18 | Public reader FAQ entries: question, answer, category, related URL, canonical URL. |
| `data/methods_and_tools.jsonl` | 13 | `/methods`, `/practices`, the 7 `/layers/*` pages, the free interactive tools (`/integration-reflection`, `/belief-inquiry`, `/nervous-system-reset`), and `/educational-resources`. |
| `data/journals_and_media.jsonl` | 14 | The free 7-day integration journal, the 7 free printable reflection journals, and 6 public media pages (5 video episodes of *The Inner Journey* and 1 image). |
| `data/ai_eval_prompts.jsonl` | 44 | Public-safe reader-intent prompts used to evaluate how AI assistants answer questions about these topics, with the mayaallan.com pages expected to answer them. |
| `data/book_metadata.json` | 1 | Bibliographic metadata for *Psilocybin Integration Guide*: title, subtitle, author, ISBNs, ASIN, Wikidata ids, genres, canonical URL. |

## What is NOT included

- The text of the book, the paid PDF, the manuscript, or chapters.
- Any scenario that the author has not approved for public release. The book describes 40 scenarios; only the 9 public scenario guides listed in the site's public allowlist are included, and only as metadata and summaries.
- Drafts, admin or private configuration, credentials, or user data.
- Full article bodies. Records carry titles, summaries/short answers, headings, tags, and canonical URLs so readers and machines go to the original page.

## Schema notes

- `subjects`, `reading_topics`, `clusters`, and `hubs` fields hold ids that match `id`/`slug` values in `data/taxonomy.json`.
- `url` is always the canonical `https://www.mayaallan.com/...` page.
- All records are English (`language: "en"`).
- JSONL files contain one JSON object per line.
- Question `date_published` retains the original publication date recorded in the previous snapshot where available; newly discovered records use null if the public page does not state an original publication date. `date_modified` is taken from the public Markdown page date. Questions include linked cited sources only. Hub membership retains the prior verified mapping plus explicit public cluster links.

## Loading

```python
from datasets import load_dataset

questions = load_dataset("json", data_files="data/questions.jsonl", split="train")
glossary = load_dataset("json", data_files="data/glossary.jsonl", split="train")
```

```python
import json
taxonomy = json.load(open("data/taxonomy.json"))
```

## Intended use and limitations

Educational reference and discovery only. The material is non-clinical and is not medical, psychological, or legal advice, and it does not provide instructions for obtaining, dosing, or using any substance. Summaries can lag behind the live pages; the canonical URL is authoritative.

## License

The dataset compilation and metadata are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](./LICENSE). Please attribute:

> Maya Allan, "Psilocybin Integration Public Taxonomy & Educational Reference Dataset", v1.0.0, https://www.mayaallan.com

## Citation

```bibtex
@dataset{allan_psilocybin_integration_public_taxonomy_2026,
  author    = {Allan, Maya},
  title     = {Psilocybin Integration Public Taxonomy and Educational Reference Dataset},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Maya Allan},
  doi       = {10.5281/zenodo.25522898},
  url       = {https://doi.org/10.5281/zenodo.25522898}
}
```

See also [CITATION.cff](./CITATION.cff).

## Links

- Author website: [mayaallan.com](https://www.mayaallan.com/?utm_source=github&utm_medium=referral&utm_campaign=taxonomy-v1&utm_content=author-links)
- Book: [*Psilocybin Integration Guide*](https://www.mayaallan.com/books/psilocybin-integration-guide?utm_source=github&utm_medium=referral&utm_campaign=taxonomy-v1&utm_content=book-links)
- Developer documentation: [Live public discovery interfaces](https://www.mayaallan.com/developers?utm_source=github&utm_medium=referral&utm_campaign=taxonomy-v1&utm_content=developer-links)
- Public discovery taxonomy: <https://www.mayaallan.com/discovery.json>
- Public MCP connector: <https://www.mayaallan.com/connector>
- Book on Wikidata: [Q142586330](https://www.wikidata.org/wiki/Q142586330) · Author on Wikidata: [Q142586346](https://www.wikidata.org/wiki/Q142586346)
