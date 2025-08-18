# PRODIGY_DS_5
This Project analyzes the US traffic accident dataset to identify patters related to road conditions, weather, visualizes accident hotpots and factors.

Traffic Accident Data Analysis (Task-05)

📌 Project Overview

This project analyzes US traffic accident data to identify patterns related to:

Road conditions

Weather impact

Time of day & weekday trends

Accident hotspots & severity


Dataset Source: US Accidents (Kaggle)


---

📂 Dataset

File used: US_Accidents_March23.csv

Rows used for analysis: 100,000 (for performance in Colab)

Selected Features:

ID, Severity, Start_Time, State, City

Weather_Condition, Visibility(mi), Wind_Speed(mph)

Precipitation(in), Temperature(F)




---

⚙ Steps Performed

1. Data Cleaning & Preprocessing

Loaded only necessary columns

Converted Start_Time to datetime format

Extracted Hour and Weekday for time analysis



2. Exploratory Data Analysis (EDA)

Accident distribution by hour of day

Accident frequency by day of week

Impact of weather conditions

Geographical hotspots by state

Severity level distribution



3. Visualization

Bar plots (time & weekday patterns)

Pie chart (severity distribution)

Count plot (weather impact)

Top 10 accident-prone states





---

📊 Key Insights

Peak accident times: Rush hours (7–9 AM, 4–7 PM)

More accidents on weekdays than weekends

Bad weather (rain, fog, snow) → higher severity

California, Texas, Florida, and North Carolina have the most accidents

Majority of accidents: Severity Level 2 (moderate)



---

🚀 Tech Stack

Python

Pandas, NumPy – Data handling

Matplotlib, Seaborn – Visualizations

Google Colab – Execution environment



---

📌 Conclusion

Accidents are influenced by time, weather, and geography.
Preventive measures such as traffic control during rush hours, better infrastructure in accident-prone states, and awareness campaigns during bad weather can help reduce accident rates.
