# marg376.github.io
from flask import Flask, request, redirect, render_template_string, send_file, abort
import os
from werkzeug.utils import secure_filename
from datetime import datetime

app = Flask(__name__)
PASSWORD = "crazy"

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
PUBLIC_FOLDER = os.path.join(BASE_DIR, "uploads_public")
ADMIN_FOLDER = os.path.join(BASE_DIR, "uploads_admin")

os.makedirs(PUBLIC_FOLDER, exist_ok=True)
os.makedirs(ADMIN_FOLDER, exist_ok=True)

# ----------------- 공통 스타일 -----------------

STYLE = """
<style>
body {
    background: #0f1115;
    color: #eaeaea;
    font-family: Arial, Helvetica, sans-serif;
}
.container {
    max-width: 900px;
    margin: 40px auto;
    background: #161a22;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 0 30px rgba(0,0,0,0.6);
}
h2, h3 {
    color: #7aa2ff;
}
input, textarea {
    width: 100%;
    padding: 10px;
    margin-top: 8px;
    margin-bottom: 15px;
    border-radius: 8px;
    border: none;
    background: #0f1115;
    color: #fff;
}
button {
    background: #7aa2ff;
    border: none;
    padding: 10px 18px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
}
button:hover {
    background: #5c7cff;
}
a {
    color: #9eceff;
    text-decoration: none;
}
a:hover {
    text-decoration: underline;
}
.file-card {
    background: #0f1115;
    padding: 12px 16px;
    margin-bottom: 10px;
    border-radius: 8px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.delete {
    color: #ff6b6b;
    margin-left: 10px;
}
.admin {
    border-left: 4px solid #ff9e64;
}
.badge {
    display: inline-block;
    padding: 4px 8px;
    border-radius: 6px;
    background: #ff9e64;
    color: #000;
    font-size: 12px;
    margin-left: 10px;
}
.footer {
    margin-top: 30px;
    text-align: right;
    opacity: 0.6;
    font-size: 13px;
}
</style>
"""

# ----------------- HTML -----------------

login_page = STYLE + """
<div class="container">
<h2>🔐 Login</h2>
<form method="post">
  <input type="password" name="password" placeholder="Password">
  <button type="submit">Enter</button>
</form>
<p style="color:#ff6b6b;">{{ error }}</p>
</div>
"""

admin_login_page = STYLE + """
<div class="container admin">
<h2>🛡 Admin Mode</h2>
<form method="post">
  <input type="password" name="password" placeholder="Admin Password">
  <button type="submit">Enter Admin</button>
</form>
<p style="color:#ff6b6b;">{{ error }}</p>
</div>
"""

main_page = STYLE + """
<div class="container {% if admin %}admin{% endif %}">
<h2>{{ title }} {% if admin %}<span class="badge">ADMIN</span>{% endif %}</h2>

<form method="post" enctype="multipart/form-data">
  <input type="file" name="file">
  <button type="submit">Upload File</button>
</form>

<form method="post">
  <textarea name="text" rows="6" placeholder="Write text directly here..."></textarea>
  <button type="submit">Save Text</button>
</form>

<hr>

<h3>📂 Files</h3>

{% for file in files %}
<div class="file-card">
  <div>
    {% if file.endswith('.txt') %}
      <a href="/view?folder={{ folder }}&name={{ file }}">{{ file }}</a>
    {% else %}
      <a href="/download?folder={{ folder }}&name={{ file }}">{{ file }}</a>
    {% endif %}
  </div>
  <div>
    <a class="delete" href="/delete?folder={{ folder }}&name={{ file }}">Delete</a>
  </div>
</div>
{% endfor %}

{% if admin %}
<hr>
<h3>🌐 Public Folder</h3>
{% for file in public_files %}
<div class="file-card">
  <div>
    {% if file.endswith('.txt') %}
      <a href="/view?folder=public&name={{ file }}">{{ file }}</a>
    {% else %}
      <a href="/download?folder=public&name={{ file }}">{{ file }}</a>
    {% endif %}
  </div>
  <div>
    <a class="delete" href="/delete?folder=public&name={{ file }}">Delete</a>
  </div>
</div>
{% endfor %}
{% endif %}

<div class="footer">
{% if not admin %}
<a href="/admin">Admin Mode</a>
{% else %}
<a href="/main">Back to User Mode</a>
{% endif %}
</div>
</div>
"""

text_view_page = STYLE + """
<div class="container">
<h2>{{ filename }}</h2>
<pre style="white-space: pre-wrap;">{{ content }}</pre>
<a href="javascript:history.back()">← Back</a>
</div>
"""

# ----------------- ROUTES -----------------

@app.route("/", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        if request.form.get("password") == PASSWORD:
            return redirect("/main")
        return render_template_string(login_page, error="Wrong password")
    return render_template_string(login_page, error="")

@app.route("/admin", methods=["GET", "POST"])
def admin_login():
    if request.method == "POST":
        if request.form.get("password") == PASSWORD:
            return redirect("/admin_main")
        return render_template_string(admin_login_page, error="Wrong password")
    return render_template_string(admin_login_page, error="")

@app.route("/main", methods=["GET", "POST"])
def main():
    handle_upload(PUBLIC_FOLDER)
    files = sorted(os.listdir(PUBLIC_FOLDER))
    return render_template_string(
        main_page,
        title="User Mode",
        files=files,
        folder="public",
        admin=False
    )

@app.route("/admin_main", methods=["GET", "POST"])
def admin_main():
    handle_upload(ADMIN_FOLDER)
    files = sorted(os.listdir(ADMIN_FOLDER))
    public_files = sorted(os.listdir(PUBLIC_FOLDER))
    return render_template_string(
        main_page,
        title="Admin Dashboard",
        files=files,
        public_files=public_files,
        folder="admin",
        admin=True
    )

def handle_upload(folder):
    file = request.files.get("file")
    if file and file.filename:
        name = secure_filename(file.filename)
        file.save(os.path.join(folder, name))

    text = request.form.get("text")
    if text:
        filename = datetime.now().strftime("text_%Y%m%d_%H%M%S.txt")
        with open(os.path.join(folder, filename), "w", encoding="utf-8") as f:
            f.write(text)

@app.route("/view")
def view_text():
    folder = ADMIN_FOLDER if request.args.get("folder") == "admin" else PUBLIC_FOLDER
    name = request.args.get("name")
    path = os.path.join(folder, name)
    if not os.path.exists(path):
        abort(404)
    with open(path, "r", encoding="utf-8") as f:
        content = f.read()
    return render_template_string(text_view_page, filename=name, content=content)

@app.route("/download")
def download():
    folder = ADMIN_FOLDER if request.args.get("folder") == "admin" else PUBLIC_FOLDER
    name = request.args.get("name")
    path = os.path.join(folder, name)
    if not os.path.exists(path):
        abort(404)
    return send_file(path, as_attachment=True)

@app.route("/delete")
def delete():
    folder = ADMIN_FOLDER if request.args.get("folder") == "admin" else PUBLIC_FOLDER
    name = request.args.get("name")
    path = os.path.join(folder, name)
    if os.path.exists(path):
        os.remove(path)
    return redirect(request.referrer or "/")

# -----------------

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=10000)

