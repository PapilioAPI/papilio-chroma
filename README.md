<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Papilio Chroma">
  </picture>
  <h1>Papilio Chroma</h1>
</div>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Use typed records, grouped query results and ingestion reports with Chroma collections.

Choose a synchronous or asynchronous client. Store IDs alongside embeddings and use collection filters to narrow queries.

## Install from a checkout

Python >=3.11 · Run from the repository root in a virtual environment.

```sh
python -m pip install .
```

## Example

```python
from papilio_chroma import Record

record = Record(id="a", embedding=[0.1, 0.2])
assert record.id == "a"
```

## Optional features

`dishka`

Example installation

```sh
python -m pip install ".[dishka]"
```

## Related packages

[`papilio-qdrant`](https://github.com/PapilioAPI/papilio-qdrant) · [`papilio-ts`](https://github.com/PapilioAPI/papilio-ts) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

[Usage and configuration](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-chroma/issues)
