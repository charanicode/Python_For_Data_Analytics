# Day 30 – Data Visualization using Matplotlib

## Overview

Today, I explored **Matplotlib**, a Python visualization library used to create different types of charts and graphs for data analysis.

The objective was to understand how to visualize numerical data, compare categories, identify patterns, and present analytical information through graphical representations.

## Tools & Libraries Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Dataset

I worked with an E-commerce Sales Dataset containing the following columns:

- Order_ID
- Product
- Category
- Quantity
- Unit_Price
- Profit
- Region
- Revenue

Created a Revenue column using:

```python
df['Revenue'] = df['Quantity'] * df['Unit_Price']
```

## Matplotlib Functions Practiced

### 1. Line Chart – `plt.plot()`

- Visualized Order ID vs Revenue.
- Used markers to highlight individual data points.
- Used `plt.xticks()` to control X-axis tick values.

### 2. Bar Chart – `plt.bar()`

- Visualized total revenue by product.
- Used Pandas `groupby()` and `sum()` to aggregate revenue.
- Compared revenue across different products.

### 3. Pie Chart – `plt.pie()`

- Visualized region-wise revenue distribution.
- Used labels to identify regions.
- Explored percentage formatting using `autopct`.

### 4. Histogram – `plt.hist()`

- Visualized the distribution of profit.
- Used bins to group numerical values.
- Explored frequency distribution.

### 5. Horizontal Bar Chart – `plt.barh()`

- Compared total profit across different regions.
- Practiced horizontal categorical comparisons.

### 6. Scatter Plot – `plt.scatter()`

- Visualized the relationship between Quantity and Revenue.
- Explored the distribution of individual data points.

## Additional Concepts Learned

- `plt.xlabel()` – Add X-axis labels.
- `plt.ylabel()` – Add Y-axis labels.
- `plt.title()` – Add chart titles.
- `plt.xticks()` – Customize X-axis ticks.
- `plt.yticks()` – Customize Y-axis ticks.
- `plt.show()` – Display visualizations.
- `plt.bar_label()` – Add data labels to bars.
- `autopct` – Display percentages in pie charts.
- `bins` – Divide numerical data into intervals in histograms.
- `groupby()` – Group data for aggregation before visualization.

## Key Learnings

- Understood the purpose of different visualization techniques.
- Learned how to convert Pandas DataFrame columns into visual representations.
- Practiced aggregating data before creating charts.
- Understood the difference between categorical and numerical visualizations.
- Learned to customize chart labels, titles, ticks, and percentages.

## Conclusion

This practice helped me understand how Matplotlib can be used to transform raw data into meaningful visualizations and support data analysis through graphical representation.

**Day 30 completed – Continuing my Python Learning Journey!**
