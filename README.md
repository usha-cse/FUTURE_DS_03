# 📊 Marketing Funnel & Conversion Performance Analysis

## 1. Project Overview

This project focuses on analyzing e-commerce user behavior to understand how visitors progress through different stages of the purchasing journey, from viewing products to adding them to their carts and completing purchases.

Using the October and November 2019 e-commerce event dataset, the project evaluates conversion rates, identifies customer drop-off points, compares product category performance, and examines how conversion behavior changes across different hours and weekdays.

The analysis was performed using Python and DuckDB, with Power BI used to develop an interactive dashboard for presenting key findings and business recommendations.

## 2. Objectives

- Analyze the e-commerce customer journey from product views to cart additions and purchases.
- Calculate conversion rates at each stage of the funnel.
- Identify major customer drop-off points and potential areas for improvement.
- Compare conversion performance between October and November.
- Analyze product category performance to identify high- and low-converting categories.
- Examine hourly and weekday conversion patterns.
- Provide actionable recommendations to improve customer conversion and reduce cart abandonment.

## 3. Tools and Technologies

- **Python:** Used for data analysis and data processing.
- **DuckDB:** Used to query and process large CSV datasets efficiently.
- **Pandas:** Used to work with aggregated analysis results.
- **Power BI Desktop:** Used to create interactive dashboards and visualize funnel performance.
- **Jupyter Notebook:** Used as the development environment for analysis.
- **GitHub:** Used for project documentation and version control.

## 4. Dataset

**Dataset:** E-Commerce User Behavior Dataset

The dataset contains user interaction events from a multi-category e-commerce store.

The analysis uses two monthly files:

- `2019-Oct.csv`
- `2019-Nov.csv`

The dataset contains approximately 110 million event records across the two months.

**Important columns used:**

- `event_time` – Timestamp of the user activity.
- `event_type` – Type of interaction, such as view, cart, or purchase.
- `product_id` – Unique product identifier.
- `category_code` – Product category classification.
- `brand` – Product brand.
- `price` – Product price.
- `user_id` – Unique user identifier.
- `user_session` – Session identifier.

**Funnel stages:**

- **View:** Represents product browsing activity.
- **Cart:** Represents a high-intent shopping action and is used as a proxy for a marketing lead.
- **Purchase:** Represents a completed purchase.

Since the dataset does not contain formal marketing lead events, cart activity is treated as a purchase-intent proxy rather than an actual marketing lead.

## 5. Project Workflow

### Step 1: Data Understanding

- Explored the dataset structure and identified relevant columns.
- Examined event types, user sessions, timestamps, and product categories.
- Analyzed the size and distribution of the October and November datasets.

### Step 2: Data Processing and Querying

- Used DuckDB to process large CSV files directly without loading the complete datasets into Pandas memory.
- Filtered relevant event types: view, cart, and purchase.
- Used session identifiers and event timestamps to analyze customer progression through the funnel.
- Applied chronological event sequencing to identify sessions progressing from product views to cart additions and purchases.

### Step 3: Funnel Analysis

- Calculated view-to-cart conversion.
- Calculated cart-to-purchase conversion.
- Calculated overall view-to-purchase conversion.
- Identified drop-offs between consecutive funnel stages.
- Compared monthly funnel performance.

### Step 4: Category Performance Analysis

- Analyzed conversion performance across product categories.
- Compared category-level view, cart, and purchase sessions.
- Identified categories with strong conversion and categories with improvement opportunities.

### Step 5: Time-Based Analysis

- Examined conversion performance across different hours of the day.
- Compared weekday conversion rates.
- Identified periods with relatively stronger and weaker conversion performance.

### Step 6: Power BI Dashboard Development

- Exported aggregated analysis results into CSV files.
- Imported the processed datasets into Power BI Desktop.
- Developed visualizations for monthly, daily, category-wise, hourly, and weekday funnel performance.
- Created KPI cards to highlight important conversion metrics.
- Organized the findings into dashboard pages for business interpretation.

## 6. Key Business Insights

### Overall Funnel Performance

- Overall view-to-purchase conversion increased from **3.12% in October to 4.59% in November**.
- View-to-cart conversion improved from **6.16% to 12.50%**.
- Cart-to-purchase conversion declined from **50.67% to 36.76%**.

### Customer Drop-Off Analysis

- View-to-cart drop-off decreased from **93.84% to 87.50%**.
- Cart-to-purchase drop-off increased from **49.33% to 63.24%**.
- Checkout completion emerged as a major area for conversion improvement.

### Product Category Performance

- Smartphones recorded the highest overall category conversion in both months.
- Smartphone conversion increased from **5.98% in October to 6.70% in November**.
- Headphones, televisions, washing machines, and vacuum cleaners also showed improved conversion in November.
- A substantial number of sessions belonged to the Unknown category, highlighting a product classification and data-quality issue.

### Time-Based Performance

- October's highest hourly conversion was **4.02% at 9 AM**.
- November's highest hourly conversion was **5.92% at 10 AM and 11 AM**.
- Sunday recorded the highest weekday conversion in November at **8.52%**.
- November Friday showed strong view-to-cart conversion but comparatively weak cart-to-purchase conversion.

### Actionable Recommendations

- Simplify the checkout process and reduce unnecessary steps.
- Review payment failures, shipping costs, and checkout-related issues.
- Introduce abandoned-cart reminders to encourage purchase completion.
- Improve product descriptions, images, pricing information, and customer reviews.
- Focus on high-performing categories such as smartphones and related electronics.
- Test promotional campaigns during stronger conversion periods.
- Improve product-category classification and capture marketing source and campaign information for future analysis.

## 7. Power BI Dashboard

An interactive Power BI dashboard was developed to monitor and compare e-commerce funnel performance across October and November 2019.

**Dashboard visualizations include:**

- Monthly overall conversion rate.
- Monthly session funnel.
- Daily overall conversion trends.
- Category-wise overall conversion comparison.
- Category-wise browsing sessions.
- Hourly conversion rate comparison.
- Weekday conversion rate comparison.
- Cart-to-purchase conversion performance.

The dashboard helps stakeholders identify conversion trends, understand customer drop-offs, compare product categories, and recognize opportunities for improving the purchasing journey.

**Dashboard File:** `Marketing_Funnel_Analysis.pbix`

## 8. Conclusion

This project provided insights into e-commerce customer behavior by analyzing the progression from product browsing to cart additions and completed purchases.

Although overall conversion improved in November, the decline in cart-to-purchase conversion highlighted the importance of improving the checkout experience.

The analysis also identified strong-performing product categories, time-based conversion patterns, and data-quality issues that could affect business decisions.

The findings and recommendations provide a foundation for improving checkout completion, optimizing product-category performance, and strengthening future marketing funnel measurement.

**Note:** The dataset does not contain marketing channel or campaign identifiers. Therefore, channel-wise and campaign-wise conversion analysis was outside the scope of this project.
## 👩‍💻 Author

**Usha K**
