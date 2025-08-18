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



<img width="558" height="388" alt="TASK,,,5" src="https://github.com/user-attachments/assets/e2655cde-e05d-4080-914b-d9102ffc3700" />
<img width="1031" height="402" alt="TASK,5" src="https://github.com/user-attachments/assets/c4c3c42a-cd47-4eba-bce5-79998c092438" />
<img width="1023" height="473" alt="TASK 5" src="https://github.com/user-attachments/assets/2525ed05-41cc-4a99-9542-d8fecbd8f0b2" />
<img width="868" height="460" alt="TASK 5" src="https://github.com/user-attachments/assets/ba345d5d-278b-4c8c-956c-c142f33364cf" />
<img width="859" height="397" alt="TASK5" src="https://github.com/user-attachments/assets/d8aea45e-c069-438e-9a32-6a2b36a7311a" />

