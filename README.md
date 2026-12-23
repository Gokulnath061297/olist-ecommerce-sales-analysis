# 🛒 Olist Brazilian E-Commerce Sales Analysis (2017–2018)

An end-to-end **Power BI** project analysing ~100,000 orders from **Olist**, a Brazilian online marketplace,
to understand sales growth, top product categories, delivery performance, customer retention and payment behaviour.

**Tools:** Power BI (Power Query, Data Modelling, DAX)

![Overview](images/overview.png)

---

## 📂 Dataset
- **Source:** [Kaggle – Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Period:** Sep 2016 – Oct 2018 (analysis focuses on **Jan 2017 – Aug 2018**, the months with complete data)
- **9 linked tables:** orders, customers, order items, payments, reviews, products, sellers, geolocation, category translation
- Raw files are not uploaded (size limits); download them from the Kaggle link above.

| Table | Rows | Description |
|---|---|---|
| orders | 99,441 | One row per order: status and timestamps |
| customers | 99,441 | Customer location (one row per order) |
| order_items | 112,650 | Products in each order, with price and freight |
| payments | 103,886 | Payment type, instalments and value |
| reviews | 99,224 | Review score (1–5) and comments |
| products | 32,951 | Product category and dimensions |
| sellers | 3,095 | Seller location |
| geolocation | 1,000,163 | Coordinates by zip code |

---

## ❓ Business Questions
1. How did orders and revenue grow, and which months are the busiest?
2. Which product categories bring in the most revenue, and how are they rated?
3. How many orders arrive late, and do late deliveries lower review scores?
4. How many customers buy again, and how valuable are repeat customers?
5. Which states bring in the most revenue, where are deliveries slowest, and how do customers pay?

---

## 🧹 Data Cleaning (Power Query)

| Table | Issue found | Action taken |
|---|---|---|
| orders | 5 date columns stored as text | Converted to Date/Time |
| orders | 3% blank delivery dates | Kept: they belong to undelivered orders (shipped, cancelled, unavailable) |
| orders | 8 "delivered" orders with no delivery date; 166 carrier dates before purchase date | Noted as data errors; excluded from delivery analysis |
| orders | Edge months with very few orders (e.g. Sep 2016: 4, Oct 2018: 4) | Trend charts limited to Jan 2017 – Aug 2018 |
| orders | — | Added `purchase_date`, `delivery_days` and `delivery_status` (On Time / Late / Not Delivered) |
| customers & sellers | Zip codes lost leading zeros (e.g. 1151 → 01151) | Converted to text and padded to 5 digits |
| customers & sellers | City names in lowercase; states as 2-letter codes | Capitalised city names; added full state names |
| sellers | 24 messy city names (e.g. "auriflama/sp", an email address, a number) | Standardised; 1 verified via zip code in geolocation; 2 invalid values set to "Unknown" (611 → 591 cities) |
| order_items | — | No duplicates or invalid prices; added `item_total` = price + freight |
| payments | 3 rows with type "not_defined" and R$0 value | Removed |
| payments | 2 rows with 0 instalments | Corrected to 1 |
| payments | Type names like "credit_card" | Made readable ("Credit Card") |
| reviews | 814 repeated review IDs; 547 orders with 2+ reviews | Kept: one review can cover several orders, and customers can review again |
| reviews | 88% blank titles, 59% blank messages | Removed title column; added `has_comment` and `review_sentiment` (Positive / Neutral / Negative) |
| products | Misspelt columns (`product_name_lenght`) | Renamed |
| products | Categories in Portuguese; 2 missing from translation table; 610 blank | Translated to English; translated the 2 missing ones manually; blanks labelled "Unknown" |
| geolocation | 1M rows, many duplicates; 42 points outside Brazil | Removed invalid points; grouped to one row per zip code (19,010 rows) |

---

## 🔗 Data Model
Star-style model with **orders** at the centre. All relationships are one-to-many with single-direction filtering.
Where a visual needed a filter to flow "upstream" (e.g. review score by product category, customers per month),
`CROSSFILTER` was used inside the measure instead of changing the model.

![Data model](images/data_model.png)

**Key DAX measures:** Total Revenue, Total Orders, Avg Order Value, Items Revenue, Avg Delivery Days,
Late Delivery %, Avg Review Score, Category Review Score, Total / Monthly / Repeat Customers, Repeat Rate %, Revenue per Customer.

---

## 📊 Dashboard

| Page | Preview |
|---|---|
| **1. Overview** – revenue & order trends | ![Overview](images/overview.png) |
| **2. Products** – top categories & ratings | ![Products](images/products.png) |
| **3. Delivery** – delays vs review scores | ![Delivery](images/delivery.png) |
| **4. Customers** – retention & customer value | ![Customers](images/customers.png) |
| **5. Geography & Payments** – states & payment methods | ![Geography & Payments](images/geography_payments.png) |

---

## 💡 Key Insights

**Headline numbers:** R$16.01M revenue · 99,441 orders · R$160.99 average order value · 4.09 average rating

1. **Fast growth.** Orders grew steadily through 2017 and peaked in **Nov 2017 (Black Friday)**. Revenue then held at about **R$1M per month**, and Jan–Aug 2018 revenue (**R$8.7M**) already exceeded the whole of 2017 (**R$7.2M**).
2. **Top categories.** **Health Beauty** is both the top-earning category (**R$1.26M**) and the best-rated among the top 10 (**4.18**). **Bed Bath Table** is #3 in revenue but has the **lowest rating (3.97)** of the top 10.
3. **Late deliveries hurt ratings badly.** Orders take **12 days** on average, and **6.8%** arrive late. Late orders average **2.27 stars vs 4.29** for on-time orders. Delays spiked after Black Friday (**12.4%** in Nov 2017) and peaked in **March 2018 (19%)**.
4. **Very low retention.** Only **3.1%** of 96,096 customers ever ordered again, but repeat customers spend **almost twice as much** (**R$315 vs R$162**) and bring **5.9%** of revenue.
5. **Concentrated sales and regional gaps.** São Paulo, Rio de Janeiro and Minas Gerais bring **62.6%** of revenue (São Paulo alone: R$6.0M). North-eastern states wait much longer: **Alagoas has 21.4% late deliveries (24 days on average)** vs **4.5% (8 days)** in São Paulo. **78%** of revenue is paid by **credit card**, averaging 3.5 instalments.

---

## ✅ Recommendations
1. **Fix delivery delays first.** Late delivery is the single biggest driver of bad reviews. Add logistics capacity before peak seasons (Black Friday, Q1) and set more realistic delivery estimates.
2. **Improve service to the north-east.** Partner with regional carriers or warehouses in states like Alagoas, Maranhão and Ceará, where late rates are 3–5× higher than in São Paulo.
3. **Launch a retention programme.** Repeat customers are worth twice as much. Use post-delivery follow-up emails, loyalty discounts and personalised recommendations to convert one-time buyers.
4. **Review Bed Bath Table quality.** It is a major revenue category with the weakest ratings. Check product quality, descriptions and seller performance.
5. **Keep instalment options prominent.** Most revenue comes from credit cards, often paid in instalments. Interest-free instalment offers are important for Brazilian shoppers.

---

## 📁 Repository Structure
```
olist-ecommerce-sales-analysis/
├── images/      # dashboard and data model screenshots
├── README.md
└── (Olist_Sales_Project.pbix)   # Power BI file
```

## 👤 Author
**Gokulnath G** – [LinkedIn](https://www.linkedin.com/in/gokulnath-g-59a244242) · [Email](mailto:gokulnathganesan1997@gmail.com) · [Portfolio](https://github.com/Gokulnath061297/data-analyst-portfolio)
