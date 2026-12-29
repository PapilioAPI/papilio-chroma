<div align="center" dir="rtl">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Chroma">
  </picture>
  <h1>Papilio Chroma</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/CHANGELOG.md"><img alt="Repository version 0.0.1" src="https://img.shields.io/badge/version-0.0.1-2458B8"></a>
    <a href="https://pypi.org/project/papilio-chroma/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-chroma?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-chroma/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-chroma/tree/main/docs">مستندات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/releases">انتشارها</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/CHANGELOG.md">تغییرات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/CONTRIBUTING.md">مشارکت</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/issues">گزارش مشکل</a> ·
    <a href="https://github.com/PapilioAPI/papilio-chroma/blob/main/README.md">English</a>
  </p>
</div>

<div dir="rtl">

کار با رکوردهای نوع‌دار، نتایج گروهی و گزارش ورود داده در Chroma.

کلاینت همگام یا ناهمگام را انتخاب کنید. همراه بردارها شناسه ذخیره کنید و دامنهٔ جست‌وجو را با فیلتر محدود کنید.

## نصب

<div dir="ltr">

```sh
python -m pip install papilio-chroma
```

</div>

## نمونهٔ استفاده

بردار پیش‌نویس به جست‌وجو نزدیک‌تر است. با فیلتر وضعیت انتشار، فقط راهنمای منتشرشده با شناسهٔ install برمی‌گردد.

<div dir="ltr">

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

</div>

## امکانات اختیاری

`dishka`

<div dir="ltr">

```sh
python -m pip install "papilio-chroma[dishka]"
```

</div>

## راهنماهای کاربردی

- [Chroma](https://github.com/PapilioAPI/papilio-chroma/blob/main/docs/chroma.md)

## بسته‌های مرتبط

[`papilio-qdrant`](https://github.com/PapilioAPI/papilio-qdrant) · [`papilio-ts`](https://github.com/PapilioAPI/papilio-ts) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

## مجوز

کد این پروژه با [مجوز MIT](https://github.com/PapilioAPI/papilio-chroma/blob/main/LICENSE) منتشر می‌شود.

---

[معماری](https://github.com/PapilioAPI/papilio-chroma/blob/main/ARCHITECTURE.md) · [مشارکت](https://github.com/PapilioAPI/papilio-chroma/blob/main/CONTRIBUTING.md) · [امنیت](https://github.com/PapilioAPI/papilio-chroma/blob/main/SECURITY.md)

</div>
