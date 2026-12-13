
<h1 align="center">Workforce Intelligence</h1>

<h3 align="center">
  Employee Attrition, Performance &amp; Compensation Analytics
</h3>

<p align="center">
  <strong>Turning Workforce Data into Actionable HR Insights</strong>
</p>

<p align="center">
  26 November – 13 December 2026
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python" />
  <img src="https://img.shields.io/badge/MySQL-Database-orange?logo=mysql" />
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi" />
  <img src="https://img.shields.io/badge/Excel-Analytics-green?logo=microsoftexcel" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

---

<h2>1. Project Overview</h2>

<p>
<strong>Workforce Intelligence</strong> is an HR analytics project designed to understand employee attrition, workforce demographics, compensation patterns, job satisfaction, employee performance, training and workplace experience.
</p>

<p>
The project uses data analysis and business intelligence tools to transform raw HR datasets into meaningful insights that support evidence-based workforce planning and HR decision-making.
</p>

<p>The project focuses on five major Power BI dashboard areas:</p>

<ol>
  <li>Workforce Overview</li>
  <li>Training &amp; Development</li>
  <li>Employee Demographics</li>
  <li>Department Analysis</li>
  <li>Workplace Analysis</li>
</ol>

<p>
These dashboards help HR stakeholders explore workforce composition, compare employee segments, identify patterns associated with attrition and investigate areas that may require attention.
</p>

<blockquote>
<strong>Analytical Note:</strong> This project identifies patterns and associations in the available datasets. These findings should not be interpreted as proof that a particular factor causes employee attrition.
</blockquote>

<h2>2. Business Problem</h2>

<p>
Employee retention, fair compensation and workforce satisfaction are essential for organisational growth. However, organisations often face challenges such as increasing employee attrition, salary disparities, declining job satisfaction and inconsistent workforce performance.
</p>

<p>
Without proper data analysis, HR teams may find it difficult to identify workforce segments with comparatively higher attrition, understand compensation structures, evaluate employee satisfaction and assess performance-related indicators.
</p>

<p>
This project addresses these challenges by analysing employee-level HR information and presenting meaningful findings through Python, MySQL, Excel and interactive Power BI dashboards.
</p>

<h3>Project Objectives</h3>

<ul>
  <li>Analyse employee demographics, departments and job roles.</li>
  <li>Measure overall employee attrition and compare it across employee segments.</li>
  <li>Evaluate salary distribution and compensation patterns.</li>
  <li>Analyse job satisfaction, environment satisfaction, relationship satisfaction and work-life balance.</li>
  <li>Evaluate employee performance, job involvement and training indicators.</li>
  <li>Identify employee groups with comparatively higher observed attrition.</li>
  <li>Develop interactive HR analytics dashboards.</li>
  <li>Provide actionable, data-supported recommendations to improve employee retention.</li>
</ul>

<h2>3. Dataset Information</h2>

<p>The project plan identifies two source datasets.</p>

<h3>Dataset 1: IBM HR Analytics – Employee Attrition</h3>

<table>
<tr><th>Attribute</th><th>Description</th></tr>
<tr><td>Dataset</td><td>IBM HR Analytics Employee Attrition</td></tr>
<tr><td>Records</td><td>1,470</td></tr>
<tr><td>Original Columns</td><td>35</td></tr>
<tr><td>Primary Focus</td><td>Employee-level HR information</td></tr>
<tr><td>Target Variable</td><td>Attrition</td></tr>
<tr><td>Analysis</td><td>Demographics, department, job role, income, satisfaction, performance, tenure and attrition</td></tr>
</table>

<p>
This is the primary dataset for employee attrition analysis because it contains the employee attrition outcome.
</p>

<h3>Dataset 2: HR Analytics – Job Change of Data Scientists</h3>

<table>
<tr><th>Attribute</th><th>Description</th></tr>
<tr><td>Dataset</td><td>HR Analytics – Job Change of Data Scientists</td></tr>
<tr><td>Records</td><td>2,129</td></tr>
<tr><td>Original Columns</td><td>13</td></tr>
<tr><td>Primary Focus</td><td>Candidate experience, education, training and company context</td></tr>
<tr><td>Target Variable</td><td>Not available in the uploaded test file</td></tr>
<tr><td>Analysis</td><td>Experience, education, training hours, company size and company type</td></tr>
</table>

