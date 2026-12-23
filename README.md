# 🎓 Student Performance Dashboard

An interactive Power BI project for analyzing student academic performance, attendance, and behavioral records. The report brings together key metrics, visual comparisons, and student-level details in a consistent blue-themed design.

## 📌 Project Overview

This dashboard helps users explore student performance across subjects, classes, and terms. It combines four data tables and provides an overview page, a detailed explorer, a drillthrough page, and a report tooltip.

## 🎯 Project Objectives

- Track total students, average scores, and attendance.
- Compare academic performance across subjects and classes.
- Explore term-wise performance and behavioral trends.
- Filter records by class, gender, term, and subject.
- Review individual student records through drillthrough.

## 📸 Dashboard Screenshots

### 1. Home Page

The landing page introduces the project and provides navigation to the report sections.

<img width="1340" height="751" alt="image" src="https://github.com/user-attachments/assets/382830be-6ad2-43a5-886d-b0e71fabd503" />


### 2. Student Performance Dashboard

The main dashboard presents KPI cards, academic performance charts, and behavioral insights.

<img width="1354" height="753" alt="image" src="https://github.com/user-attachments/assets/64da5cae-6a1b-4a0c-a7d5-abd4a23d739a" />


### 3. Student Performance Explorer

The explorer displays detailed student records with slicers and conditional formatting to highlight score differences.

<img width="1351" height="755" alt="image" src="https://github.com/user-attachments/assets/0a14cc20-41b7-4caa-b75a-b5801dcbb7f9" />


### 4. Student Performance Drillthrough

The drillthrough page provides a closer look at student-level records, including subject, score, exam type, and term.

<img width="1241" height="518" alt="image" src="https://github.com/user-attachments/assets/c1c91291-c1f6-48f7-83d4-ebbc4474cea7" />


### 5. Report Tooltip

The report tooltip provides additional context when a user hovers over a visual.

<img width="1359" height="743" alt="image" src="https://github.com/user-attachments/assets/bf637e74-41d0-4476-8c18-e142aaeb1853" />


## 📊 Key Metrics

| Metric | Description |
|---|---|
| Total Students | Count of distinct student IDs |
| Average Score | Academic score performance |
| Attendance % | Share of attendance records marked Present |
| Behavior Count | Number of behavior records |
| Male Students | Count of distinct students recorded as male |
| Female Students | Count of distinct students recorded as female |

## 📈 Dashboard Visualizations

| Visual | Purpose |
|---|---|
| KPI cards | Display key student metrics |
| Column charts | Compare scores by subject and class |
| Line charts | Explore term-wise performance and behavior trends |
| Donut charts | Show performance, behavior, and attendance distributions |
| Tables | Review detailed student records |
| Report tooltips | Display additional context on hover |

## 🔎 Interactive Filters

The report uses four slicers:

- Class
- Gender
- Term
- Subject

Class and Gender filter related student records through active StudentID relationships. Term and Subject filter academic visuals based on the Scores table.

## 🗂️ Data Model

The project uses four tables:

| Table | Key fields |
|---|---|
| Students | StudentID, Name, Gender, Class, Section |
| Scores | StudentID, Subject, Score, MaxScore, ExamType, Term |
| Attendance | StudentID, Date, Status |
| Behavior | StudentID, Date, BehaviorType, Notes |

StudentID connects the student master table to the other three tables through one-to-many relationships.

```text
Students (1)
    ├── (*) Scores
    ├── (*) Attendance
    └── (*) Behavior
```

## 🛠️ Tools and Techniques

- Microsoft Power BI Desktop
- Power Query
- DAX measures and calculated columns
- Data cleaning and transformation
- Table relationships
- Conditional formatting
- Report page navigation
- Drillthrough and report tooltips

## 📁 Repository Structure

```text
Student-Performance-Dashboard/
├── README.md
├── Student Performance Dashboard.pbix
├── data/
│   ├── Students.csv
│   ├── Scores.csv
│   ├── Attendance.csv
│   └── Behavior.csv
└── screenshots/
    ├── 01-home-page.png
    ├── 02-student-performance-dashboard.png
    ├── 03-student-performance-explorer.png
    ├── 04-student-performance-drillthrough.png
    └── 05-report-tooltip.png
```

## 🚀 Getting Started

1. Install Microsoft Power BI Desktop.
2. Download or clone this repository.
3. Open the `.pbix` file in Power BI Desktop.
4. If the source files have moved, update their paths in Power Query.
5. Refresh the data if needed.
6. Use the navigation buttons and slicers to explore the report.

## 💡 Learning Outcomes

Through this project, I practiced:

- Preparing and cleaning multiple data tables.
- Building relationships using a common student identifier.
- Creating DAX measures for report metrics.
- Designing consistent report pages with a navy and blue theme.
- Using drillthrough and tooltips for detailed analysis.
- Applying conditional formatting to score records.

---

**Project:** Student Performance Dashboard  
**Category:** Data Analytics and Business Intelligence  
**Platform:** Microsoft Power BI
