<img width="2353" height="1002" alt="Global CO2 Emission" src="https://github.com/user-attachments/assets/0df778d7-7326-477e-b60c-4864954007ab" />


Introduction


As the world intensifies its push toward sustainability and net-zero emissions, understanding the story behind carbon data has never been more critical.

For this project, I analyzed a global Carbon (IV) oxide (CO₂) emissions dataset spanning from 1950 to 2024, sourced from Kaggle. The objective was to uncover patterns and trends in CO₂ emissions and consumption across countries worldwide.

The analysis focuses on understanding how different countries emit and consume CO₂ over time, as well as gaining deeper insight into their contributions to total global emissions. The insights derived from this study can support stakeholders — such as governments and environmental protection agencies — in making informed, data-driven decisions. Ultimately, these insights can contribute toward achieving net-zero emission goals and promoting environmental sustainability.

All analyses for this project were conducted using Microsoft Excel, leveraging tools such as Pivot Tables and interactive dashboards to explore the dataset and present key findings in a clear, structured, and actionable format.

Story of the Data


The dataset used for this analysis was sourced from Kaggle and contains information on CO₂ emissions across countries worldwide from 1950 to 2024.

It provides detailed insights into the total amount of CO₂ emitted by each country over time, as well as the contributions from key sources such as oil, gas, coal, and cement. The dataset comprises 14,925 rows and 10 columns. Each row represents the CO₂ emission and consumption data for a specific country in a given year, while the columns include country, year, ISO code, total CO₂ emissions, CO₂ per capita, CO₂ emissions from coal, oil, gas, and cement, as well as CO₂ consumption.

These variables are essential for understanding how individual countries have contributed to global CO₂ emissions over time and for identifying trends in emission sources and consumption patterns.

During the data cleaning process, missing values were identified for several countries. Additionally, some countries lacked consumption data for certain years. This may indicate either the absence of recorded data for those periods or inconsistencies in data collection.

Data Splitting and Preprocessing


After sourcing the dataset from Kaggle, a thorough data cleaning process was conducted to ensure accuracy and consistency. This involved checking for formatting issues, duplicate records, missing values, and other potential errors.

Although no duplicate records were found, missing values were identified for some countries. Further investigation revealed that these gaps were due to the absence of recorded emission and consumption data for those countries during the specified time periods, rather than errors in the dataset.

Following the cleaning process, the variables were categorized into independent and dependent groups. The independent variables included country, year, and ISO code, while the dependent variables consisted of total CO₂ emissions, CO₂ per capita, CO₂ emissions from coal, gas, cement, and oil, as well as CO₂ consumption. Analyzing the relationships between these variables enabled the extraction of meaningful insights to support data-driven recommendations.

This dataset falls within the environmental and sustainability sector and provides valuable insights into emission management. Key stakeholders who would benefit from this analysis include government organizations, environmental agencies, ESG-focused institutions, and energy professionals.

The significance of this analysis lies in its ability to support strategic decision-making. By understanding CO₂ emission and consumption patterns, organizations can develop policies aimed at reducing carbon footprints. It also enables government bodies to design informed regulatory measures and incentives to encourage emission reductions. Furthermore, the analysis supports forecasting future emission trends, allowing for proactive planning and sustainability initiatives

Pre analysis


Before beginning the analysis, I outlined a set of key questions to guide the process and ensure that the insights generated aligned with the overall objective. These questions included:

· Which country has the highest CO₂ emissions?

· What are the top 10 countries with the highest emissions?

· Which year recorded the highest level of emissions?

· How have CO₂ emissions increased or decreased over time?

· Which country has the highest CO₂ consumption?

· How has CO₂ consumption changed over the years?

· What are the top 10 countries with the highest consumption levels?

Answering these questions provided a structured approach to achieving the objectives of the analysis and uncovering meaningful insights.

Following this, the dataset was converted into a standard Excel table to improve data organization and usability. Pivot Tables were then created for each of the key questions, enabling the analysis of relationships between independent and dependent variables. This approach allowed for a more focused and efficient exploration of the data, ensuring that the analysis was both systematic and effective.

In Analysis


I then proceeded with the core analysis by creating a range of charts to address the key questions outlined earlier. Through the visualization of relationships between variables, I was able to identify patterns and trends within the dataset..

During the analysis, the following observations were made:

· Global CO₂ emissions showed a consistent upward trajectory, increasing from 5,791.94 in 1950 to 37,392.99 in 2024.

<img width="1309" height="736" alt="Emission trend" src="https://github.com/user-attachments/assets/f9f2565d-f4d3-4706-a6a4-3764f27ecda4" />


· CO₂ consumption increased steadily from 21,517.04 in 1990 to 35,928.98 in 2023, with no available data for 2024. Additionally, consumption records begin only from 1990, indicating limited historical coverage.

<img width="1309" height="698" alt="Consumption trend" src="https://github.com/user-attachments/assets/3ed7808c-b43c-4bdc-b1b5-b97c330f1b27" />


· Coal is the largest contributor of CO₂ (655,608.97) followed by Oil (565,029.71), Gas ranks third (272,059.34) and Cement contributes the least (48,684.36).

<img width="1401" height="820" alt="Emission contriibutors" src="https://github.com/user-attachments/assets/90f2cb2f-4172-4f9f-9c40-f72b4712d3a4" />


· The United States ranked as the highest emitter (345,245.07), followed by China (282,894.72).

<img width="1169" height="701" alt="Top 10 emitters" src="https://github.com/user-attachments/assets/306e60b2-c2a8-4087-acd1-f3d2c64a1dd9" />


