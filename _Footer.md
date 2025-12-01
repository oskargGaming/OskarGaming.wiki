<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OskarGaming Projekt - Bewerbung</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .container {
            background: white;
            border-radius: 10px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            max-width: 600px;
            width: 100%;
            padding: 40px;
        }
        h1 {
            text-align: center;
            color: #333;
            margin-bottom: 30px;
        }
        .role-selection {
            display: flex;
            gap: 20px;
            margin-bottom: 30px;
        }
        .role-btn {
            flex: 1;
            padding: 20px;
            border: none;
            border-radius: 8px;
            background: #667eea;
            color: white;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }
        .role-btn:hover {
            background: #764ba2;
            transform: scale(1.05);
        }
        .form-section {
            display: none;
        }
        .form-section.active {
            display: block;
        }
        .form-group {
            margin-bottom: 20px;
        }
        label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: bold;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-family: Arial, sans-serif;
            font-size: 14px;
        }
        textarea {
            min-height: 100px;
            resize: vertical;
        }
        .submit-btn {
            width: 100%;
            padding: 12px;
            background: #667eea;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }
        .submit-btn:hover {
            background: #764ba2;
        }
        .back-btn {
            margin-top: 20px;
            padding: 10px;
            background: #999;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            width: 100%;
        }
        .back-btn:hover {
            background: #777;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>OskarGaming Projekt</h1>

        <!-- Role Selection -->
        <div id="roleSelection" class="form-section active">
            <h2 style="text-align: center; margin-bottom: 30px; color: #333;">Wähle deine Position</h2>
            <div class="role-selection">
                <button class="role-btn" onclick="selectRole('developer')">👨‍💻 Developer</button>
                <button class="role-btn" onclick="selectRole('mapdesigner')">🗺️ Map Designer</button>
            </div>
        </div>

        <!-- Developer Form -->
        <div id="developerForm" class="form-section">
            <h2 style="margin-bottom: 20px; color: #333;">Developer Bewerbung</h2>
            <form onsubmit="submitForm(event, 'developer')">
                <div class="form-group">
                    <label>E-Mail-Adresse *</label>
                    <input type="email" required>
                </div>
                <div class="form-group">
                    <label>Name *</label>
                    <input type="text" required>
                </div>
                <div class="form-group">
                    <label>Discord Name *</label>
                    <input type="text" required>
                </div>
                <div class="form-group">
                    <label>Roblox Name *</label>
                    <input type="text" required>
                </div>
                <div class="form-group">
                    <label>Alter *</label>
                    <input type="number" required>
                </div>
                <div class="form-group">
                    <label>Was kannst du? *</label>
                    <textarea required></textarea>
                </div>
                <div class="form-group">
                    <label>Warum sollten wir ausgerechnet dich nehmen? *</label>
                    <textarea required></textarea>
                </div>
                <button type="submit" class="submit-btn">Bewerbung einreichen</button>
                <button type="button" class="back-btn" onclick="goBack()">← Zurück</button>
            </form>
        </div>

        <!-- Map Designer Form -->
        <div id="mapdesignerForm" class="form-section">
            <h2 style="margin-bottom: 20px; color: #333;">Map Designer Bewerbung</h2>
            <form onsubmit="submitForm(event, 'mapdesigner')">
                <div class="form-group">
                    <label>E-Mail-Adresse *</label>
                    <input type="email" required>
                </div>
                <div class="form-group">
                    <label>Name *</label>
                    <input type="text" required>
                </div>
                <div class="form-group">
                    <label>Discord Name *</label>
                    <input type="text" required>
                </div>
                <div class="form-group">
                    <label>Roblox Name *</label>
                    <input type="text" required>
                </div>
                <div class="form-group">
                    <label>Alter *</label>
                    <input type="number" required>
                </div>
                <div class="form-group">
                    <label>Warum sollten wir ausgerechnet dich nehmen? *</label>
                    <textarea required></textarea>
                </div>
                <button type="submit" class="submit-btn">Bewerbung einreichen</button>
                <button type="button" class="back-btn" onclick="goBack()">← Zurück</button>
            </form>
        </div>
    </div>

    <script>
        function selectRole(role) {
            document.getElementById('roleSelection').classList.remove('active');
            if (role === 'developer') {
                document.getElementById('developerForm').classList.add('active');
            } else if (role === 'mapdesigner') {
                document.getElementById('mapdesignerForm').classList.add('active');
            }
        }

        function goBack() {
            document.querySelectorAll('.form-section').forEach(el => el.classList.remove('active'));
            document.getElementById('roleSelection').classList.add('active');
        }

        function submitForm(event, role) {
            event.preventDefault();
            alert('Danke für deine Bewerbung! Wir werden uns in Kürze bei dir melden.');
            goBack();
        }
    </script>
</body>
</html>