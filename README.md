# HR-Analysis
HR Analysis | Using Excel, Power Query, Pivot Table &amp; Excel Dashboards

# Project Overview:
​This project presents an end-to-end HR Analytics solution developed using Microsoft Excel, Power Query, Pivot Tables and Interactive Dashboards.
​The objective of the project is to transform raw employee records into meaningful insights that support workforce planning, employee performance evaluation, compensation analysis and retirement risk assessment.
​The dataset contains employee information across multiple departments and company branches, including demographic information, salaries, performance ratings, educational background and employment history.

# Tools:
​- Microsoft Excel
​- Power Query
​- Pivot Tables
​- Pivot Charts
​- Slicers
​- Data Cleaning & Transformation
​- Dashboard Design & Data Visualization

# Data Preparation & Transformation:
​# Data Consolidation
​The project started with multiple departmental datasets representing different business functions.

​# Using Power Query:
​- Imported all departmental datasets.
​- Appended the tables into a single employee master dataset.
​- Standardized column names and formats.
​- Cleaned and transformed the data for analysis.
​- Converted performance score columns into Decimal Number format.

# Custom Feature Transformations
​Inside Power Query, the analytical capabilities of the dataset were expanded by creating 4 custom calculated and conditional columns:
​- Job Performance (2019 - 2020): Aggregated and normalized multi-year tracking metrics to calculate the performance trajectories for each employee.
​- Age: Created a continuous numerical field calculating the exact current age of each employee based on their birth date records.
​- Years of Experience: Formulated a tenure metric calculating total professional years spent in the workforce relative to their hiring date.
​- Employee Status (Active & Retired): Built a conditional logic evaluation column classifying individuals into dynamic operational categories based on age thresholds and retirement eligibility.

# Data Analysis
​The transformed dataset was analyzed using Pivot Tables to evaluate like:
​- Employee distribution across branches.
​- Employee distribution across departments.
- ​Salary structure analysis.
​- Employee performance analysis.
​- Age demographics.
​- Experience distribution.
​- Education level analysis.
​- Active vs Retired employee distribution.

# Dashboards & Insights:

# Dashboard 1: Employee & Performance Analysis
(KPIs) :
​- Total Employees: 100 Employees.
​- Average Performance (2019): Stable baseline ratings maintained across hubs.
​- Average Performance (2020): Consistent performance trends reflecting multi-year operational balance.

​Visualizations:
​- Employee Distribution by Branch
​- Employee Distribution by Department
​- Performance Comparison (2019 vs 2020)
​- Education Level Distribution

​Key Insights:
​- Workforce Concentration: Alexandria hosts the largest share of the workforce with 46 employees, Cairo follows with 36, while Tanta represents the smallest regional hub with 18 employees.
​- Stable Employee Performance: The average performance comparison between target and actual ratings for 2019 and 2020 displays highly consistent trends across all regional locations.
​- Educational Diversity: Regional charts indicate that job distribution and educational levels closely mirror the overall headcount hierarchy of the branches, showing a balanced mix of Bachelor's degrees and Technical Diplomas.

Dashboard: <img width="1508" height="679" alt="Screenshot 2026-06-10 194655" src="https://github.com/user-attachments/assets/3bcf7c66-e7b8-4c33-8836-b9502b089aca" />


# Dashboard 2: Compensation & Payroll Analysis
​(KPIs) :
​- Total Payroll Spend: 1,317,162.
​- Average Salary: 13,171.62.
​- Maximum Salary: 35,000.
​- Minimum Salary: 1,428.
​
Visualizations:
​- Total Payroll by Branch
​- Salary Distribution by Department
​- Top 10 Highest Paid Employees
​- Average Salary by Education Level
​
Key Insights:
​- Alexandria Leads Payroll Spending: Alexandria consumes the highest share of the financial payroll budget, aligning directly with its dominant headcount volume.
​- Significant Salary Variation: A substantial wage dispersion delta exists between the minimum salary floor (1,428) and the maximum salary ceiling (35,000), which heavily skews the overall mathematical average.
​- Education and Compensation Relationship: Clear salary variations and premiums are observed when benchmarking departmental payroll lines against employee qualifications like Diplomas, Bachelor's, and Master's degrees.

Dashboard: <img width="1747" height="714" alt="Screenshot 2026-06-10 195236" src="https://github.com/user-attachments/assets/3b81f4e2-6042-43be-b1bf-e78c069f2662" />


# Dashboard 3: Demographics & Experience Analysis
​(KPIs) :
​-Average Employee Age: 50.53 Years.
​-Average Experience: 14 Years.
​
Visualizations:
​- Employee Age Distribution
​- Experience Distribution
​- Active vs Retired Employees
​- Top 10 Most Experienced Employees
​
Key Insights:
​Experienced & Mature Workforce: The high corporate average age of 50.53 years reveals a late-career employee concentration across the organization.
​Strong Organizational Knowledge: An average experience level of 14 years demonstrates excellent long-term employee retention and deep institutional knowledge.
​Retirement Planning Opportunity: The Active vs. Retired distribution highlights that the Sales department retains a high density of active senior staff nearing retirement compared to other segments, posing an immediate risk.
​Knowledge Transfer Importance: Alexandria and Cairo dominate the density charts for senior tenures across key functional tracks like HR, Sales, and Marketing, making them critical areas for legacy retention.

Dashboard : <img width="1587" height="681" alt="Screenshot 2026-06-10 195324" src="https://github.com/user-attachments/assets/cc659a03-5c3d-4b0c-a2f9-3b6fe7105bd7" />


# Final Recommendations :

​1. Workforce Sustainability & Succession Planning:
​- Knowledge Transfer Infrastructure: Given the senior average age of 50.53 years, HR should launch structural mentorship frameworks to transfer legacy skills from senior staff to incoming team members.
​- Mitigating Sales Retirement Risks: Because the Sales track shows an imminent retirement wave of active staff, targeted recruitment of junior Sales Representatives should begin immediately to avoid pipeline disruptions.
​- Generational Balancing: Partnering with educational institutions for internship frameworks will help inject early-career talent, gradually balancing the overall corporate age distribution.
​
2. Compensation Equity & Salary Structuring:
​- Minimum Wage Re-evaluation: The current minimum salary floor of 1,428 requires immediate market benchmarking to elevate baseline satisfaction and lower entry-level turnover.
​- Structural Grade Balancing: Managing the wide spread between the minimum and maximum wages through a standardized Job Grading system will help create clear internal equity across job levels.
​- Upskilling Compensation Policy: Utilizing the insights from the educational pay charts, clear incremental compensation rewards should be established for staff securing advanced professional degrees or certifications.
​
3. Regional Hub & Operational Optimization:
​- Tanta Branch Evaluation: Since Tanta represents only 18% of the workforce, an operational review should determine if the local market demands targeted hiring or if back-office tasks can be shared with Cairo or
Alexandria to reduce overhead costs.
​- Cost-Benefit Review for Alexandria: With Alexandria utilizing the largest percentage of payroll resources, continuous productivity reviews should verify that the branch’s revenue output matches its budget weight.
