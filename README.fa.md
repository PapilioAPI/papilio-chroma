<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Chroma">
  </picture>
  <h1>Papilio Chroma</h1>
</div>

[English](README.md) · [راهنما](docs/README.md) · [معماری](ARCHITECTURE.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md) · [MIT](LICENSE)

کار با رکوردهای نوع‌دار، نتایج گروهی و گزارش ورود داده در Chroma.

کلاینت همگام یا ناهمگام را انتخاب کنید. همراه بردارها شناسه ذخیره کنید و دامنهٔ جست‌وجو را با فیلتر محدود کنید.

## نصب از سورس

نسخهٔ توسعه • پایتون >=3.11. در محیط مجازی و از ریشهٔ مخزن اجرا کنید.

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

[راهنمای استفاده و تنظیمات](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-chroma/issues)
