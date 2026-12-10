# E-Commerce Price & Offers Scraper (Ceneo.pl | SQL-Ready & JSON)

[![Open Live Interactive Demo](https://img.shields.io/badge/▶_Open_Live_Interactive_Demo-2563EB?style=for-the-badge)](https://pryma-dar.github.io/ceneo-price-demo/) [![View PostgreSQL SQL Sample](https://img.shields.io/badge/SQL_Export_Sample-336791?style=for-the-badge)](https://github.com/Pryma-Dar/ceneo-price-demo/blob/main/sample_export.sql) [![Run on Apify Store](https://img.shields.io/badge/Run_Actor_on_Apify-00C853?style=for-the-badge)](https://apify.com/u_daryna_u/ecommerce-price-monitor)

Modular Python ETL web scraper and **Apify Actor** designed to extract product metadata, EAN codes, and store offers (including hidden AJAX offers) from **Ceneo.pl**, with a normalized relational output architecture easily adaptable to other e-commerce marketplaces.

## Key Features
* **Keyword Search & Direct URLs:** Search by product name or brand (e.g., *Ekspres ciśnieniowy*, *Dolina Noteci*) or pass direct product URLs.
* **Full Offer Extraction:** Captures both visible top offers and background AJAX-loaded store offers with automatic deduplication.
* **Relational Data Normalization:** Structures scraped data into two normalized entities (`ceneo_products` and `ceneo_offers`) ready for PostgreSQL.
* **Dual Export:** Pushes clean records to Apify Dataset (JSON/CSV/Excel) and generates a ready-to-import `export.sql` dump in Key-Value Store alongside an interactive HTML dashboard (`index.html`).

## Tech Stack
* **Language & Scraping:** Python 3.12, `httpx`, `BeautifulSoup4`, Apify SDK
* **Database & Export:** PostgreSQL 19 (Normalized Schema & ERD), SQL-Ready Dump Generation
