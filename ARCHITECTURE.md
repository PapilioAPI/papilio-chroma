# Papilio Chroma architecture

Use typed records, grouped query results and ingestion reports with Chroma collections.

## Usage boundary

Choose a synchronous or asynchronous client. Store IDs alongside embeddings and use collection filters to narrow queries.

## Package boundary

The repository builds `papilio_chroma` from the directory of the same name at the repository root. Start at [the public API](papilio_chroma/__init__.py).

The package groups its public code under `collections.py`, `dishka.py`, `meta.py`.

This package has no runtime dependency on another Papilio project.

## Import migration

This project owns the `chroma` functionality extracted from `papilio-vector`. Import it through `papilio_chroma`. [See usage](docs/README.md).
