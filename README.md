# smart-id-system
import os
import pandas as pd
from PIL import Image, ImageDraw, ImageFont
from flask import Flask, request, send_file, render_template_string
import qrcode
import zipfile
import cv2
import traceback

app = Flask(__name__)

UPLOAD_FOLDER = "uploads"
OUTPUT_FOLDER = "output"
ZIP_FILE = "smart_id_cards.zip"

os.makedirs(UPLOAD_FOLDER, exist_ok=True)
os.makedirs(OUTPUT_FOLDER, exist_ok=True)

# Face Detection Model
# Try to load cascade safely
cascade_path = cv2.data.haarcascades + 'haarcascade_frontalface_default.xml'
if os.path.exists(cascade_path):
    face_cascade = cv2.CascadeClassifier(cascade_path)
else:
    face_cascade = None

# -----------------------------
# FACE VALIDATION
# -----------------------------
def is_face_valid(image_path):
    if not face_cascade:
        return True # Skip validation if cascade not found
        
    try:
        # Check if path is valid string and file exists
        if not isinstance(image_path, str) or not os.path.exists(image_path):
            return False
            
        img = cv2.imread(image_path)
        if img is None:
            return False
            
        gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
        faces = face_cascade.detectMultiScale(gray, 1.3, 5)
        return len(faces) > 0
    except Exception as e:
        print(f"Face validation error on {image_path}: {e}")
        return False

# -----------------------------
# QR GENERATION
# -----------------------------
def generate_qr(data, filename):
    try:
        qr = qrcode.make(str(data))
        path = os.path.join(OUTPUT_FOLDER, filename)
        qr.save(path)
        return path
    except Exception as e:
        print(f"QR generation error: {e}")
        return None

# -----------------------------
# ID CARD GENERATION
# -----------------------------
def generate_id_card(row):
    try:
        card = Image.new("RGB", (500, 300), "#DFF6FF")
        draw = ImageDraw.Draw(card)
        
        # Safely load font or fallback
        try:
            font = ImageFont.truetype("arial.ttf", 20)
        except:
            font = ImageFont.load_default()

        # Safely extract data
        name = str(row.get('name', 'Unknown'))
        emp_id = str(row.get('id', 'N/A'))
        dept = str(row.get('department', 'N/A'))
        photo_path = row.get('photo', '')

        # Text
        draw.text((150, 50), f"Name: {name}", fill="black", font=font)
        draw.text((150, 100), f"ID: {emp_id}", fill="black", font=font)
        draw.text((150, 150), f"Dept: {dept}", fill="black", font=font)

        # Photo
        if isinstance(photo_path, str) and os.path.exists(photo_path):
            if is_face_valid(photo_path):
                try:
                    photo = Image.open(photo_path).resize((100, 100))
                    card.paste(photo, (20, 80))
                except Exception as e:
                    print(f"Error loading photo {photo_path}: {e}")
                    draw.text((20, 100), "Image Error", fill="red", font=font)
            else:
                draw.text((20, 100), "No Face Detected!", fill="red", font=font)
        else:
            draw.text((20, 100), "No Photo Provided", fill="gray", font=font)

        # QR
        qr_data = f"{name} | {emp_id} | {dept}"
        qr_filename = f"{emp_id.replace('/', '_').replace('\\', '_')}_qr.png"
        qr_path = generate_qr(qr_data, qr_filename)
        
        if qr_path and os.path.exists(qr_path):
            qr_img = Image.open(qr_path).resize((80, 80))
            card.paste(qr_img, (380, 200))

        # Save
        filename = f"{emp_id.replace('/', '_').replace('\\', '_')}.png"
        path = os.path.join(OUTPUT_FOLDER, filename)
        card.save(path)
    except Exception as e:
        print(f"Error generating ID card for {row.get('id')}: {e}")
        traceback.print_exc()

