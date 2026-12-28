# Papilio Chroma guide

Use typed records, grouped query results and ingestion reports with Chroma collections.

```python
from papilio_chroma import Record

record = Record(id="a", embedding=[0.1, 0.2])
assert record.id == "a"
```

## Guides

- [Chroma](chroma.md)

## Optional dependencies

- `dishka` — `dishka>=1.10,<2`
