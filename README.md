# UrbanTransit: 2024 Data Insights & Strategic Report

**Prepared for:** The Operations Team, UrbanTransit
**Objective:** To analyze 2024 ridership, delay, and ticket sales data to uncover operational trends and guide strategic decision-making.

---

## 1. Summary of Key Trends

After a comprehensive analysis of the daily operations data for the entire 2024 calendar year, three major trends have emerged regarding passenger behavior and system usage:

*   **Consistent Daily Demand with a Tuesday Peak:** Ridership remains remarkably stable throughout the entire week. There are no drastic drops in passengers on any given day. While Tuesday sees the highest number of passengers, the weekends (Saturday and Sunday) are nearly just as busy. This indicates that the system is heavily relied upon for both daily commutes and weekend travel, rather than just standard Monday-to-Friday work traffic.
*   **A Massive Spring Surge and Autumn Slump:** There is a massive shift in ridership depending on the time of year. Passenger volume explodes during the Spring months (March, April, and May), with April being our busiest month of the entire year. Conversely, ridership falls drastically in the late Summer and Autumn, hitting its absolute lowest point in October.
*   **Resilient Revenue:** We looked closely to see if days with longer delays caused a drop in ticket sales, and the data shows absolutely no connection. Even when trains or buses run late, passengers continue to buy the exact same amount of tickets. 

## 2. Notable Anomalies

**The "Captive" Rider Phenomenon:** 
In most customer service or retail industries, an increase in wait times or service delays directly and immediately correlates with a drop in daily revenue. However, the UrbanTransit data presents a significant anomaly: the mathematical correlation between average delay minutes and daily ticket sales is virtually zero (-0.06). 

This is highly anomalous for service industries and indicates that UrbanTransit operates with a "captive" rider base. Passengers have no alternative options and must rely heavily on our transit system to get around; they will continue to pay for the service even on days when the system is severely behind schedule.

## 3. Actionable Recommendations

Based on the data insights, the Operations Team should implement the following strategies:

1.  **Schedule Major Maintenance for October:** Since September and October are the lowest-performing months by a significant margin, all major fleet maintenance, track repairs, and system upgrades should be scheduled during this Autumn window to minimize passenger disruption.
2.  **Scale Up Staffing for the Spring Surge:** Prepare for heavy system crowding starting in March. The operations team should increase active vehicles, station staff, and security during the peak months of March, April, and May to handle the massive influx of riders.
3.  **Prioritize System Capacity Over Minor Speed Upgrades:** Because daily delays do not negatively impact ticket revenue, the budget should not be exhausted on trying to shave minor minutes off delay times. Instead, capital should be reallocated toward increasing the physical capacity of the trains and buses to comfortably handle the massive weekend and Spring passenger loads.

---
---

## Appendix A: Prompt History

The following prompts were used in sequence to guide the AI Data Analyst in extracting the insights found in this report:

1.  **Understanding Data:** *"Act as an expert data analyst. I have provided a dataset called `Urban Transit Ridership Data 2024(in).csv`. Analyze the headers and structure of this CSV, and give me a brief summary of what this dataset tracks."*
2.  **Finding Patterns:** *"Using the provided CSV, calculate the average daily ridership for each day of the week to identify the peak ridership day. Then, calculate the average ridership for each month and list the 3 highest and 3 lowest performing months to identify seasonality."*
3.  **Finding Correlations:** *"Is there a correlation between the 'Avg_Delay_Minutes' column and the 'Ticket_Sales' column? Please calculate the correlation and explain in simple terms whether delays are significantly affecting ticket sales."*
4.  **Drafting Insights:** *"Based on the findings from the peak days, seasonality, and delay correlation, draft three key insights. Write these insights in plain English for a non-technical operations manager, avoiding any mathematical jargon."*

## Appendix B: Lab Reflection

**What was the biggest challenge in using AI for data analysis?**
The biggest challenge was moving beyond generic summaries and forcing the AI to provide concrete, mathematically accurate insights. Initially, the AI might just describe what the data *looks like*, but it takes precise prompting to make it calculate actual averages and identify hidden correlations.

**How did you ensure the AI's insights were accurate and not hallucinations?**
To ensure absolute accuracy, I had the AI write and run a localized Python script to parse the CSV file mathematically, rather than relying on its base language model to "guess" the numbers. By executing code against the raw data, the averages (e.g., peak days, seasonal highs/lows) and the correlation coefficient (-0.06) were hard facts, effectively eliminating the risk of hallucinations.

**How did your prompts evolve during this lab?**
My prompts evolved from being open-ended and broad to highly specific and chained. Instead of asking "What does this data say?", I learned to explicitly instruct the AI on exactly what to calculate (e.g., averages by month, correlations) and what tone to use (e.g., plain English for a non-technical manager) to shape the final output into a usable report.
