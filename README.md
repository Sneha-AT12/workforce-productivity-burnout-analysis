<h1 align="center">👥 Workforce Productivity & Burnout Analysis</h1>

<p align="center">
  <b>Which employees are most at risk of burnout, and what drives it?</b><br>
  An HR analytics project using Python, Excel and a 2-page Power BI dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Pandas-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Excel-Data-217346?logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/scikit--learn-Logistic%20Regression-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
</p>

<hr>

<h2>📑 Table of Contents</h2>

<ol>
  <li><a href="#overview">Overview</a><br></li>
  <li><a href="#questions">The Questions</a><br></li>
  <li><a href="#tools">Tools I Used</a><br></li>
  <li><a href="#data">Data and Metrics</a><br></li>
  <li><a href="#dashboard">The Dashboards</a><br></li>
  <li><a href="#insights">Key Insights</a><br></li>
  <li><a href="#recommendations">Recommendations</a><br></li>
  <li><a href="#limits">Limitations</a><br></li>
  <li><a href="#run">How to Use This Project</a><br></li>
  <li><a href="#conclusion">Conclusion</a></li>
</ol>

<hr>

<h1 id="overview">🔎 Overview</h1>

<h3>Welcome to my Workforce Productivity &amp; Burnout Analysis.</h3>

<p>
Burnout lowers productivity and pushes employees to leave. In this project I analyzed <b>681 employees</b> to understand how
<b>workload, stress and overtime</b> relate to <b>burnout risk, productivity and turnover risk</b>.
I cleaned the data and created new metrics in <b>Python</b>, stored the final data in <b>Excel</b>, and built a
<b>2-page interactive Power BI dashboard</b> with KPIs, trends and risk views.
</p>

<br>

<h1 id="questions">❓ The Questions</h1>

<ol>
  <li><b>What is the overall productivity, burnout and work pressure of the workforce?</b></li>
  <br>
  <li><b>How many employees are at low, medium and high burnout risk?</b></li>
  <br>
  <li><b>Which departments and job levels are most affected?</b></li>
  <br>
  <li><b>What drives burnout: work pressure, stress or overtime?</b></li>
  <br>
  <li><b>How does burnout relate to turnover risk?</b></li>
</ol>

<br>

<h1 id="tools">🛠️ Tools I Used</h1>

<table align="center">
  <thead>
    <tr><th align="left">Tool</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><b>🐍 Python (Pandas)</b></td><td>Converting and cleaning the data, removing nulls, creating new metrics, EDA</td></tr>
    <tr><td><b>🤖 Scikit-learn</b></td><td>Logistic Regression to classify burnout level</td></tr>
    <tr><td><b>📗 Excel</b></td><td>Final dataset for the dashboard</td></tr>
    <tr><td><b>📈 Power BI</b></td><td>Two-page interactive dashboard</td></tr>
    <tr><td><b>🧮 DAX</b></td><td>Measures such as Avg Stress Level, Avg Workload Score and Avg Overtime Hours</td></tr>
    <tr><td><b>🔀 Git &amp; GitHub</b></td><td>Version control and sharing the project</td></tr>
  </tbody>
</table>

<br>

<h1 id="data">📦 Data and Metrics</h1>

<p>
The data is a <b>synthetic employee dataset</b> (it was provided as a JSON file and converted to CSV in the notebook).
The final Excel file has <b>681 employees</b> and 34 columns, covering role, department, job level, tenure, salary,
performance, workload, stress, overtime, burnout risk, turnover probability and more.
</p>

<h3>New metrics I created in Python</h3>

<table align="center">
  <thead>
    <tr><th align="left">Metric</th><th align="left">How it is calculated</th></tr>
  </thead>
  <tbody>
    <tr><td><b>Productivity Index</b></td><td>Average of performance score, project completion rate and goal achievement rate</td></tr>
    <tr><td><b>Work Pressure Index</b></td><td>Average of workload score, stress level and overtime hours (scaled to 0 to 1)</td></tr>
    <tr><td><b>Burnout Level</b></td><td>Burnout risk grouped into <b>Low</b> (up to 0.4), <b>Medium</b> (0.4 to 0.7) and <b>High</b> (above 0.7)</td></tr>
  </tbody>
</table>

<details>
  <summary><b>👉 Click to see the code</b></summary>
  <br>

```python
df["productivity_index"] = (
    df["performance_score"] + df["project_completion_rate"] + df["goal_achievement_rate"]
) / 3

df["burnout_level"] = pd.cut(
    df["burnout_risk"], bins=[0, 0.4, 0.7, 1.0], labels=["Low", "Medium", "High"]
)

df["work_pressure_index"] = (
    df["workload_score"] + df["stress_level"] + (df["overtime_hours"] / df["overtime_hours"].max())
) / 3
```

</details>

<br>

<h1 id="dashboard">📈 The Dashboards</h1>

<h2>1️⃣ Executive Overview</h2>

<p>
The first page gives managers the big picture. It has KPI cards for productivity, burnout risk and work pressure,
a donut chart of employees by burnout level, a scatter chart of productivity against burnout risk by department (bubble size = overtime),
a column chart of burnout by job level, a department table, and slicers for <b>Department</b> and <b>Job Level</b>.
</p>

<p align="center">
  <img src="https://github.com/Sneha-AT12/workforce-productivity-burnout-analysis/blob/main/Images/Screenshot%202026-04-16%20190619.png?raw=true" width="900" alt="Executive Overview dashboard">
