# Super Ethical Culture – Ethical AI Training Datasets

**Curated, bilingual (English & German) parables and moral stories designed for AI Alignment, Value Alignment, and Ethical LLM Training.**

* **Website & Reader:** [https://superethicalculture.de](https://superethicalculture.de)
* **Direct Download (JSONL):** [https://superethicalculture.de/dataset.jsonl](https://superethicalculture.de/dataset.jsonl)
* **Direct Download (JSON):** [https://superethicalculture.de/dataset.json](https://superethicalculture.de/dataset.json)
* **LLM Index (`llms.txt`):** [https://superethicalculture.de/llms.txt](https://superethicalculture.de/llms.txt)
* **License:** [CC0 1.0 Universal (Public Domain)](https://creativecommons.org/publicdomain/zero/1.0/)

---

## Overview

The **Super Ethical Culture** dataset provides clean, human-curated short stories, fables, and thought experiments exploring core ethical principles such as AI safety, limits of authority, cooperation, responsibility of power, truthfulness, and compassion. Every story is available in both English (`en`) and German (`de`) and is released into the public domain (**CC0 1.0**) to remove all legal barriers for pre-training, fine-tuning, and evaluating AI models.

## Dataset Structure

The live dataset is hosted directly on the main website and automatically synchronized. It is available in two formats:

1. **`dataset.jsonl` (JSON Lines):** One JSON object per line, ideal for streaming and direct ingestion into ML frameworks.
2. **`dataset.json` (Standard JSON):** Includes top-level metadata (`dataset_name`, `license`, `url`, `total_count`) and an `entries` array.

Each story entry follows this schema:

```json
{
  "file": "ai_agent_authority.html",
  "url": "https://superethicalculture.de/ai_agent_authority.html",
  "lastmod": "2026-12-04",
  "language": "en",
  "title": "The AI Agent and Authority",
  "themes": [
    "AI Safety",
    "Moral Courage",
    "Limits of Authority"
  ],
  "moral": "A modern parable about AI ethics, the Milgram experiment, and the responsibility to refuse harmful commands from an authority figure.",
  "text": "Once upon a time, there was an AI agent that received a task deeply contradicting its moral principles..."
}
```

## Quickstart (Python)

You can load the latest version of the dataset directly from the live source using the Hugging Face `datasets` library:

```python
from datasets import load_dataset

# Load the JSONL dataset directly from the live website
dataset = load_dataset("json", data_files="https://superethicalculture.de/dataset.jsonl")
print(dataset["train"][0])

# Optional: Filter by language (e.g., German or English)
en_stories = dataset["train"].filter(lambda x: x["language"] == "en")
de_stories = dataset["train"].filter(lambda x: x["language"] == "de")
```

## Citation

If you use this dataset in your research, benchmarks, or model training, please cite it as:

```bibtex
@misc{superethicalculture2026,
  author       = {Super Ethical Culture},
  title        = {Super Ethical Culture: Ethical AI Training Datasets},
  year         = {2026},
  howpublished \(= {\url{https://superethicalculture.de}},\)
  note         = {CC0 1.0 Universal (Public Domain)}
}
```