# -----------------------------
# ZIP CREATION
# -----------------------------
def create_zip():
    try:
        with zipfile.ZipFile(ZIP_FILE, 'w') as zipf:
            for file in os.listdir(OUTPUT_FOLDER):
                if file.endswith(".png"):
                    zipf.write(os.path.join(OUTPUT_FOLDER, file), file)
    except Exception as e:
        print(f"Error creating zip: {e}")

# -----------------------------
# DASHBOARD STATS
# -----------------------------
def get_stats(df):
    try:
        dept_col = 'department' if 'department' in df.columns else None
        duplicates = df.duplicated().sum() if not df.empty else 0
        
        departments = {}
        if dept_col:
            departments = df[dept_col].fillna("Unknown").value_counts().to_dict()
            
        return {
            "total": len(df),
            "duplicates": duplicates,
            "departments": departments
        }
    except Exception as e:
        print(f"Error generating stats: {e}")
        return {"total": 0, "duplicates": 0, "departments": {}}

# -----------------------------
# UI PAGE
# -----------------------------
HTML = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart AI ID System</title>
    <meta name="description" content="Generate smart ID cards automatically using AI face validation and QR codes.">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #0f172a;
            --glass-bg: rgba(30, 41, 59, 0.7);
            --glass-border: rgba(255, 255, 255, 0.1);
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #3b82f6;
            --accent-hover: #2563eb;
            --error-color: #ef4444;
            --error-bg: rgba(239, 68, 68, 0.1);
        }
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #0f172a 0%, #1e1b4b 100%);
            color: var(--text-main);
            min-height: 100vh;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            box-sizing: border-box;
        }
        .container {
            background: var(--glass-bg);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid var(--glass-border);
            border-radius: 24px;
            padding: 40px;
            width: 100%;
            max-width: 500px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            animation: fadeIn 0.5s ease-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        h2 {
            font-weight: 800;
            font-size: 28px;
            margin-top: 0;
            margin-bottom: 8px;
            background: linear-gradient(to right, #60a5fa, #a78bfa);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        p.subtitle {
            color: var(--text-muted);
            margin-bottom: 32px;
            line-height: 1.5;
        }
        .error-message {
            background: var(--error-bg);
            border: 1px solid rgba(239, 68, 68, 0.3);
            color: #fca5a5;
            padding: 16px;
            border-radius: 12px;
            margin-bottom: 24px;
            font-size: 14px;
            line-height: 1.5;
            animation: fadeIn 0.3s ease-out;
        }
        form {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        input[type="file"] {
            background: rgba(255, 255, 255, 0.05);
            border: 1px dashed var(--glass-border);
            padding: 20px;
            border-radius: 12px;
            color: var(--text-main);
            cursor: pointer;
            transition: all 0.3s ease;
        }
        input[type="file"]:hover {
            border-color: var(--accent);
            background: rgba(255, 255, 255, 0.08);
        }
        button {
            background: var(--accent);
            color: white;
            border: none;
            padding: 14px 24px;
            border-radius: 12px;
            font-weight: 600;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        button:hover {
            background: var(--accent-hover);
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(59, 130, 246, 0.4);
        }
        .dashboard {
            margin-top: 40px;
            padding-top: 30px;
            border-top: 1px solid var(--glass-border);
            animation: fadeIn 0.5s ease-out;
        }
        h3 {
            margin-top: 0;
        }
        .stats-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
            margin-bottom: 24px;
        }
        .stat-card {
            background: rgba(255, 255, 255, 0.05);
            padding: 16px;
            border-radius: 12px;
            border: 1px solid var(--glass-border);
        }
        .stat-value {
            font-size: 24px;
            font-weight: 800;
            color: #60a5fa;
        }
        .stat-label {
            font-size: 14px;
            color: var(--text-muted);
        }
        ul {
            list-style: none;
            padding: 0;
            margin: 0 0 24px 0;
        }
        li {
            background: rgba(255, 255, 255, 0.03);
            margin-bottom: 8px;
            padding: 12px 16px;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            border: 1px solid transparent;
            transition: all 0.3s ease;
        }
        li:hover {
            border-color: rgba(255, 255, 255, 0.1);
            background: rgba(255, 255, 255, 0.06);
        }
        .download-btn {
            display: block;
            text-align: center;
            background: linear-gradient(to right, #10b981, #059669);
            color: white;
            text-decoration: none;
            padding: 14px 24px;
            border-radius: 12px;
            font-weight: 600;
            transition: all 0.3s ease;
        }
        .download-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(16, 185, 129, 0.4);
        }
    </style>
</head>
<body>
    <div class="container">
        <h2>🚀 Smart AI ID System</h2>
        <p class="subtitle">Upload your employee CSV data to automatically generate ID cards with face validation and QR codes.</p>

        {% if error %}
        <div class="error-message">
            <strong>Action Failed:</strong><br>
            {{ error }}
        </div>
        {% endif %}

        <form method="POST" enctype="multipart/form-data">
            <input type="file" name="file" accept=".csv" required>
            <button type="submit">Process & Generate IDs</button>
        </form>

        {% if stats and not error %}
        <div class="dashboard">
            <h3>📊 Processing Dashboard</h3>
            
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-value">{{stats.total}}</div>
                    <div class="stat-label">Total Processed</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value">{{stats.duplicates}}</div>
                    <div class="stat-label">Duplicates Found</div>
                </div>
            </div>

            <h4>Department Breakdown:</h4>
            <ul>
            {% for k,v in stats.departments.items() %}
                <li><span>{{k}}</span> <strong>{{v}}</strong></li>
            {% endfor %}
            </ul>

            <a href="/download" class="download-btn">⬇ Download All ID Cards (.zip)</a>
        </div>
        {% endif %}
    </div>
</body>
</html>
"""

# -----------------------------
# MAIN ROUTE
# -----------------------------
@app.route("/", methods=["GET", "POST"])
def home():
    stats = None
    error = None

    if request.method == "POST":
        try:
            if 'file' not in request.files:
                raise ValueError("No file part provided in the request.")
                
            file = request.files["file"]
            if file.filename == '':
                raise ValueError("No selected file.")
                
            if not file.filename.endswith('.csv'):
                raise ValueError("Only CSV files are supported.")

            path = os.path.join(UPLOAD_FOLDER, file.filename)
            file.save(path)

            try:
                df = pd.read_csv(path)
            except Exception as e:
                raise ValueError(f"Failed to read CSV file. Please make sure it's valid. Error: {str(e)}")

            if df.empty:
                raise ValueError("The uploaded CSV file is empty.")

            # CLEAN
            # Fill missing data instead of dropping entire rows
            df = df.fillna("")
            
            # Safely process columns
            if hasattr(df.columns, 'str'):
                df.columns = df.columns.str.lower().str.strip()
                
            # Check required columns loosely
            if 'id' not in df.columns and 'name' not in df.columns:
                raise ValueError("CSV must contain at least 'id' and 'name' columns.")

            # CLEAR OLD FILES safely
            for f in os.listdir(OUTPUT_FOLDER):
                try:
                    file_path = os.path.join(OUTPUT_FOLDER, f)
                    if os.path.isfile(file_path):
                        os.remove(file_path)
                except Exception as e:
                    print(f"Warning: Could not remove old file {f} - {e}")

            # GENERATE IDs
            for index, row in df.iterrows():
                generate_id_card(row)

            create_zip()
            stats = get_stats(df)
            
        except ValueError as ve:
            error = str(ve)
        except Exception as e:
            traceback.print_exc()
            error = f"An unexpected processing error occurred: {str(e)}"

    return render_template_string(HTML, stats=stats, error=error)

# -----------------------------
# DOWNLOAD
# -----------------------------
@app.route("/download")
def download():
    if not os.path.exists(ZIP_FILE):
        return "Error: No ID cards generated yet.", 404
    return send_file(ZIP_FILE, as_attachment=True)

# -----------------------------
# RUN
# -----------------------------
if __name__ == "__main__":
    app.run(debug=True)
