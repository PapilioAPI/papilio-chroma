<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Chroma">
  </picture>
  <h1>Papilio Chroma</h1>
</div>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Use typed records, grouped query results and ingestion reports with Chroma collections.

Choose a synchronous or asynchronous client. Store IDs alongside embeddings and use collection filters to narrow queries.

## Install from source

Development build • Python >=3.11. Run in a virtual environment from the repository root.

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

[Usage and configuration](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-chroma/issues)
