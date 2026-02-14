📁 Dataset Overview

The dataset consists of television listings scraped from Flipkart and includes the following key attributes:

Product Name

Brand

Screen Size (inches)

Display Resolution

Selling Price

Original Price

Discount Percentage

Rating

Number of Ratings

Warranty Duration

This combination of categorical and numerical features makes the dataset ideal for exploratory data analysis (EDA).

🧹 Data Cleaning

Before analysis, the dataset was cleaned and prepared:

Checked for missing values

Removed duplicate entries

Converted price and discount columns to numeric format

Extracted screen size and warranty using Regular Expressions

Handled missing warranty values using mode imputation

Standardized data types for accurate analysis

These steps ensured that the analysis was accurate and reliable.

📊 Exploratory Data Analysis

⭐ 1. Price Distribution
The price distribution is positively skewed, showing that most TVs fall within the affordable to mid-range segment, with fewer premium models.

⭐ 2. Resolution Distribution
Ultra HD (4K) televisions dominate the dataset, accounting for more than 70% of listings, indicating strong consumer preference for high-resolution displays.

⭐ 3. Screen Size vs Price
A strong positive relationship exists between screen size and price, showing that larger televisions are positioned in the premium segment.

⭐ 4. Brand Popularity
Budget-friendly brands such as realme, Thomson, and Xiaomi generate higher customer engagement based on review counts.

⭐ 5. Correlation Analysis
The heatmap revealed:

Strong correlation between screen size and price

Strong correlation between original price and selling price

Weak relationship between warranty and pricing

🧠 Key Insights

Screen size is the primary driver of pricing.

4K televisions dominate the market.

Budget models receive higher customer engagement.

Warranty duration has minimal impact on pricing trends.

The market is price-sensitive with clear segmentation between budget and premium categories.

🛠️ Tools & Technologies

This project was completed using:

Python

Requests & BeautifulSoup (Web Scraping)

Pandas & NumPy (Data Manipulation)

Matplotlib & Seaborn (Data Visualization)

Regular Expressions (re) (Feature Extraction)

Jupyter Notebook

📌 Conclusion

This Flipkart TV Market Analysis project demonstrates how web scraping combined with exploratory data analysis can uncover meaningful insights about pricing strategy, product segmentation, and consumer behavior in the e-commerce industry.

The findings highlight the importance of screen size in pricing decisions and reveal strong engagement trends in the budget television segment.