<p>
The second dataset is used for supplementary descriptive analysis. Since the uploaded test file does not contain a target variable, it is not suitable for training or evaluating a job-change prediction model.
</p>

<h3>Dataset Integration and Limitations</h3>

<p>
The two datasets represent different populations and do not provide a verified shared employee-level identifier. Therefore, matching <code>EmployeeNumber</code> from the IBM HR dataset with <code>enrollee_id</code> from the job-change dataset must not automatically be treated as a valid employee-level join.
</p>

<ul>
  <li>Use the IBM HR dataset for employee attrition, compensation, satisfaction and performance analysis.</li>
  <li>Use the job-change dataset separately for candidate experience, education and training analysis.</li>
  <li>Compare only appropriately aggregated summaries where categories and definitions are genuinely comparable.</li>
  <li>Do not attribute job-change dataset information to IBM employees without a documented and verified linkage.</li>
</ul>

<p>
If <code>joined_cleaned.csv</code> was generated by matching these unrelated identifiers, review and correct the integration before using the results in the final dashboard. SQL summaries and dashboard metrics should be regenerated from verified source data.
</p>

<h2>4. Technology Stack</h2>

<table>
<tr><th>Technology</th><th>Purpose</th></tr>
<tr><td>Python</td><td>Data cleaning, preprocessing and analysis</td></tr>
<tr><td>Pandas</td><td>Data manipulation and transformation</td></tr>
<tr><td>NumPy</td><td>Numerical operations and derived fields</td></tr>
<tr><td>Matplotlib</td><td>Exploratory data visualisation</td></tr>
<tr><td>Seaborn</td><td>Statistical data visualisation</td></tr>
<tr><td>Jupyter Notebook</td><td>Exploratory Data Analysis</td></tr>
<tr><td>MySQL</td><td>Database management and analytical queries</td></tr>
<tr><td>SQLAlchemy</td><td>Python–MySQL connectivity</td></tr>
<tr><td>Microsoft Excel</td><td>Data review, pivot tables and summary analysis</td></tr>
<tr><td>Power BI</td><td>Interactive dashboards and business reporting</td></tr>
<tr><td>Git &amp; GitHub</td><td>Version control and collaboration</td></tr>
</table>

<h2>5. Project Workflow</h2>

<h3>Step 1: Data Inspection</h3>
<ul>
  <li>Load the source datasets and inspect their dimensions and columns.</li>
  <li>Review data types, missing values and duplicate records.</li>
  <li>Check unique identifiers and target variable availability.</li>
  <li>Identify the analysis questions supported by each dataset.</li>
</ul>

<h3>Step 2: Data Cleaning and Preprocessing</h3>

<p>Python scripts are used to prepare the datasets for analysis.</p>

<ul>
  <li>Standardising column names and category values.</li>
  <li>Removing duplicate records after validation.</li>
  <li>Reviewing constant and redundant columns.</li>
  <li>Creating binary variables such as <code>AttritionFlag</code> and <code>OverTimeFlag</code>.</li>
  <li>Creating readable labels for satisfaction and performance ratings.</li>
  <li>Creating age, experience and income bands.</li>
  <li>Handling missing categorical values transparently.</li>
  <li>Checking data ranges and quality before exporting processed files.</li>
</ul>

<h3>Step 3: Exploratory Data Analysis (EDA)</h3>

<p>The EDA notebook explores:</p>

<ul>
  <li>Workforce composition and employee distributions.</li>
  <li>Attrition counts and rates.</li>
  <li>Department and job-role patterns.</li>
  <li>Compensation distributions.</li>
  <li>Employee satisfaction and work-life balance.</li>
  <li>Performance and training indicators.</li>
  <li>Missing values and unusual observations.</li>
</ul>

<h3>Step 4: SQL Analysis</h3>

<p>
MySQL is used to create analytical tables and answer business questions through structured SQL queries.
</p>

<p>The analysis includes:</p>

<ul>
  <li>Overall workforce metrics.</li>
  <li>Department and job-role comparisons.</li>
  <li>Employee demographic analysis.</li>
  <li>Employee satisfaction analysis.</li>
  <li>Overtime analysis.</li>
  <li>Compensation and income-range analysis.</li>
  <li>Performance analysis.</li>
  <li>Employee experience analysis.</li>
  <li>Training and development analysis.</li>
  <li>Workforce risk-segment analysis.</li>
</ul>

<h3>Step 5: Excel Analysis</h3>

