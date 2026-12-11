# 🇷🇺 Белый список сайтов РФ, цензура интернета [Russian Services & Platforms — 2nd-Level Domains]

[![Format](https://img.shields.io/badge/Format-Markdown%20%26%20Plain%20Text-2ea44f?style=flat-square)](#repository-contents)
[![Scope](https://img.shields.io/badge/Scope-2nd--Level%20Domains%20(SLDs)-0969da?style=flat-square)](#normalization--scope-rules)
[![Encoding](https://img.shields.io/badge/IDN-Unicode%20%E2%86%92%20Punycode%20Ready-8250df?style=flat-square)](#normalization--scope-rules)

A curated, deduplicated reference of **2nd-level domains (SLDs)** covering major Russian digital infrastructure: government portals, state agencies, telecom operators, banks, marketplaces, media outlets, transport platforms, and retail ecosystems.

Designed for **DNS filtering, network allowlists, traffic analysis, and automated punycode normalization**.

---

## ✨ What's Inside

| Category | Coverage Highlights | Count |
| :--- | :--- | :---: |
| 🏛️ **Government & State Agencies** | Госуслуги, ЦБ РФ, Почта России, Честный знак, СБП / МИР, ведомства | 19 |
| 📡 **Telecom Operators** | МТС, МегаФон, Билайн, Ростелеком, t2, СберМобайл, ВТБ-Мобайл | 9 |
| 🏦 **Banking & Finance** | Сбер / НСПК, ВТБ, Альфа-Банк, Газпромбанк, ПСБ, Сбербанк | 4 |
| 🛒 **Marketplaces & Classifieds** | Ozon, Wildberries, Мегамаркет, Авито, Домклик | 5 |
| 💬 **Social & Messengers** | ВКонтакте (`vk.com` / `vk.ru`), Одноклассники, Mail.ru, Max | 4 |
| 📺 **Media & Streaming** | РИА, ТАСС, РБК, Коммерсантъ, федеральные ТВ-каналы, Кинопоиск, Rutube, Okko, Иви | 41 |
| 🚆 **Transport & Ecosystems** | Яндекс, РЖД, Туту.ру, 2ГИС, Деловые линии, Делимобиль, Ситидрайв | 10 |
| 🛍️ **Retail & Delivery** | X5 (Пятёрочка, Перекрёсток), Магнит, ВкусВилл, Самокат, Купер, СДЭК, Додо | 20 |

> **Total:** **120+ unique 2nd-level domains** + a tracked backlog of mobile-only / unconfirmed vendor endpoints (e.g., CGM glucose monitoring apps).

---

## 📂 Repository Contents

* **`README.md`** — Project overview, coverage summary, and normalization guidelines.
* **`DOMAINS.md`** — Full categorized reference tables + a flat, deduplicated pre-punycode list ready for ingestion. *(Rename if you used a different filename.)*

---

## ⚙️ Normalization & Scope Rules

1. **2nd-Level Domains Only:**
   Subdomains (such as `dom.gosuslugi.ru` or `sbp.nspk.ru`) are collapsed into their parent SLD (`gosuslugi.ru`, `nspk.ru`).
2. **Public Suffix Handling (`*.gov.ru`):**
   Government portals hosted under `.gov.ru` (e.g., `duma.gov.ru`, `nalog.gov.ru`, `mchs.gov.ru`) are preserved as 3-label entries in the raw list so downstream scripts don't accidentally collapse distinct agencies into `gov.ru`.
3. **IDN / Punycode Conversion:**
   Cyrillic `.рф` domains (`будьвдвижении.рф`, `объясняем.рф`, `честныйзнак.рф`) are stored in readable Unicode and ready for conversion to ASCII-Compatible Encoding (`xn--...`).

---

## 🚀 Quick Usage (Punycode Normalization)

Convert the raw domain list into lowercase ASCII/Punycode in one line using Python:

```bash
python3 -c '
domains = ["будьвдвижении.рф", "объясняем.рф", "честныйзнак.рф"]
for d in domains:
    print(d.strip().lower().encode("idna").decode("ascii"))
'
