# Thayyy
Tes
<?php
session_start();
$admin_password = "thaaytrack123"; // Ganti sesuka lo

if (!isset($_SESSION['thaay_login']) && isset($_POST['pass']) && $_POST['pass'] === $admin_password) {
    $_SESSION['thaay_login'] = true;
}
if (!isset($_SESSION['thaay_login'])) {
    echo '<!DOCTYPE html>
    <html>
    <head><meta charset="UTF-8"><title>thaay • Login</title><style>
    body{background:#0b1120;font-family:monospace;display:flex;justify-content:center;align-items:center;height:100vh;}
    .card{background:#1e293b;padding:30px;border-radius:20px;box-shadow:0 0 20px rgba(0,0,0,0.5);}
    input,button{width:100%;padding:12px;margin:10px 0;border-radius:40px;border:none;}
    button{background:#f97316;color:white;font-weight:bold;}
    </style></head>
    <body><div class="card"><h2 style="color:#f97316;">🔐 thaay tracker</h2><form method="POST"><input type="password" name="pass" placeholder="Password panel" required><button type="submit">MASUK</button></form></div></body></html>';
    exit;
}

// Buka database SQLite
$db = new SQLite3('thaay_locations.db');
$db->exec("CREATE TABLE IF NOT EXISTS locations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    device_id TEXT,
    lat REAL,
    lon REAL,
    accuracy REAL,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
)");
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>thaay • Live Tracker</title>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <style>
        *{margin:0;padding:0;box-sizing:border-box;}
        body{background:#0f172a;font-family:'Segoe UI',monospace;color:#e2e8f0;}
        .navbar{background:#020617;padding:15px 20px;display:flex;justify-content:space-between;align-items:center;border-bottom:2px solid #f97316;}
        .logo{font-size:28px;font-weight:bold;background:linear-gradient(135deg,#f97316,#facc15);-webkit-background-clip:text;background-clip:text;color:transparent;}
        .logout-btn{background:#334155;padding:6px 15px;border-radius:30px;cursor:pointer;}
        #map{height:450px;width:100%;margin:15px 0;border-radius:16px;overflow:hidden;}
        .container{padding:20px;}
        .stats{background:#1e293b;border-radius:16px;padding:15px;margin-top:20px;}
        table{width:100%;border-collapse:collapse;}
        th,td{padding:10px;text-align:left;border-bottom:1px solid #334155;}
        th{color:#f97316;}
        button{background:#f97316;border:none;padding:8px 20px;border-radius:30px;font-weight:bold;cursor:pointer;}
        .footer{text-align:center;margin-top:30px;font-size:12px;color:#64748b;}
    </style>
</head>
<body>
<div class="navbar">
    <div class="logo">📡 THAAY TRACKER</div>
    <div><a href="?logout=1" class="logout-btn" style="text-decoration:none;color:white;">🚪 Keluar</a></div>
</div>
<div class="container">
    <div id="map"></div>
    <div style="display:flex; justify-content:space-between; align-items:center;">
        <button id="refreshBtn">🔄 Refresh Lokasi</button>
        <span id="lastUpdate" style="font-size:14px;"></span>
    </div>
    <div class="stats">
        <h3>📍 Riwayat Lokasi</h3>
        <div id="historyTable">Loading...</div>
    </div>
    <div class="footer">⚡ Panel edukasi – Hanya untuk perangkat sendiri / izin pemilik.</div>
</div>

<script>
let map = null;
let marker = null;

function initMap(lat, lon) {
    if(!map) {
        map = L.map('map').setView([lat, lon], 15);
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);
    } else {
        map.setView([lat, lon], 15);
    }
    if(marker) marker.remove();
    marker = L.marker([lat, lon]).addTo(map).bindPopup('🎯 Target').openPopup();
}

function loadData() {
    fetch('api_thaay.php?action=get_locations')
        .then(res => res.json())
        .then(data => {
            if(data.length > 0) {
                let last = data[0];
                initMap(last.lat, last.lon);
                document.getElementById('lastUpdate').innerHTML = `📅 Terakhir: ${last.timestamp} | Akurasi: ${last.accuracy}m`;
                let html = `<table><tr><th>Waktu</th><th>Latitude</th><th>Longitude</th><th>Akurasi (m)</th></tr>`;
                data.forEach(loc => {
                    html += `<tr>
                        <td>${loc.timestamp}</td>
                        <td>${loc.lat}</td>
                        <td>${loc.lon}</td>
                        <td>${loc.accuracy}</td>
                    </tr>`;
                });
                html += `</table>`;
                document.getElementById('historyTable').innerHTML = html;
            } else {
                document.getElementById('historyTable').innerHTML = '<p>⏳ Belum ada data lokasi dari target.</p>';
            }
        })
        .catch(err => document.getElementById('historyTable').innerHTML = '<p>Error mengambil data.</p>');
}

document.getElementById('refreshBtn').addEventListener('click', loadData);
loadData();
setInterval(loadData, 10000); // auto refresh tiap 10 detik

// Cek parameter logout
const urlParams = new URLSearchParams(window.location.search);
if(urlParams.has('logout')) {
    fetch('api_thaay.php?action=logout').then(() => window.location.href = window.location.pathname);
}
</script>
</body>
</html>
<?php
// Jika ada logout via GET
if(isset($_GET['logout'])) {
    session_destroy();
    header("Location: index.php");
    exit;
}
?>
