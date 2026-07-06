<img width="1375" height="741" alt="assetsdashboard_preview png" src="https://github.com/user-attachments/assets/69bd4a2f-fa27-4e56-a864-3d29a9c2d09b" />
# Financial Performance Dashboard

A Power BI dashboard analyzing Sales, Profit, and Discount trends across Countries, Products, and Customer Segments. I built this to understand the working of an enterprise, pulling out findings that would actually be worth acting on and providing an analysis on it.

## Selection Criteria

This was my first project, so before anything else, it mattered to me to actually understand the business and the story behind the numbers, not just jump into building charts. I used Microsoft's "Financial Sample" dataset for that reason — it has enough dimensions (country, product, segment, time) to actually understand how a business is performing, instead of just reporting a single total. About 700 plus rows, 5 countries, 6 products, 5 customer segments, with fields for units sold, price, gross sales, discounts, COGS and much more.

## Analytical Approach

Before building anything, I wrote down three questions I wanted the dashboard to answer:

- Which countries and products are actually driving profit, not just revenue?
- How much money is being given up through discounts, and does it look justified?
- Is spend (manufacturing, in this dataset) going where the value actually is?

I built the visuals around those three questions instead of just throwing every chart type at the data. A couple of times I deliberately placed two charts next to each other on purpose like units sold by country right next to profit by country.

## Dashboard Overview

- KPI cards: Gross Sales, Total Sales, Total Profit, Profit Margin, Total Discount
- Top 3 products by revenue
- Global sales split by country
- Sales split by customer segment
- Units sold by country
- Profit by country placed right below the units chart on purpose
- Manufacturing spend by segment
- Product and Segment slicers so anything on the page can be filtered at once

## Analysis

### 1. Volume and profit tell different stories

Canada has the highest units sold at 228K, but France has the highest profit at 3.2M not Canada. Germany and the US are close behind France in profit (both around 2.9–3.1M) despite lower unit counts than Canada. Mexico is lowest on both units (191K) and profit (2.8M).

What I comprehend is that Canada is probably selling more of a lower-margin product or selling at a lower average price, while France is getting a better margin per unit sold. The takeaway is clear "Top Performing Market" ranking based on units sold is Canada but completely misses that France is the more Profitable Market. An investor referring to this data to decide where to invest more sales effort should also be looking at the profit chart and not only the units chart.

### 2. Product Analysis

Of the Top 3 Products, Paseo brings in 31.1M compared to 18.62M for VTT and 17.22M for Velo. That's just under half of the combined top-3 revenue. This isn't necessarily a bad thing, it just means Paseo is genuinely the strongest product. But from a risk standpoint, it means the business is more exposed than it might realize to Paseo. If I were providing analysis, I'd frame it as "Paseo is doing great" but it is important for us that we should decide what our Plan B looks like if Paseo underperforms next quarter.

### 3. Margin Leak

Total discounts are 9.21M against Gross Sales of 120M, which works out to about 7.7%. On its own that sounds manageable. But Total Profit for the same period is 15M. That means the amount given away in discounts is worth roughly 61% of the amount the business actually keeps as profit.

## Tools and How I Built It

- Power BI Desktop for the report itself
- Power Query to clean and shape the raw data
- Power Pivot for creation of relationships, dimensions, facts and much more
- DAX for the calculated measures
- Power View for visualization purpose

Some of the measures:

```DAX
Total Profit = SUM(Financials[Profit])
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
Total Discount = SUM(Financials[Discounts])
Discount Rate = DIVIDE([Total Discount], [Gross Sales], 0)
```

## Conclusion

Going into this, I expected the hardest part to be building the visuals. It wasn't the harder part of this was slowing down enough to ask what each chart was actually telling me instead of moving on to the next one. The volume-vs-profit gap in Problem 1 is the clearest example: if I'd only glanced at the units-sold chart, I would've walked away thinking Canada was the strongest market, which isn't true once profit is factored in.

The biggest thing this project taught me wasn't how to build charts in Power BI, it was how easy it is to draw the wrong conclusion if you only look at one number in isolation. The units-sold vs profit comparison for Canada and France is the clearest example. If I'd stopped at the units chart, I'd have called Canada the strongest market, and I'd have been wrong. Putting related charts side by side and asking "does this actually hold up" before moving on made the biggest difference in what I actually found.