· China recorded the highest CO₂ consumption (202,553.62), followed by the United States (195,705.35).

<img width="1039" height="691" alt="Top 10 consumers" src="https://github.com/user-attachments/assets/84a11d97-1e36-4e81-999a-cd95945f8790" />


From these observations, I was able to make the following insights and its implication for stakeholders,

· The sustained growth in CO₂ emission indicates a long-term expansion in industrialization, energy demand, and fossil fuel dependency.

Implication for Stakeholders: Emissions are not stabilizing, suggesting current global mitigation efforts may be insufficient. There is a growing need for scalable decarbonization strategies and cleaner energy transitions.

· The upward trend in CO₂ consumption mirrored emission growth, reinforcing the link between consumption patterns and emission output.

Implication for Stakeholders: Rising consumption suggests increasing reliance on carbon-intensive activities globally.

· Coal and oil dominated global emissions, indicating that traditional fossil fuels remain the primary drivers of CO₂ output.

Implication for Stakeholders: Transition efforts should prioritize reducing coal dependency, as it has the highest impact. Energy policies targeting coal and oil could yield the most significant emission reductions. Cement, while lower, still represents an industrial emission opportunity for innovation.

· A small number of countries contributed a disproportionately large share of global emissions.

Implication for Stakeholders: Global emission reduction efforts will largely depend on policy actions in top-emitting countries. International agreements and collaborations should prioritize these key contributors for maximum impact.

· China’s position as the top consumer reflects its high industrial activity and energy demand, while the U.S. maintains a strong consumption footprint.

Implication for Stakeholders: Consumption patterns highlight where energy demand is most concentrated globally. Strategies such as energy efficiency, renewable adoption, and industrial optimization should focus on these high-consumption regions.

Post Analysis and Recommendation


Following this, I consolidated the individual charts into a comprehensive and interactive dashboard, highlighting key performance indicators and incorporating slicers for enhanced data exploration.

To better understand emission and consumption patterns across each year, I utilized the slicers to filter the data dynamically. This allowed for a more detailed, year-by-year analysis of trends and variations.

Below are the key insights and recommendations derived from the analysis:

1. Long-Term Emissions Growth

CO₂ emissions increased steadily from 1950 to 2024 which reflects a persistent global dependence on carbon-intensive energy sources, driven by industrialization and population growth.

Recommended Actions:

· Accelerate investment in renewable energy (solar, wind, green hydrogen).

· Support carbon pricing and emission regulation policies to curb long-term growth.

2. Rising CO₂ Consumption (Post-1990)

CO₂ consumption data began in 1990 and shows a steady upward trend. This increase suggests that global economic and industrial activities remain heavily reliant on carbon-based systems.
Also, the absence of pre-1990 data limits full historical comparison

Recommended Actions:

· Promote energy efficiency initiatives across industries.

· Improve data collection and reporting frameworks for more accurate long-term analysis.

3. Misconception Around “Consumption Balancing Emissions”

China and the United States lead in both CO₂ emissions and consumption. Rather than “balancing emissions,” high consumption actually drives higher emissions, since both are closely linked to energy use and industrial output. These countries are not offsetting emissions, they are key contributors due to scale of activity.

Recommended Actions:

· Focus global climate strategies on high-impact countries.

· Encourage clean energy transition and industrial decarbonization in these regions.

4. Dominance of China and the United States

China and the United States consistently rank as the top contributors in both emissions and consumption which shows that Global CO₂ trends are heavily influenced by a small number of major economies.

Recommended Actions:

· Strengthen international climate agreements targeting top emitters.

· Encourage technology transfer and collaboration between developed and developing nations.

5. Diverging Emission Trends (U.S. vs China)

China shows a steady increase in emissions over time. The United States shows an increase followed by a decline starting around 2008. China’s trend reflects rapid industrial growth and energy demand. The U.S. decline post-2008 suggests policy intervention, energy transition (e.g., shift from coal to gas/renewables), and efficiency improvements.

Recommended Actions:

· Use the U.S. trend as a case study for emission reduction strategies.

· Support emerging economies in adopting cleaner growth pathways early.

6. Coal Emissions Trend in the United States

Coal emissions in the U.S. increased initially, then declined significantly after 2008. This indicates a successful reduction in coal dependency, likely due to either a shift to natural gas and renewables, Environmental regulations or Technological advancements

Recommended Actions:

· Replicate coal reduction strategies in other high coal-dependent countries.

· Invest in alternative energy infrastructure to replace coal.

7. 2024 Consumption Data Anomaly

A sharp decline in CO₂ consumption is observed in 2024.This is most likely due to incomplete or missing data, rather than an actual drop in global consumption

Recommended Actions:

· Treat 2024 data with caution in reporting and decision-making.

· Clearly flag data limitations in presentations to avoid misleading conclusions.

· Exclude or annotate 2024 in trend-based forecasting models.

Conclusion


· Global CO₂ emissions continue to rise consistently, indicating insufficient mitigation.

· Emissions and consumption are closely linked and driven by industrial activity.

· China and the United States dominate global CO₂ impact.

· The U.S. demonstrates that emission reduction is achievable with the right policies.

· Coal remains a critical target for reducing global emissions.

· Data gaps (especially 2024) must be carefully managed to ensure accurate insights

References & Appendices


· Dataset: Kaggle Global CO2 emission Trend 1950–2024

· Tools: Microsoft Excel (Pivot Tables, Dashboards)
