# student-performance-sql-analysis
# Student Performance Analysis – Data Analysis (SQL, MySQL)

## Project Overview
This project analyses student performance data to understand overall academic outcomes, identify performance patterns, and compare results across different student groups. SQL was used to perform descriptive and comparative analysis across math, reading, and writing scores, supporting structured investigation of performance trends.

---

## Business Problem
Student performance data is often reviewed at an aggregate level, making it difficult to understand how outcomes vary across different student groups or preparation factors. Without structured analysis, stakeholders lack visibility into performance differences and potential areas requiring targeted academic support.

---

## Objective
To use SQL to support structured analysis by:
- Establishing baseline academic performance metrics  
- Comparing performance across demographic and preparation-related factors  
- Identifying high- and low-performing students  
- Analysing the distribution of total student scores  

---

## Dataset
The dataset contains **1,000+ student records**, including:
- Math, reading, and writing scores  
- Gender  
- Parental level of education  
- Lunch type  
- Race/ethnicity  
- Test preparation course status  

---

## Tools & Technologies
- SQL (MySQL)  
- Relational database concepts  
- Views and subqueries  

---

## Analysis Performed
- Explored the dataset structure and score ranges  
- Calculated average math, reading, and writing scores to establish baseline performance  
- Compared average performance across gender, parental education level, lunch type, race/ethnicity, and test preparation status  
- Created a reusable SQL view to derive total student scores  
- Analysed performance distribution using total score ranges  
- Identified high-performing and low-performing students using score thresholds and ranking  

---

## Core Metrics
- Average math score  
- Average reading score  
- Average writing score  
- Total combined score  
- Performance distribution by score range  

---

## Exploratory Analysis Approach
The analysis followed a structured, question-driven approach:
- Establish overall performance baselines  
- Compare group-level differences  
- Examine preparation-related performance differences  
- Review score distribution to identify performance concentration and extremes  

---

## Exploratory Questions
- What does overall student performance look like across subjects?
- How does performance differ by gender and parental education level?
- Are there noticeable performance differences linked to lunch type or test preparation?
- How many students achieve high performance across all subjects?
- How are students distributed based on total combined scores?

---

### Baseline View
Student performance is reviewed using overall averages, providing a high-level understanding of academic outcomes but limited visibility into group-level differences.

### Comparative View
Grouped SQL analysis enables comparison across demographic and preparation-related factors, supporting deeper insight into performance variation and outcome patterns.

---

## Key Findings
- Average performance varies across math, reading, and writing subjects  
- Measurable differences exist in average scores across demographic and socio-economic factors  
- Students who completed a test preparation course achieved higher average total scores  
- High performance across all three subjects is relatively uncommon  
- Most students fall within mid-range total score values, with fewer students at performance extremes  

---

## How the Analysis Is Used
- Establish baseline academic performance metrics  
- Compare outcomes across student groups  
- Support discussion around preparation programs and resource allocation  
- Identify performance patterns requiring further investigation  

---

## Skills Demonstrated
- Descriptive and comparative data analysis  
- Structured SQL querying and aggregation  
- Metric creation and reuse using views  
- Analytical problem framing  
- Translating data results into clear insights  

---

## Conclusion
This project demonstrates how SQL can be used to perform structured data analysis, enabling clear comparison of performance outcomes and deeper understanding of factors associated with academic results.
