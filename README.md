<div align="center">

# MAZRON — Supply Chain & Inventory Intelligence

### Sales looked fine. The margin was the story.

**A seven-page interactive report on two years of multi-country retail operations: demand, inventory health, supplier lead times and replenishment risk across 60 SKUs, 5 countries and 4 channels.**

</div>

<p align="center">
  <img src="01-home.png" alt="Home page of the MAZRON dashboard with dataset coverage, headline figures and the seven page cards" width="92%" />
</p>

<p align="center">
  <a href="https://momahmoud02.github.io/MAZRON/"><strong>▶ Open the live dashboard</strong></a><br />
  <sub>Runs in the browser, no install. Built on a synthetic dataset, as noted below.</sub>
</p>

---

## About the project

I built this as a portfolio case study in supply chain analytics. The sales reports could tell you what we sold. They could not tell you where the margin went, which products were out of stock while cash sat in slow movers, or which suppliers actually delivered on time.

So I put the whole operation in one model: 12,000 order lines and 14,400 monthly inventory records, tied together so revenue, margin, stock and supplier performance are read from the same numbers.

> **Data note:** MAZRON is a fictional business case. The figures come from a **synthetic dataset** I prepared for this project and are not reported results of any real company.

## The problem

Three questions started it:

- Where does the profit margin go?
- Which products run out of stock while cash is tied up in slow movers?
- Do suppliers actually deliver inside their contracted lead time?

## How I solved it

1. **Excel and Power Query.** Started from the raw workbook and checked row counts, keys, duplicate orders and missing months before building anything.
2. **Data model.** Order lines, inventory snapshots, products, suppliers, markets and channels, joined so every page filters and totals the same way.
3. **Measures.** Net sales, gross margin, stockout days, lead-time gap and ABC class, each defined once and reused across the report.
4. **The report.** Seven pages in the Power BI look, built as a single self-contained page: a country filter for the five markets, a year filter, dark and light mode and one-click reset. Each chart follows the question it answers — Pareto for revenue concentration, a bubble scatter for revenue against margin per SKU, a dumbbell for contracted versus actual lead time, and a country-by-month heat map for stockouts.

## What the dashboard shows

| Page | Question it answers |
| :--- | :--- |
| **Home** | What is in this dataset, and what does the whole picture look like at a glance? |
| **Executive Overview** | How did net sales, gross profit and stockouts move, and what is behind the margin? |
| **Demand & Sales** | Where does revenue come from by category and channel, and what do promotions cost? |
| **Inventory Health** | How much capital sits in stock, how much of it is idle, and where do stockouts cluster? |
| **Products & ABC** | How concentrated is revenue, and which SKUs earn their margin? |
| **Suppliers & Lead Time** | Who delivers late against contract, and what does that lateness cost in stockouts? |
| **Replenishment** | Which SKUs carry the most exposure, and what should be expedited, replenished or rebalanced? |

## Key numbers (synthetic data, Jan 2025 – Dec 2026)

| Metric | Value |
| :--- | :--- |
| Net sales | $5.92M over 24 months, +2.2% year on year like-for-like |
| Gross profit | $2.17M, 36.7% margin against a 40% target |
| Volume | 37,018 units, 8,403 orders, $704 average order value |
| Promoted revenue | 46% of revenue at 33.2% margin versus 39.7% on full-price lines, 6.6 pts thinner |
| Stockouts | 21,850 stockout days; 55% of stock records lost at least one selling day |
| Inventory imbalance | 26.2% of records above 115% of target stock, 13.5% below reorder point |
| Inventory value | $8.35M average monthly stock value |
| Suppliers | Average lead time 11.5 days; 4 of 12 run more than 2 days over contract, the worst at +7.5 days |
| Concentration | Top SKU is 4.0% of revenue, the top 20 SKUs are 57.1% |

## What I learned

A stockout is rarely a warehouse problem. In this dataset it usually starts as a lead-time problem that reaches the shelf two months later. And margin does not disappear in one decision, it leaks through a hundred promotions that each look small.

The numbers describe what moved. They do not prove what caused it, so I kept causes out of the conclusions and left the open questions on the replenishment page as priorities to investigate.

## Pages

| Home | Executive Overview |
| :---: | :---: |
| ![Home](01-home.png) | ![Executive Overview](02-overview.png) |

| Demand & Sales | Inventory Health |
| :---: | :---: |
| ![Demand and Sales](03-demand.png) | ![Inventory Health](04-inventory.png) |

| Products & ABC | Suppliers & Lead Time |
| :---: | :---: |
| ![Products and ABC](05-products.png) | ![Suppliers and Lead Time](06-suppliers.png) |

| Replenishment |
| :---: |
| ![Replenishment](07-replenishment.png) |

## Repository contents

| File / folder | Purpose |
| :--- | :--- |
| [`index.html`](index.html) | The interactive dashboard, a single self-contained page. |
| `01-home.png` … `07-replenishment.png` | Screenshots of the seven pages at 1920 x 1080. |
| `README.md` | This file. |

---

## الملخص بالعربي

مشروع داشبورد بشكل Power BI لشركة MAZRON، شركة Retail افتراضية على داتا **synthetic** (مش نتايج شركة حقيقية)، سنتين من يناير 2025 لحد ديسمبر 2026، على 60 منتج و5 بلاد و4 قنوات بيع و12 مورد.

- **٧ صفحات:** الصفحة الرئيسية، نظرة عامة، الطلب والمبيعات، صحة المخزون، المنتجات وABC، الموردين والـLead Time، وإعادة التموين.
- **أهم الأرقام:** صافي مبيعات 5.92 مليون دولار، مجمل ربح 2.17 مليون بهامش 36.7% (الهدف 40%)، 37,018 وحدة، ومتوسط قيمة أوردر 704 دولار.
- **أهم ملاحظتين:** 46% من الإيراد جاي من منتجات عليها عروض بهامش أقل بـ6.6 نقطة، و55% من سجلات المخزون فيها يوم بيع ضايع على الأقل، وفي نفس الوقت 26.2% من السجلات أعلى من الـTarget Stock.
- **الموردين:** متوسط الـLead Time 11.5 يوم، و4 موردين من 12 متأخرين أكتر من يومين عن التعاقد، وأسوأهم +7.5 يوم.
- **اللي اتعلمته:** الـStockout غالبًا مش مشكلة مخزن، هو مشكلة Lead Time بتظهر على الرف بعدها بشهرين، والهامش مش بيضيع في قرار واحد لكن في خصومات صغيرة كتير.