<ul>
  <li>Reviewing analytical datasets.</li>
  <li>Creating summary tables and pivot-based analysis.</li>
  <li>Comparing workforce metrics.</li>
  <li>Reconciling results with Python and SQL outputs.</li>
</ul>

<h3>Step 6: Power BI Dashboard Development</h3>

<p>
Five interactive dashboard areas are developed to communicate workforce insights through KPI cards, charts, comparisons and filters.
</p>

<h3>Step 7: Findings and Recommendations</h3>

<ul>
  <li>Identify important workforce patterns.</li>
  <li>Compare employee groups using appropriate denominators.</li>
  <li>Interpret satisfaction and compensation indicators.</li>
  <li>Identify areas requiring further HR investigation.</li>
  <li>Develop evidence-based recommendations.</li>
</ul>

<h2>6. Power BI Dashboard Gallery</h2>

<p>
The Power BI report consists of five dashboard pages. Each dashboard focuses on a specific area of workforce intelligence.
</p>

<h3>Dashboard 1: Workforce Overview</h3>

<p><strong>Objective:</strong> Provide an overall view of workforce composition and key HR performance indicators.</p>

<ul>
  <li>Total employee headcount.</li>
  <li>Active employees and employees who left.</li>
  <li>Overall attrition and retention rates.</li>
  <li>Average age, salary, experience and tenure.</li>
  <li>Employee distribution by department and job role.</li>
</ul>

<p align="center"><strong>Workforce Overview Dashboard</strong></p>

<p align="center">
  <img width="1432" height="781" alt="image" src="https://github.com/user-attachments/assets/8c004d6f-c981-4be1-b31d-4d67369c283f" />
</p>

<p align="center"><em>Power BI Dashboard Screenshot 1</em></p>

<hr>

<h3>Dashboard 2: Training &amp; Development</h3>

<p><strong>Objective:</strong> Explore employee training patterns and their relationship with workforce indicators.</p>

<ul>
  <li>Training participation and frequency.</li>
  <li>Training sessions completed during the previous year.</li>
  <li>Training patterns alongside performance ratings.</li>
  <li>Training patterns alongside job satisfaction and attrition.</li>
  <li>Comparison of employee groups by training frequency.</li>
</ul>

<p align="center"><strong>Training &amp; Development Dashboard</strong></p>

<p align="center">
  <img width="1430" height="801" alt="image" src="https://github.com/user-attachments/assets/c978fe85-c3ca-4b8b-b311-8728382edb33" />
</p>

<p align="center"><em>Power BI Dashboard Screenshot 2</em></p>

<hr>

<h3>Dashboard 3: Employee Demographics</h3>

<p><strong>Objective:</strong> Understand the demographic composition of the workforce and compare employee outcomes across demographic groups.</p>

<ul>
  <li>Age-group distribution.</li>
  <li>Gender distribution.</li>
  <li>Marital status and education.</li>
  <li>Employee headcount by demographic segment.</li>
  <li>Attrition and compensation comparisons across demographic groups.</li>
</ul>

<p align="center"><strong>Employee Demographics Dashboard</strong></p>

<p align="center">
  <img width="1430" height="803" alt="image" src="https://github.com/user-attachments/assets/4a0db57d-752b-418c-b1fd-020422beea37" />
</p>

<p align="center"><em>Power BI Dashboard Screenshot 3</em></p>

<hr>

<h3>Dashboard 4: Department Analysis</h3>

<p><strong>Objective:</strong> Compare workforce composition and HR indicators across departments and job roles.</p>

<ul>
  <li>Employee headcount by department.</li>
  <li>Attrition count and rate by department.</li>
  <li>Job-role distribution.</li>
  <li>Average salary and payroll comparisons.</li>
  <li>Satisfaction, performance and tenure indicators by department or role.</li>
</ul>

<p align="center"><strong>Department Analysis Dashboard</strong></p>

<p align="center">
  <img width="1423" height="797" alt="image" src="https://github.com/user-attachments/assets/7435ccaf-9ffc-4f1f-946c-b1bc2741c205" />
</p>

<p align="center"><em>Power BI Dashboard Screenshot 4</em></p>

<hr>

<h3>Dashboard 5: Workplace Analysis</h3>

<p><strong>Objective:</strong> Explore workplace-related indicators associated with employee experience and retention.</p>

