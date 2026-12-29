<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Chroma">
  </picture>
  <h1>Papilio Chroma</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/CHANGELOG.md"><img alt="Repository version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-2458B8"></a>
    <a href="https://pypi.org/project/papilio-chroma/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-chroma?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-chroma/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-chroma/tree/main/docs">Documentation</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/releases">Releases</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/CHANGELOG.md">Changelog</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/CONTRIBUTING.md">Contributing</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/issues">Issues</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/README.fa.md">فارسی</a>
  </p>
</div>

Use typed records, grouped query results and ingestion reports with Chroma collections.

Choose a synchronous or asynchronous client. Store IDs alongside embeddings and use collection filters to narrow queries.

## Installation

```sh
python -m pip install papilio-chroma
```

## Quickstart

The draft is closer to the query vector. Filtering by publication status first returns install, the only published guide.

```python
from papilio_chroma import Chroma, Collection, Hit, Record


def find_published(docs: Collection, vector: list[float]) -> list[Hit]:
    (hits,) = docs.query(
        query_embeddings=vector,
        where={"status": "published"},
        n_results=1,
    )
    return hits


with Chroma.memory() as store:
    docs = store.get_or_create_collection("guides")
    docs.upsert(
        [
            Record("install", [1.0, 0.0], "Installation", {"status": "published"}),
            Record(
                "rewrite", (0.0, 1.0), "New installation guide", {"status": "draft"}
            ),
        ]
    )
    hits = find_published(docs, [0.0, 1.0])
    print(hits[0].record.id)
```

## Optional features

`dishka`

```sh
python -m pip install "papilio-chroma[dishka]"
```

## Guides

- [Chroma](https://github.com/PapilioAPI/papilio-chroma/blob/main/docs/chroma.md)

## Related packages

[`papilio-qdrant`](https://github.com/PapilioAPI/papilio-qdrant) · [`papilio-ts`](https://github.com/PapilioAPI/papilio-ts) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

## License

This project is distributed under the [MIT License](https://github.com/PapilioAPI/papilio-chroma/blob/main/LICENSE).

---

[Architecture](https://github.com/PapilioAPI/papilio-chroma/blob/main/ARCHITECTURE.md) · [Contributing](https://github.com/PapilioAPI/papilio-chroma/blob/main/CONTRIBUTING.md) · [Security](https://github.com/PapilioAPI/papilio-chroma/blob/main/SECURITY.md)
