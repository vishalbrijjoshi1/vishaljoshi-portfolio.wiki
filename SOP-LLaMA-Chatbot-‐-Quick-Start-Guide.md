<h1>⚡ 30-Second Setup – SOP Chatbot (Ollama + LLaMA)</h1>

<!-- ===== DARK MODE ===== -->
<style>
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
  <li><a href="#prereq">📋 Prerequisites</a></li>
  <li><a href="#launch">🚀 Launch (5 Steps)</a></li>
  <li><a href="#common">🛠 Common Tasks</a></li>
  <li><a href="#status">📡 System Status</a></li>
  <li><a href="#database">🗄 Database</a></li>
  <li><a href="#stop">⛔ Stop Services</a></li>
  <li><a href="#clear">🧹 Clear Data</a></li>
  <li><a href="#troubleshoot">🧠 Troubleshooting</a></li>
</ul>

<hr/>

<!-- ===== PREREQUISITES ===== -->
<h2 id="prereq">📋 Prerequisites</h2>

<div class="box">
<ul>
  <li>🐍 Python <strong>3.8+</strong></li>
  <li>🦙 <strong>Ollama</strong> installed</li>
  <li>💾 Minimum <strong>4GB RAM</strong></li>
  <li>📁 All files in same directory:
    <ul>
      <li><code>app.py</code></li>
      <li><code>frontend.html</code></li>
      <li><code>requirements.txt</code></li>
    </ul>
  </li>
</ul>
</div>

<!-- ===== LAUNCH ===== -->
<h2 id="launch">🚀 Launch (5 Steps)</h2>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">▶ Start Application</ac:parameter>
  <ac:rich-text-body>
<pre>
# 1. Start Ollama in background
ollama serve &

# 2. Download LLaMA model (first time only)
ollama pull llama2

# 3. Install Python packages
pip install -r requirements.txt

# 4. Start backend
python3 app.py

# 5. Open frontend
# → Double-click frontend.html
# → OR open http://localhost:5000
</pre>
<p><strong>✅ Done!</strong> Register → Login → Start chatting</p>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- ===== COMMON TASKS ===== -->
<h2 id="common">🛠 Common Tasks</h2>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">📄 Add SOP Documents</ac:parameter>
  <ac:rich-text-body>
<pre>
# 1. Create folder if not exists
mkdir uploaded_docs

# 2. Copy your PDF / TXT / DOCX files
cp /path/to/docs/* uploaded_docs/

# 3. Reload SOPs in UI
# → Click "Reload SOP documents"
# → Wait 10–30 seconds
</pre>
<p>💡 Chatbot now uses the newly uploaded documents.</p>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- ===== SYSTEM STATUS ===== -->
<h2 id="status">📡 Check System Status</h2>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">🔍 Health Checks</ac:parameter>
  <ac:rich-text-body>
<pre>
# Backend health
curl http://localhost:5000/api/health

# Ollama running?
curl http://localhost:11434/api/tags

# LLaMA model present?
ollama list
</pre>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- ===== DATABASE ===== -->
<h2 id="database">🗄 View Database Contents</h2>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">📊 SQLite Queries</ac:parameter>
  <ac:rich-text-body>
<pre>
# Install sqlite3 CLI
sudo apt-get install sqlite3   # Linux
brew install sqlite3           # Mac
# Windows: Use SQLite Browser GUI

# View users
sqlite3 sop_chatbot.db \
"SELECT username, created_at FROM users;"

# View conversations
sqlite3 sop_chatbot.db \
"SELECT question, answer FROM conversations LIMIT 5;"
</pre>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- ===== STOP ===== -->
<h2 id="stop">⛔ Stop Services</h2>

<pre>
# Stop Flask backend
pkill -f "python3 app.py"

# Stop Ollama
pkill -f ollama
</pre>

<!-- ===== CLEAR DATA ===== -->
<h2 id="clear">🧹 Clear All Data</h2>

<div class="box">
⚠ <strong>Warning:</strong> This deletes users, conversations, and embeddings
</div>

<pre>
rm sop_chatbot.db
rm -rf chroma_data/
python3 app.py   # Recreates empty databases
</pre>

<!-- ===== TROUBLESHOOTING ===== -->
<h2 id="troubleshoot">🧠 Troubleshooting Flow</h2>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">❌ Can't Log In</ac:parameter>
  <ac:rich-text-body>
<pre>
Problem: Can't log in
 ├─ Click "Register" tab
 ├─ Create new account
 └─ Retry login
</pre>
  </ac:rich-text-body>
</ac:structured-macro>

</div>
