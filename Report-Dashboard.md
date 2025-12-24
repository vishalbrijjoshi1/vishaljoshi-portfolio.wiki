<h1>📊 Monthly Performance Report Dashboard</h1>

<!-- ===== DARK MODE TOGGLE ===== -->
<style>
/* Dark mode toggle (Confluence-safe) */
#dark-toggle { display: none; }
.dark-label {
  cursor: pointer;
  font-weight: bold;
  padding: 6px 12px;
  border-radius: 6px;
  background: #1f4e79;
  color: #fff;
}
#dark-toggle:checked ~ .content {
  background: #121212;
  color: #e0e0e0;
}
#dark-toggle:checked ~ .content h1,
#dark-toggle:checked ~ .content h2,
#dark-toggle:checked ~ .content h3 {
  color: #90caf9;
}
.box {
  padding: 12px;
  border-left: 4px solid #1f4e79;
  background: #f7f9fb;
}
#dark-toggle:checked ~ .content .box {
  background: #1e1e1e;
  border-left-color: #90caf9;
}
</style>

<label class="dark-label" for="dark-toggle">🌙 Toggle Dark Mode</label>
<input type="checkbox" id="dark-toggle"/>

<div class="content">

<!-- ===== NAVIGATION ===== -->
<h2>🧭 Navigation</h2>
<ul>
  <li><a href="#overview">📌 Overview</a></li>
  <li><a href="#architecture">🏗 Architecture</a></li>
  <li><a href="#dependencies">📦 Dependencies</a></li>
  <li><a href="#data">🗂 Data Requirements</a></li>
  <li><a href="#functions">⚙ Core Functions</a></li>
  <li><a href="#ui">🖥 UI Flow</a></li>
  <li><a href="#deployment">🚀 Deployment</a></li>
</ul>

<hr/>

<!-- ===== OVERVIEW ===== -->
<h2 id="overview">📌 1. Overview</h2>
<p>
The <strong>Monthly Performance Report Dashboard</strong> is a
<strong>Streamlit-based internal web application</strong> used to generate
interactive monthly performance reports for:
</p>
<ul>
  <li>🛠 <strong>Incidents</strong> (Incident Reporting System)</li>
  <li>🎫 <strong>Tasks / Tickets</strong> (Team Operations)</li>
</ul>

<div class="box">
  <p><strong>🌐 Internal URL:</strong> http://10.10.4.42:8501</p>
  <p><strong>🧰 Tech Stack:</strong> Python 3.10, Streamlit, Pandas, Plotly, ReportLab</p>
</div>

<!-- ===== ARCHITECTURE ===== -->
<h2 id="architecture">🏗 2. Architecture</h2>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">🎨 Frontend / UI Layer</ac:parameter>
  <ac:rich-text-body>
    <ul>
      <li>Built using <strong>Streamlit</strong></li>
      <li>Sidebar inputs (text, file uploads, month)</li>
      <li>Main report area (tables & charts)</li>
      <li>PDF download button</li>
    </ul>
  </ac:rich-text-body>
</ac:structured-macro>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">🧠 Data Processing Layer</ac:parameter>
  <ac:rich-text-body>
    <ul>
      <li>CSV ingestion using Pandas</li>
      <li>Column auto-detection & normalization</li>
      <li>GroupBy, pivot tables & summaries</li>
    </ul>
  </ac:rich-text-body>
</ac:structured-macro>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">📊 Visualization Layer</ac:parameter>
  <ac:rich-text-body>
    <ul>
      <li>Plotly Express & Graph Objects</li>
      <li>Pie charts (categories)</li>
      <li>Bar & stacked bar charts</li>
    </ul>
  </ac:rich-text-body>
</ac:structured-macro>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">📄 PDF Generation Layer</ac:parameter>
  <ac:rich-text-body>
    <ul>
      <li>Generated using <strong>ReportLab</strong></li>
      <li>Includes summaries, highlights & tables</li>
    </ul>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- ===== DEPENDENCIES ===== -->
<h2 id="dependencies">📦 3. Dependencies</h2>
<ul>
  <li>streamlit – Web framework</li>
  <li>pandas – Data processing</li>
  <li>plotly – Interactive charts</li>
  <li>reportlab – PDF generation</li>
</ul>

<pre>
streamlit
pandas
plotly
reportlab
</pre>

<!-- ===== DATA ===== -->
<h2 id="data">🗂 4. Data Requirements</h2>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">🚨 Incident.csv</ac:parameter>
  <ac:rich-text-body>
    <ul>
      <li>Owner / Assignee (auto-detected)</li>
      <li>Priority (5–Very High → 2–Low)</li>
      <li>Queue (category summary)</li>
      <li>State (optional)</li>
    </ul>
  </ac:rich-text-body>
</ac:structured-macro>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">🎟 Task.csv</ac:parameter>
  <ac:rich-text-body>
    <ul>
      <li>Category (auto-detected)</li>
      <li>Priority (High, Medium, Low)</li>
      <li>Owner</li>
      <li>Ticket ID</li>
    </ul>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- ===== FUNCTIONS ===== -->
<h2 id="functions">⚙ 5. Core Functions</h2>

<ul>
  <li><strong>load_and_analyze_incidents()</strong> – Incident summaries</li>
  <li><strong>analyze_tasks()</strong> – Task categorization</li>
  <li><strong>generate_pdf()</strong> – PDF report builder</li>
</ul>

<!-- ===== UI FLOW ===== -->
<h2 id="ui">🖥 6. UI Flow</h2>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">📌 Sidebar</ac:parameter>
  <ac:rich-text-body>
    <ul>
      <li>Accomplishments</li>
      <li>Highlights / Improvements</li>
      <li>Innovations</li>
      <li>Month selection</li>
      <li>CSV uploads</li>
    </ul>
  </ac:rich-text-body>
</ac:structured-macro>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">📊 Main Dashboard</ac:parameter>
  <ac:rich-text-body>
    <ul>
      <li>Incident & Task summaries</li>
      <li>Priority & member-wise charts</li>
      <li>PDF download button</li>
    </ul>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- ===== DEPLOYMENT ===== -->
<h2 id="deployment">🚀 7. Deployment Notes</h2>

<div class="box">
  <p><strong>Host:</strong> 10.10.4.42</p>
  <p><strong>Port:</strong> 8501</p>
</div>

<pre>
streamlit run dashboard.py --server.port 8501 --server.address 0.0.0.0
</pre>

<ul>
  <li>Python 3.10 installed</li>
  <li>Required libraries available</li>
  <li>Internal network access enabled</li>
</ul>

</div>
