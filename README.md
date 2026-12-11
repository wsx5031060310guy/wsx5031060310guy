### Hi, I'm Mike (ChihSheng Feng)

I build small, well-tested tools for data and AI-agent workflows at [Sainso Technology (聖索科技)](https://sainso-tech.com), and ship web products for small businesses in Taiwan.

我在聖索科技做資料與 AI agent 工作流程的小工具，也為台灣中小企業做網路產品。

#### Open source

**[twinread](https://github.com/wsx5031060310guy/twinread)**: each tool reads one input with several popular libraries on their default settings and shows where they disagree, before the difference reaches production.

| Tool | Compares |
| --- | --- |
| [csv-twinread](https://github.com/wsx5031060310guy/csv-twinread) | pandas and DuckDB reading the same CSV |
| [env-twinread](https://github.com/wsx5031060310guy/env-twinread) | python-dotenv, Node, npm `dotenv`, docker compose and kubectl reading the same `.env` file |
| [cron-twinread](https://github.com/wsx5031060310guy/cron-twinread) | six Python and Node scheduler libraries reading the same cron expression |
| [date-twinread](https://github.com/wsx5031060310guy/date-twinread) | Python and JavaScript parsers reading the same date string |
| [email-twinread](https://github.com/wsx5031060310guy/email-twinread) | seven Python and JavaScript validators and the browser's `type=email` rule checking the same email address |
| [slug-twinread](https://github.com/wsx5031060310guy/slug-twinread) | Python and JavaScript slug libraries and the heading-anchor generators of MkDocs, GitHub, Docusaurus and VitePress turning the same title into a URL slug or `#anchor` |

For example, on the public airport-codes dataset pandas reads the text `NA` as missing, so 39,935 airports lose their continent (North America) without a warning:

```bash
uvx csv-twinread data.csv
```

All six are on PyPI and ship agent skills, so coding agents run the check before they swap readers. In Claude Code, `/plugin marketplace add wsx5031060310guy/twinread` and then `/plugin install twinread@twinread` adds all six skills.

#### Products for Taiwan's small businesses

| Project | What it does |
| --- | --- |
| [DocGen TW](https://github.com/wsx5031060310guy/docgen-tw) · [demo](https://docgen-tw.vercel.app) | Contracts that cite the relevant Taiwanese law, with e-signatures and payment reminders |
| [TinyCRM TW](https://github.com/wsx5031060310guy/tinycrm-tw) · [demo](https://tinycrm-tw.vercel.app) | Mobile-first mini CRM with LINE notes and Excel export (in development) |
| [StayMini](https://github.com/wsx5031060310guy/StayMini) · [demo](https://stay-mini.vercel.app) | Website and booking-inquiry template for independent B&Bs (MVP) |

#### Writing

Technical notes in English, Japanese and Traditional Chinese: [notes](https://github.com/wsx5031060310guy/notes) · [Medium](https://medium.com/@wsx5031060310guy)
