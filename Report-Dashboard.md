1. Overview
The IT‑CMT Monthly Performance Report Dashboard is a Streamlit-based web application that generates interactive monthly performance reports for:

Incidents (Incident Reporting System)

Tasks/Tickets (Bebonet Ticketing System / CMT Team)

It allows IT‑CMT to upload CSV exports, review interactive charts/tables, and download a summarized PDF report.

URL (internal): http://10.10.4.42:8501

Tech stack: Python 3.10, Streamlit, Pandas, Plotly, ReportLab

2. Architecture
2.1 High-level Components
Frontend / UI Layer

Implemented using Streamlit.

Renders:

Sidebar inputs (text, file uploads, month selection).

Main report sections (tables + charts).

PDF download button.

Data Processing Layer

Pandas used for:

CSV ingestion (Incident.csv, Task.csv).

Column normalization and auto-detection (e.g., owner, category).

Aggregations (groupby, pivot tables).

Summary calculations (counts, totals).

Visualization Layer

Plotly Express and Plotly Graph Objects used to build:

Pie charts (category distributions).

Bar charts (status summaries, priority summaries, memberwise views).

Report Generation Layer

ReportLab used to generate a PDF summary:

Title, subtitle, month.

Accomplishments and highlights.

Innovations table (if provided).

Overall incident and task status tables.

Caching / State Management

@st.cache_data for data-processing functions to avoid re-computation.

st.session_state to persist processed data, text inputs, and selected month across reruns.

3. Dependencies
3.1 Python Libraries
streamlit – web framework for the dashboard.

pandas – data ingestion and transformation.

plotly (plotly.express, plotly.graph_objects) – charts.

reportlab – PDF generation.

Standard library: io for in-memory buffer handling.

Example requirements.txt:

text
streamlit
pandas
plotly
reportlab
4. Data Requirements
4.1 Incident.csv
Expected columns (flexible):

Owner / Assignee (auto-detected):

One of: UserFirstname, Owner, Assigned To, Assignee, User.

Priority:

Values like: 5 very high, 4 high, 3 normal, 2 low, or other strings.

Queue:

Used for category summary (top 3 queues).

State (optional):

Used to count completed incidents (closed successful).

Internally, the app:

Creates OwnerDetected (normalized owner).

Creates Priority_Display (mapped: Very High, High, Medium, Low).

4.2 Task.csv
Expected columns (flexible):

Category Column (auto-detected):

One of: Category, Ticket Category, Type, Task Category.

Priority:

Values like High, Medium, Low.

Owner:

Used for memberwise task priority pivot.

Ticket ID:

Used for counting tasks per owner/priority in the pivot.

Internally, the app:

Creates Category_Mapped (mapped into IT‑Team CMT standard categories).

Creates Priority_Display for tasks (High, Normal, Low).

5. Core Functions
5.1 load_and_analyze_incidents(incident_file)
Input: file-like object from st.file_uploader (Incident.csv).

Responsibilities:

Read CSV into incident_df.

Auto-detect owner column and create OwnerDetected.

Map Priority to Priority_Display.

Build:

category_summary: top 3 queues with assigned counts.

overall_summary: Completed, Pending, In Progress, SLA Violated, Total.

member_summary: incidents per owner, plus overall total row.

Output (dict):

incident_df, overall_summary, member_summary, category_summary.

5.2 analyze_tasks(task_file)
Input: file-like object from st.file_uploader (Task.csv).

Responsibilities:

Read CSV into task_df.

Auto-detect category column; map to Category_Mapped.

Group by Category_Mapped to compute Assigned Count.

Attach SLA, SLA Violation (0), Average Completion Time ('-'), Completed Count.

Add a Total row.

Output:

task_df, summary (renamed later to task_summary).

5.3 generate_pdf(month_name, accomplishments, highlights, innovations_df, inc_overall, tasks_overall)
Input:

month_name (str)

accomplishments (str)

highlights (str)

innovations_df (DataFrame or None)

inc_overall (dict)

tasks_overall (DataFrame: category vs count)

Output:

BytesIO buffer containing generated PDF.

Responsibilities:

Build a Story with:

Title and heading.

Accomplishments & highlights paragraphs.

Innovations table (if present).

Overall incident and tasks tables.

Return buffer for st.download_button.

6. UI Flow
Sidebar

Accomplishments (text area).

Highlights/Improvements (text area).

Innovations (pipe-delimited text).

Month name (text input).

CSV uploads: Incident.csv, Task.csv.

Generate Report button.

Main Area (after clicking Generate)

Accomplishments table.

Highlights table.

Innovations table.

Incidents:

Summary by queue (table).

Category distribution pie.

Overall status table + bar.

Memberwise summary table + bar.

Tasks:

Category summary table + pie.

Overall status table + bar.

Incidents by priority (table + bar).

Memberwise incident priorities (table + stacked bar).

Tasks by priority (table + bar).

Memberwise task priorities (table + stacked bar).

PDF download button.

7. Deployment Notes
Host: 10.10.4.42

Port: 8501

Example run command:

bash
streamlit run dashboard.py --server.port 8501 --server.address 0.0.0.0
Make sure:

System has Python 3.10 and required libs installed.

Access is allowed on 10.10.4.42:8501 from internal network.

Incident.csv and Task.csv exports follow expected schemas.

