# Flipkart Television Listings: Web Scraping and EDA

Scrapes television listings from Flipkart search results and explores pricing, discounts, ratings, screen sizes and brands.

![Flipkart TV Analytics Dashboard](images/Flipkart%20TV%20Analytics%20Dashboard.png)

## Overview

- **Source:** Flipkart search results for "television"
- **Data:** 984 listings from 41 result pages
- **Tools:** Python, Requests, BeautifulSoup, pandas, NumPy, Matplotlib, Seaborn

## Workflow

![Project workflow](images/flipkart_workflow.png)

1. **Scraping:** fetch result pages with a one-second pause between them and parse each product card.
2. **Feature extraction:** derive brand, screen size, resolution and Smart TV status from the product title using string methods and regular expressions.
3. **Cleaning:** strip currency symbols, convert data types and fill missing discounts, screen sizes and ratings with the median.
4. **Analysis:** univariate, bivariate and multivariate analysis with charts.

## Dataset

| Column | Description |
|---|---|
| `TV_Name` | Product title as listed |
| `Brand` | First word of the title |
| `Price` | Selling price (₹) |
| `MRP` | Maximum retail price (₹) |
| `Discount` | Discount (%) |
| `Rating` | Customer rating |
| `Screen_Size` | Screen size (inches) |
| `Resolution` | Resolution or panel type found in the title |
| `Smart_TV` | Whether the title contains "Smart" |

## Key Findings

| Metric | Result |
|---|---|
| Most listed brands | Samsung (256), Foxsky (200) |
| Average price | ₹51,463 |
| Median price | ₹34,990 |
| Price range | ₹6,151 to ₹5,55,848 |
| Most common screen size | 43 inches |
| Most common resolution label | Ultra HD (4K), 424 listings |
| Smart TV share | 95.3% |
| Average rating (after filling missing values) | 4.22 |
| Highest average price by brand | LG (₹1,22,998), Metz (₹1,06,596) |
| Highest average discount by brand | Uniboom (67.2%), Cellocar (57%), Mp(56%) |
| MRP vs selling price correlation | 0.94 |
| Discount vs rating correlation | -0.00308(almost no relationship) |

## Insights

1. Samsung has the most listings (256), followed by Foxsky (200).
   
![brand](images/brand.png)

3. The average price (₹51,463) is above the median (₹34,990), as expensive models pull the average up.
   
![Price Average Median](images/price_avg_median.png)

5. 43 inches is the most common screen size.

![Screen Size](images/screensize.png)

7. Ultra HD (4K) is the most common resolution label (479 listings), followed by QLED (302).

![HD Analysis](images/HD.png)

9. Smart TVs make up 95.3% of listings.

![Smart TV Analysis](images/smart_tv%20vs%20no%20smart.png)

10. LG and Metz have the highest average prices.
    
![Average Price by Brand](images/avg_price_bybrand.png)

11. Larger screens generally cost more: the average rises from ₹13,148 (32 in) to ₹27,240 (43 in), ₹47,009 (55 in) and ₹69,910 (65 in), though not at every size.

![screen size price ](images/sc%20vs%20price.png)

13. MRP and selling price move closely together (correlation 0.94).

![MRP vs Price](images/mrp%20vs%20price.png)

14. There is almost no relationship between discount and rating (correlation -0.00308). This indicates that higher discounts do not significantly affect customer ratings.

![Rating vs Discount](images/rating%20Vs%20discount.png)

16. Uniboom,Cellecor and Mp Brands have the highest average discounts.

![Discount Analysis](images/h_d.png)

18. SONY (4.54) and Lumio (4.36) have the highest average ratings by brand. Listing counts should be checked before relying on these results.

![rating by brand](images/ratings%20by%20brand.png)

## Recommendations

**For buyers**

- Choose by budget, room size and viewing needs, not by price alone.
- Compare prices across brands. Foxsky is a budget option, while LG and SONY sit at the premium end.
- Look at 43-inch and 4K models if you want the widest choice.
- Pick a Smart TV if you want streaming apps and internet access.
- Compare the selling price with the MRP, and do not buy on discount percentage alone.
- Check ratings and reviews before purchasing.

**For brands and sellers**

- Keep prices competitive and offer useful features.
- Offer more affordable Smart TVs with good picture quality.
- List screen size, resolution, Smart TV features and price clearly.
- Encourage customer reviews and ratings so buyers can compare products.

## Getting Started

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install requests beautifulsoup4 pandas numpy matplotlib seaborn jupyter
jupyter notebook flipkart_analysis_EDA.ipynb
```

## Limitations

- The data is a snapshot of search results. Prices and listings change, so a new run will give different numbers.
- The scraper relies on Flipkart's CSS class names, which may change and break it.
- About 18% of ratings were missing and were filled with the median, which affects rating averages and correlations.
- Listings were not checked for duplicates.
- `Resolution` mixes resolutions (HD Ready, Full HD, 4K, 8K) with panel types (QLED, OLED).
- Brand-level averages do not account for how few listings some brands have.
- Listing counts reflect availability in search results, not sales.

## Disclaimer

This project is for educational purposes. Check Flipkart's terms of use before scraping.
