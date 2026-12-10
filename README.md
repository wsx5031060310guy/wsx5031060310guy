### Hi, I'm Mike (ChihSheng Feng)

I build small, well-tested tools for data and AI-agent workflows at [Sainso Technology (聖索科技)](https://sainso-tech.com), and ship web products for small businesses in Taiwan.

我在聖索科技做資料與 AI agent 工作流程的小工具，也為台灣中小企業做網路產品。

#### Open source

**[csv-twinread](https://github.com/wsx5031060310guy/csv-twinread)** finds the cells where pandas and DuckDB read the same CSV differently. On the public airport-codes dataset, pandas reads the text `NA` as missing, so 39,935 airports lose their continent (North America) without a warning.

```bash
pip install csv-twinread
twinread data.csv
```

It also ships an agent skill, so coding agents run the check before they swap CSV readers. [PyPI](https://pypi.org/project/csv-twinread/)

#### Products for Taiwan's small businesses

| Project | What it does |
| --- | --- |
| [DocGen TW](https://github.com/wsx5031060310guy/docgen-tw) · [demo](https://docgen-tw.vercel.app) | Contracts that cite the relevant Taiwanese law, with e-signatures and payment reminders |
| [TinyCRM TW](https://github.com/wsx5031060310guy/tinycrm-tw) · [demo](https://tinycrm-tw.vercel.app) | Mobile-first mini CRM with LINE notes and Excel export (in development) |
| [StayMini](https://github.com/wsx5031060310guy/StayMini) · [demo](https://stay-mini.vercel.app) | Website and booking-inquiry template for independent B&Bs (MVP) |

#### Writing

Technical notes in English, Japanese and Traditional Chinese: [notes](https://github.com/wsx5031060310guy/notes) · [Medium](https://medium.com/@wsx5031060310guy)
