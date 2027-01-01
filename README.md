# ABC Company – Employee Data Analysis

## Project Overview

This project focuses on analyzing employee data from ABC Company using Python, Pandas, NumPy, Matplotlib, and Seaborn.

The dataset contains **458 records and 9 columns**, providing information about employees, including their teams, positions, age, height, and salary.

The main objective is to clean and preprocess the dataset, perform exploratory data analysis (EDA), identify meaningful patterns, and present the findings through graphical visualizations.

The analysis explores workforce distribution, age demographics, salary expenditure, and the relationship between age and salary.

## Dataset Description

- **Dataset:** ABC Company Employee Dataset
- **Total Records:** 458
- **Total Columns:** 9
- **Data Format:** CSV
- **Tools:** Python, Google Colab

The dataset includes information such as:
- Employee Name
- Team
- Position
- Age
- Height
- Weight
- College
- Salary
- Other employee-related details

## 1. Data Preprocessing

Data preprocessing was performed to improve data consistency and prepare the dataset for analysis.

The following steps were considered:

- **Data Loading:** Imported the dataset into Google Colab using Pandas.
- **Height Correction:** Replaced the existing values in the Height column with randomly generated integer values between 150 and 180.
- **Data Validation:** Checked the dataset structure, data types, missing values, and duplicate records.
- **Data Consistency:** Verified that the corrected height values fell within the specified range.

## 2. Exploratory Data Analysis (EDA)

The following analysis tasks were performed to understand employee distribution and salary patterns.

### A. Employee Distribution Across Teams

Analyzed the number of employees in each team and calculated their percentage contribution to the total workforce.

**Key Findings:**
- Out of 30 teams, 23 teams have exactly 15 employees each.
- New Orleans Pelicans has the highest representation with 19 employees.
- Memphis Grizzlies follows with 18 employees.
- Orlando Magic and Minnesota Timberwolves have the lowest representation, with 14 employees each.

### B. Employee Distribution Across Positions

Analyzed the distribution of employees across different positions.

**Key Findings:**
- Shooting Guard (SG) has the highest representation at 22.27%.
- Power Forward (PF) accounts for 21.83%.
- Point Guard (PG) represents 20.09%.
- Small Forward (SF) accounts for 18.56%.
- Center (C) has the lowest representation at 17.25%.

The distribution is relatively balanced across all five positions.

### C. Predominant Age Group

Categorized employees into four age groups to identify the most common age category.

**Key Findings:**

| Age Group | Employee Count | Percentage |
|---|---:|---:|
| 19–24 | 154 | 33.6% |
| 25–30 | 213 | 46.5% |
| 31–35 | 68 | 14.8% |
| 36–40 | 23 | 5.0% |

- The 25–30 age group has the highest representation.
- Approximately 80% of employees are between 19 and 30 years old.
- Employees aged 36–40 have the lowest representation.

### D. Salary Expenditure Analysis

Analyzed total salary expenditure by combining Team and Position.

**Key Findings:**
- Identified the team-position combinations with the highest salary expenditure.
- Compared salary allocation across different teams and positions.
- Examined variations in salary expenditure to understand compensation distribution.

### E. Correlation Between Age and Salary

Investigated the relationship between employee age and salary using Pearson's correlation coefficient.

**Correlation Coefficient: 0.2140**

**Key Findings:**
- There is a weak positive correlation between age and salary.
- Salary tends to increase slightly with age.
- Considerable salary differences exist among employees of similar ages.
- Age alone is not a strong indicator of salary differences.

## 3. Data Visualization

Visualizations were used to communicate the findings and make comparisons easier.

The following graphical representations were used:

| Analysis | Visualization |
|---|---|
| Employee distribution across teams | Bar Chart / Pie Chart |
| Employee distribution across positions | Bar Chart |
| Age group distribution | Count Plot |
| Salary expenditure by team and position | Bar Chart |
| Age and salary correlation | Scatter Plot |
| Age and salary trend | Regression Plot |
| Salary expenditure comparison | Treemap / Heatmap |

## 4. Business Insights and Recommendations

Based on the analysis, the following insights were identified:

1. **Team Distribution:** Most teams maintain a consistent workforce of 15 employees, indicating a relatively balanced team structure.

2. **Position Distribution:** Shooting Guards and Power Forwards have slightly higher representation, while Centers have the lowest representation.

3. **Age Demographics:** The workforce is predominantly concentrated in the 25–30 age group, highlighting the strong representation of younger employees.

4. **Salary Allocation:** Salary expenditure varies across team-position combinations, providing an opportunity to review compensation distribution.

5. **Age and Salary Relationship:** The weak positive correlation of 0.214 suggests that age has only a limited linear relationship with salary.

### Recommendations

- Maintain balanced employee distribution across teams.
- Review position-wise resource allocation.
- Focus on developing young talent while maintaining experienced players.
- Evaluate salary structures across teams and positions.
- Consider additional factors such as experience, position, and performance when evaluating compensation.

## 5. Tools and Technologies

- **Python:** Primary programming language.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical operations and random value generation.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Google Colab:** Development and execution environment.
- **Microsoft Excel:** Data exploration and Pivot Table analysis.

## 6. Conclusion

This project provided an opportunity to apply data preprocessing, exploratory data analysis, statistical analysis, and data visualization techniques to a real-world-style employee dataset.

The analysis helped identify workforce distribution patterns, predominant age groups, salary expenditure differences, and the relationship between age and salary.

Overall, the project demonstrates how Python-based data analysis can transform raw employee information into meaningful insights that support better workforce planning and decision-making.

## 7. Future Improvements

- Perform deeper analysis of salary distribution across teams and positions.
- Investigate the relationship between experience and salary, if experience data becomes available.
- Explore additional statistical techniques to identify salary patterns.
- Develop an interactive dashboard using Power BI.

---

**Project Status:** Completed – Data Preprocessing and Exploratory Data Analysis

**Author:** [Your Name]
