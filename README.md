# Layoffs Exploratory Data Analysis (EDA) with MySQL
![MySQL Logo](https://img.shields.io/badge/MySQL-4471C4?style=for-the-badge&logo=mysql&logoColor=white) 
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=sql&logoColor=white)

This project showcases **advanced SQL techniques** for in-depth Exploratory Data Analysis (EDA) on a pre-cleaned global layoffs dataset. It demonstrates essential skills for deriving key business insights, including analyzing cumulative trends, ranking company performance, and identifying industry-specific impacts, all executed within MySQL.

**Inspired by:** [Alex The Analyst's YouTube Tutorial (EDA Project)](https://www.youtube.com/watch?v=QYd-RtK58VQ). I followed the steps to practice and applied them hands-on.

## Project Overview

  - **Dataset:** `cleaned_layoffs.csv` — The refined dataset from the cleaning project (1,995 rows), covering global layoffs from March 2020 to March 2023. Source: Public dataset from the tutorial.

  - **Tools Used:** MySQL Workbench (or any MySQL client)

  - **Skills Demonstrated:**

      - Advanced SQL querying and data aggregation
      - Using **Common Table Expressions (CTEs)** for complex, multi-step queries
      - Implementing **Window Functions** for cumulative analysis (`SUM() OVER`)
      - Ranking companies/industries yearly using `DENSE_RANK()`
      - Time-series trend analysis (monthly/yearly progression)
      - Deriving key business insights from complex data structures

  - **Why this project?** EDA is the vital next step after cleaning, transforming raw, prepared data into actionable insights and strategic conclusions using powerful SQL features.

## Step-by-Step Process (As in `EDA.sql`)

1.  **Max/Min Values & Basic Aggregation:** Identify extreme values (e.g., max layoffs, 100% layoff rate) and group data by company and industry.

    ```sql
    -- Example: Find max total layoffs
    SELECT MAX(total_laid_off) FROM layoffs_staging2;
    ```

2.  **Date Range Analysis:** Determine the full temporal scope of the data.

    ```sql
    -- Example: Find min and max date
    SELECT MIN(`date`), MAX(`date`) FROM layoffs_staging2;
    ```

3.  **Geographic & Sectoral Grouping:** Aggregate total layoffs by Country, Industry, and Company Funding Stage.

    ```sql
    -- Example: Total layoffs by country
    SELECT country, SUM(total_laid_off) FROM layoffs_staging2 GROUP BY country ORDER BY 2 DESC;
    ```

4.  **Monthly Rolling Total:** Calculate the cumulative sum of layoffs over time using a Window Function.

    ```sql
    -- Example: Monthly rolling sum of layoffs
    SELECT month, total_off, SUM(total_off) OVER (ORDER BY month) AS rolling_total
    FROM (SELECT SUBSTRING(...) AS month, SUM(...) AS total_off ...) subquery;
    ```

5.  **Yearly Ranking (Advanced):** Use multiple CTEs and the `DENSE_RANK()` function to find the top 5 companies with the most layoffs in *each year* (2020, 2021, 2022, 2023).

    ```sql
    -- Example: DENSE_RANK() query to partition by year
    WITH Company_Year AS ( ... ),
    Company_Year_Rank AS (
        SELECT *, DENSE_RANK() OVER (PARTITION BY years ORDER BY total_laid_off DESC) AS ranking
        FROM Company_Year
    )
    SELECT * FROM Company_Year_Rank WHERE ranking <= 5;
    ```

> Full queries are in `EDA.sql`.

## Results and Insights

  * **Cumulative Layoffs:** The rolling sum analysis revealed a cumulative total of approximately **383,000** layoffs recorded globally in the dataset's scope.
  * **Trend Acceleration:** 2022 and the first quarter of 2023 showed a massive acceleration in layoff volumes compared to 2020 and 2021.
  * **Yearly Top Performers:** The `DENSE_RANK()` analysis successfully identified the single company (or tie) with the highest layoff count in each year, showing shifts among tech giants and large corporations.
  * **Sectoral Impact:** The **Consumer** and **Retail** industries were the most severely affected by total layoffs.

**Lessons Learned:** The crucial importance of mastering CTEs and Window Functions in SQL to perform complex, multi-dimensional business analysis (like rolling totals and partitioned rankings) efficiently within the database.

## How to Run This Project

1.  Ensure the prerequisite Data Cleaning project has been completed and you have the final cleaned table `layoffs_staging2`
2.  Download the `EDA.sql` script.
3.  Execute the SQL script sequentially against your MySQL database.
4.  Examine the final query results to view the derived insights.

## Future Improvements

  * Integrate data visualization tools (e.g., Power BI) to present the rolling totals and ranking results dynamically.
  * Cross-reference with economic indicators (GDP, interest rates) to strengthen causal links for the layoff trends.

## Contact

  * [LinkedIn](https://www.linkedin.com/in/bilal-jabasini) | Email: bilal.jabasini@gmail.com

Feel free to fork and contribute\!