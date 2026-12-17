# Walmart Weekly Sales — Department Efficiency Analysis (2012)

Google Sheets project from the **TripleTen Data Analyst** program. I analyzed Walmart weekly sales from January to October 2012 (**45 stores, 28,845 weekly records**) for the commercial team, to find which departments generate sales most efficiently and which contribute the most to the business.

## Business questions
1. Which department categories were most efficient at generating sales in 2012?
2. Which departments contributed the most, and which underperformed?

## Tools
- Google Sheets: data cleaning, lookups to join catalogs, pivot tables, KPI cards and a dashboard with a store-type filter

## Process
- **Raw data:** weekly sales by store and department, a department catalog and a store catalog (type A/B/C and size).
- **Cleaning:** kept only 2012, standardized the week column, joined department names and store type/size.
- **KPIs:** *Sales per m²* (sales adjusted by store size, to measure efficiency) and *Department share %* (each department's share of total 2012 sales).
- **QA checks:** e.g. sales with no matching department in the catalog.
- **Dashboard + executive summary** using the Context → Finding → Implication method.

## Key findings
- Total sales Jan–Oct 2012: **$558.4M**.
- **Grocery & Staples** leads efficiency with **679.86 sales per m²**, about 15× more than Garden & Outdoor (44.69).
- The 4 most efficient departments (Grocery & Staples, Fresh Food, Household & Paper, Health & Wellness) are also the top sellers: together **45.6%** of sales.
- Snacks & Beverages ranks 6th in efficiency but 8th in sales, so it performs above its sales size.
- Garden & Outdoor (1.07%) and Office, School & Crafts (1.47%) contribute only **2.5%** combined.
- **5.3%** of sales belong to department 16, which doesn't exist in the catalog (data-quality issue).

## Department ranking
| Department | Sales per m² | Share of sales |
|---|---|---|
| Grocery & Staples | 679.86 | 15.23% |
| Fresh Food | 489.64 | 10.66% |
| Household & Paper | 473.21 | 10.54% |
| Health & Wellness | 427.19 | 9.13% |
| Clothing | 303.42 | 7.20% |
| Snacks & Beverages | 298.50 | 6.35% |
| Home & Seasonal | 263.52 | 6.78% |
| Baby & Family Care | 258.91 | 6.41% |
| Consumer Electronics | 243.77 | 5.99% |
| *Unknown department (16)* | 220.63 | 5.27% |
| Automotive | 209.63 | 4.90% |
| Pet Care | 193.59 | 4.75% |
| Toys & Games | 175.74 | 4.26% |
| Office, School & Crafts | 62.44 | 1.47% |
| Garden & Outdoor | 44.69 | 1.07% |

## Recommendations
- Prioritize space and inventory for the 4 leading departments.
- Consider more space or visibility for Snacks & Beverages, which outperforms its sales size.
- Review assortment and seasonality in Garden and Office before cutting their budget.
- Ask the data team to identify department 16 to avoid decisions based on incomplete data.

## Limitations
- Store size covers the whole store, not each department, so sales per m² is an approximation.
- Garden & Outdoor doesn't sell in every store (43 of 45).

---
**Author:** Manuel Ernesto Acosta Tirado — Mechatronics Engineer & Data Analyst