</p>
<p align="center"><i>Page 1: Executive Overview.</i></p>

<hr>

<h2>2️⃣ Risk Drivers</h2>

<p>
The second page looks at the causes. It compares work pressure, overtime and stress with burnout risk,
shows how burnout relates to turnover probability, compares productivity and turnover by job level,
and breaks burnout down by employee persona. Slicers cover <b>Department</b>, <b>Job Level</b> and <b>Burnout Level</b>.
</p>

<p align="center">
  <img src="https://github.com/Sneha-AT12/workforce-productivity-burnout-analysis/blob/main/Images/Screenshot%202026-04-16%20190652.png?raw=true" width="900" alt="Risk Drivers dashboard">
</p>
<p align="center"><i>Page 2: Risk Drivers.</i></p>

<br>

<h1 id="insights">💡 Key Insights</h1>

<table align="center">
  <thead>
    <tr><th align="left">Average across 681 employees</th><th align="left">Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Productivity index</td><td>0.65</td></tr>
    <tr><td>Burnout risk</td><td>0.74</td></tr>
    <tr><td>Work pressure index</td><td>0.49</td></tr>
    <tr><td>Stress level</td><td>0.79</td></tr>
    <tr><td>Employees who left the company</td><td>174 (25.6%)</td></tr>
  </tbody>
</table>

<ul>
  <li><b>62% of employees are at high burnout risk</b> (423 of 681). Only 20% are low risk and 17% are medium.</li>
  <li><b>Burnout is closely linked to work pressure and stress.</b> The correlation with the work pressure index is 0.83, and with stress it is 0.99.</li>
  <li><b>Burnout goes with higher turnover risk.</b> The correlation with turnover probability is 0.60. High-burnout employees have an average turnover probability of 0.32, compared with 0.20 for low-burnout employees.</li>
  <li><b>Overtime is much higher in the high-burnout group:</b> 3.8 hours on average, compared with 0.6 hours for the low-burnout group.</li>
  <li><b>Productivity falls as burnout rises</b> (correlation −0.25): 0.71 for low burnout and 0.63 for high burnout.</li>
  <li><b>Lead</b> is the job level with the highest burnout risk (0.82) and the lowest productivity (0.60). <b>Senior</b> has the highest productivity (0.69).</li>
  <li>Among departments with 20 or more employees, burnout risk is fairly close, from <b>0.66 to 0.77</b>. <b>Technology</b> and <b>Procurement</b> are at the top.</li>
  <li>By persona, <b>BurntOutStar</b> (1.00), <b>ChangeResistor</b> (0.99), <b>StrugglingLearner</b> (0.95) and <b>OverachievingSprinter</b> (0.95) have the highest burnout risk, and <b>SeasonedExpert</b> (0.46) the lowest.</li>
</ul>

<br>

<h1 id="recommendations">🎯 Recommendations</h1>

<ol>
  <li><b>Reduce work pressure first.</b> Workload and stress move together with burnout more than overtime does.</li>
  <br>
  <li><b>Support Lead roles.</b> They have the highest burnout and the lowest productivity.</li>
  <br>
  <li><b>Watch high-burnout employees as a retention risk</b>, because their turnover probability is higher.</li>
  <br>
  <li><b>Review overtime</b> in teams where most employees are in the high-burnout group.</li>
</ol>

<br>

<h1 id="limits">⚠️ Limitations</h1>

<ol>
  <li><b>Synthetic data:</b> the results show how the analysis works, not real company conclusions.</li>
  <br>
  <li><b>Unequal groups:</b> some departments have only a few employees (for example, Admin Offices has 1), so their averages are not reliable.</li>
  <br>
  <li><b>Correlation is not causation:</b> the relationships show association only.</li>
  <br>
  <li><b>Model not evaluated yet:</b> the Logistic Regression for burnout level needs accuracy and confusion matrix results.</li>
</ol>

<br>

<h1 id="run">▶️ How to Use This Project</h1>

<ol>
  <li>Open <code>code (4).ipynb</code> in <b>Jupyter</b> or <b>Google Colab</b> to see the cleaning and metrics.</li>
  <br>
  <li>Open <code>final_workforce_analytics_data11.xlsx</code> to see the final dataset.</li>
  <br>
  <li>Open <code>intern.pbix</code> in <b>Power BI Desktop</b> (free) and use the slicers on both pages.</li>
</ol>

<p>
<b>Note:</b> GitHub cannot preview Power BI files. Click the file, then the download icon, and open it on your computer.
</p>

<h3>📁 Project Structure</h3>

```text
📦 workforce-productivity-burnout-analysis
 ┣ 📂 images/
 ┃ ┣ 🖼️ 1_executive_overview.png
 ┃ ┗ 🖼️ 2_risk_drivers.png
 ┣ 📓 code (4).ipynb                         # Data cleaning, metrics and EDA
 ┣ 📗 final_workforce_analytics_data11.xlsx  # Final dataset
 ┣ 📈 intern.pbix                            # Power BI dashboard (2 pages)
 ┗ 📄 README.md
```

<br>

<h1 id="conclusion">✅ Conclusion</h1>

<p>
This project shows how HR data can turn into early warnings. Most employees in this dataset are at high burnout risk, and burnout is strongly linked to work pressure and stress, lower productivity and higher turnover risk.
The two-page dashboard lets a manager move from the overall picture to the groups and drivers behind it.
</p>

<hr>

<p align="center">⭐ If you found this project useful, please consider giving it a star!</p>