<ul>
  <li>Job satisfaction.</li>
  <li>Environment satisfaction.</li>
  <li>Relationship satisfaction.</li>
  <li>Work-life balance.</li>
  <li>Overtime and business travel patterns.</li>
  <li>Attrition comparisons across workplace-related segments.</li>
</ul>

<p align="center"><strong>Workplace Analysis Dashboard</strong></p>

<p align="center">
  <img width="1431" height="795" alt="image" src="https://github.com/user-attachments/assets/804fa0c0-c1b7-4fab-9640-0db8227435e8" />
</p>

<p align="center"><em>Power BI Dashboard Screenshot 5</em></p>

<h2>7. SQL Analytical Tables</h2>

<p>
The MySQL script creates analytical summary tables to support reporting and dashboard development.
</p>

<table>
<tr><th>SQL Table</th><th>Purpose</th></tr>
<tr><td><code>workforce_overview</code></td><td>Overall headcount, attrition, retention, salary and workforce averages.</td></tr>
<tr><td><code>department_summary</code></td><td>Workforce and attrition comparison by department.</td></tr>
<tr><td><code>JobRole_summary</code></td><td>Headcount, attrition, salary and experience by job role.</td></tr>
<tr><td><code>Demographics</code></td><td>Workforce summaries across age, gender, marital status and education.</td></tr>
<tr><td><code>job_satisfaction</code></td><td>Job, environment, relationship and work-life satisfaction summaries.</td></tr>
<tr><td><code>Overtime</code></td><td>Overtime groups, attrition, salary and satisfaction.</td></tr>
<tr><td><code>Compensation_department</code></td><td>Salary and payroll distribution by department.</td></tr>
<tr><td><code>Income_Range</code></td><td>Workforce and attrition summaries by income band.</td></tr>
<tr><td><code>Performance_Analysis</code></td><td>Performance ratings, salary, satisfaction and tenure summaries.</td></tr>
<tr><td><code>Employee_Experience</code></td><td>Employee experience and satisfaction indicators.</td></tr>
<tr><td><code>Training_Development</code></td><td>Training frequency, attrition, performance and satisfaction.</td></tr>
<tr><td><code>Workforce_analysis</code></td><td>Aggregated segments based on selected workforce risk indicators.</td></tr>
</table>

<p>
The <code>Workforce_analysis</code> table uses rule-based segments based on indicators such as overtime, satisfaction, work-life balance and time since promotion. These are descriptive screening segments, not validated individual attrition predictions.
</p>

<h2>8. GitHub Repository Structure</h2>

<pre>
Workforce-Intelligence/
│
├── Dataset/
│   ├── Dataset Upgrad Hackathon.xlsx
│   ├── Joined Data.xlsx
│   ├── anaylsis dataset.xlsx
│   └── joined_cleaned.csv
│
├── Documents/
│   ├── Overview Project Report.pdf
│   └── Problem Statement.pdf
│
├── Power Bi/
│   └── Workforce Dashboard.pbix
│
├── Python/
│   ├── 01_eda.ipynb
│   ├── Table_Join.Py
│   ├── Table_SQL.Py
│   └── preprocess.py
│
├── SQL/
│   └── Tables_Analysis.sql
│
├── screenshots/
│   ├── 01-workforce-overview.png
│   ├── 02-training-development.png
│   ├── 03-employee-demographics.png
│   ├── 04-department-analysis.png
│   └── 05-workplace-analysis.png
│
└── README.md
</pre>

<p>
The <code>screenshots/</code> folder is a suggested addition for the five Power BI dashboard images.
</p>

<p>
Do not commit database passwords, credentials or confidential employee information. Keep datasets out of a public repository if their licence or terms do not permit redistribution.
</p>

<h2>9. Running the Project</h2>

<h3>Prerequisites</h3>

<ul>
  <li>Python 3</li>
  <li>Jupyter Notebook</li>
  <li>MySQL Server</li>
  <li>Microsoft Excel</li>
  <li>Power BI Desktop</li>
  <li>Git</li>
</ul>

<h3>Install Python Libraries</h3>

<pre><code>pip install pandas numpy matplotlib seaborn openpyxl sqlalchemy pymysql jupyter scipy</code></pre>

<h3>Clone the Repository</h3>

<pre><code>git clone https://github.com/SnehaVivek/Workforce-Intelligence.git

cd Workforce-Intelligence</code></pre>

<h3>Run Python Analysis</h3>

<p>Open the project in VS Code or your preferred Python IDE.</p>

<pre><code>jupyter notebook</code></pre>

