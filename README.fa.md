<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Papilio Chroma">
  </picture>
  <h1>Papilio Chroma</h1>
</div>

[English](README.md) · [راهنما](docs/README.md) · [معماری](ARCHITECTURE.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md) · [MIT](LICENSE)

کار با رکوردهای نوع‌دار، نتایج گروهی و گزارش ورود داده در Chroma.

کلاینت همگام یا ناهمگام را انتخاب کنید. همراه بردارها شناسه ذخیره کنید و دامنهٔ جست‌وجو را با فیلتر محدود کنید.

## نصب از کد محلی

پایتون >=3.11 · دستور را از ریشهٔ مخزن در یک محیط مجازی اجرا کنید.

```sh
python -m pip install .
```

## نمونه

```python
from papilio_chroma import Record

record = Record(id="a", embedding=[0.1, 0.2])
assert record.id == "a"
```

## امکانات اختیاری

`dishka`

نمونهٔ نصب

```sh
python -m pip install ".[dishka]"
```

## بسته‌های مرتبط

[`papilio-qdrant`](https://github.com/PapilioAPI/papilio-qdrant) · [`papilio-ts`](https://github.com/PapilioAPI/papilio-ts) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

[راهنمای استفاده و تنظیمات](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-chroma/issues)