<p>Open the EDA notebook:</p>

<pre><code>Python/01_eda.ipynb</code></pre>

<p>Run the preprocessing script after reviewing the source paths and dataset integration:</p>

<pre><code>python Python/preprocess.py</code></pre>

<p>
<strong>Important:</strong> The current scripts contain local file paths and database connection settings that may need modification on another computer. Do not publish real database passwords. Use environment variables or a local configuration file excluded from version control.
</p>

<h3>Run SQL Analysis</h3>

<ol>
  <li>Start MySQL Server.</li>
  <li>Create or select the <code>workforce_intelligence</code> database.</li>
  <li>Load the verified and appropriately prepared employee-level data.</li>
  <li>Review the source table referenced in <code>SQL/Tables_Analysis.sql</code>.</li>
  <li>Execute the SQL script.</li>
  <li>Inspect the generated analytical summary tables.</li>
</ol>

<p>
The SQL script currently uses <code>joined_cleaned</code> as its source table. Confirm that this table contains valid, correctly prepared data before executing the analysis.
</p>

<h3>Open Power BI Dashboard</h3>

<p>
Open <code>Power Bi/Workforce Dashboard.pbix</code> using Power BI Desktop. If the report uses local CSV, Excel or MySQL sources, update the data-source settings and refresh the report.
</p>

<h2>10. Key Analytical Considerations</h2>

<ul>
  <li><strong>Attrition Rate:</strong> Define the numerator as employees with <code>Attrition = Yes</code> and the denominator as the relevant employee population. Maintain consistent definitions across Python, SQL, Excel and Power BI.</li>
  <li><strong>Group Comparisons:</strong> Show employee counts alongside attrition rates to avoid misinterpretation of small groups.</li>
  <li><strong>Compensation:</strong> Compare salaries within relevant job levels, job roles or departments.</li>
  <li><strong>Satisfaction Scales:</strong> Preserve original rating values and document any additional labels.</li>
  <li><strong>Missing Values:</strong> Make missing-data treatment transparent. An Unknown category is not an observed category.</li>
  <li><strong>Outliers:</strong> Investigate unusual salary, training or tenure values rather than automatically removing them.</li>
  <li><strong>Risk Segments:</strong> Treat rule-based risk groups as indicators for further investigation, not confirmed predictions.</li>
  <li><strong>Dataset Linkage:</strong> Avoid joining unrelated datasets at the individual level without a verified common key.</li>
  <li><strong>Causality:</strong> Observational comparisons indicate association, not necessarily cause and effect.</li>
</ul>

<h2>11. Expected Project Outcomes</h2>

<p>The project aims to provide:</p>

<ul>
  <li>A structured understanding of workforce composition.</li>
  <li>Comparison of employee attrition across workforce groups.</li>
  <li>An overview of compensation and salary distribution.</li>
  <li>Insights into employee satisfaction and work-life balance.</li>
  <li>Understanding of employee training and performance patterns.</li>
  <li>Interactive dashboards for exploring HR metrics.</li>
  <li>Evidence-based areas for further HR investigation and retention planning.</li>
</ul>

<p>
Recommendations should be finalised only after the relevant dashboard figures and analytical results have been validated.
</p>

<h2>12. Team Members</h2>

<table>
<tr><th>Team Member</th><th>Contribution</th></tr>
<tr>
<td>Sneha</td>
<td>Python preprocessing, SQL analysis, dashboard/report development and project documentation.</td>
</tr>
<tr>
<td>Sathwik</td>
<td>Contributed to EDA, documentation, and project development.</td>
</tr>
</table>

<h2>13. Project Information</h2>

<table>
<tr><th>Details</th><th>Information</th></tr>
<tr><td>Project Title</td><td>Workforce Intelligence – Employee Attrition, Performance &amp; Compensation Analytics</td></tr>
<tr><td>Project Duration</td><td>26 November – 13 December 2026</td></tr>
<tr><td>Technologies</td><td>Python, Pandas, NumPy, MySQL, Excel, Power BI and GitHub</td></tr>
<tr><td>Repository</td><td><a href="https://github.com/SnehaVivek/Workforce-Intelligence">Workforce-Intelligence</a></td></tr>
</table>

<hr>

<p align="center">
  <h3 align="center">Workforce Intelligence</h3>
  <p align="center">
    <em>From Workforce Data to Informed Decisions.</em>
  </p>
</p>

