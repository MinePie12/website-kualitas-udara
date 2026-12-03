# website-kualitas-udara
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Whoosh - Pantauan Kualitas Udara</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        /* KOTAK INFORMASI UDARA */

.air-info-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    margin-top: 20px;
}

.air-info-card {
    padding: 14px;
    border-radius: 10px;
    background: #f8fafc;
    border: 1px solid #e2e8f0;
    border-top: 4px solid;
}

.clean-air {
    border-top-color: #70bd59;
}

.dirty-air {
    border-top-color: #ef7770;
}

.air-icon {
    font-size: 1.5rem;
    margin-bottom: 5px;
}

.air-info-card h3 {
    font-size: 0.95rem;
    margin-bottom: 7px;
}

.clean-air h3 {
    color: #388b42;
}

.dirty-air h3 {
    color: #d9534f;
}

.air-info-card p {
    font-size: 0.75rem;
    line-height: 1.5;
    color: #64748b;
    margin-bottom: 9px;
}

.air-info-card strong {
    font-size: 0.75rem;
}

.air-info-card ul {
    padding-left: 16px;
    margin-top: 5px;
    font-size: 0.72rem;
    line-height: 1.7;
    color: #475569;
}

@media (max-width: 500px) {
    .air-info-grid {
        grid-template-columns: 1fr 1fr;
        gap: 8px;
    }

    .air-info-card {
        padding: 10px;
    }
}

/* ===== SPLASH SCREEN WHOOSH ===== */

#splashScreen {
    position: fixed;
    inset: 0;
    z-index: 9999;
    background: linear-gradient(145deg, #d9ffb8 0%, #baf28a 52%, #a4e875 100%);
    color: #174f2d;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    transition: opacity .35s ease, visibility .35s ease;
}

#splashScreen.hide {
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
}

.splash-grid {
    position: absolute;
    inset: 0;
    background-image:
        linear-gradient(rgba(31,107,57,.13) 1px, transparent 1px),
        linear-gradient(90deg, rgba(31,107,57,.13) 1px, transparent 1px);
    background-size: 40px 40px;
    transform: perspective(500px) rotateX(15deg) scale(1.3);
    mask-image: linear-gradient(transparent, black, transparent);
}

.splash-content {
    position: relative;
    z-index: 2;
    width: 90%;
    max-width: 650px;
    text-align: center;
}

.splash-tag {
    color: #216b3c;
    font-size: 11px;
    letter-spacing: 4px;
    font-weight: 700;
    margin-bottom: 15px;
}

.splash-content h1 {
    font-size: clamp(25px, 5vw, 42px);
    margin-bottom: 10px;
    letter-spacing: 2px;
}

.splash-content h1 span {
    color: #216b3c;
}

.splash-description {
    color: #426b49;
    font-size: 13px;
    line-height: 1.7;
}

/* AREA ANIMASI GEOMETRI */

.geometry-area {
    height: 260px;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
    margin: 20px 0;
}

.geometry-circle {
    position: absolute;
    width: 190px;
    height: 190px;
    border: 1px dashed rgba(33,107,60,.35);
    border-radius: 50%;
    animation: orbit 12s linear infinite;
}

.geometry-circle::before,
.geometry-circle::after {
    content: "";
    position: absolute;
    width: 9px;
    height: 9px;
    background: #216b3c;
    border-radius: 50%;
    box-shadow: 0 0 15px #216b3c;
}

.geometry-circle::before {
    top: 15px;
    left: 35px;
}

.geometry-circle::after {
    bottom: 20px;
    right: 20px;
}

.geometry-shape {
    width: 105px;
    height: 105px;
    position: relative;
    animation: transformShape 8s ease-in-out infinite;
}

.geometry-shape svg {
    width: 100%;
    height: 100%;
    overflow: visible;
    filter: drop-shadow(0 0 12px #216b3c);
}

@keyframes orbit {
    to { transform: rotate(360deg); }
}

/* Translasi, refleksi, rotasi, dilatasi */
@keyframes transformShape {
    0%, 15% {
        transform: translateX(0) scale(1) rotate(0);
    }

    25%, 40% {
        transform: translateX(35px) scale(1) rotate(0);
    }

    50%, 65% {
        transform: translateX(-25px) scaleX(-1) rotate(0);
    }

    75%, 85% {
        transform: translateX(0) scale(1) rotate(180deg);
    }

    95%, 100% {
        transform: translateX(0) scale(1.35) rotate(360deg);
    }
}

/* TAHAP TRANSFORMASI */

.stage-info {
    color: #216b3c;
    font-size: 12px;
    margin-bottom: 15px;
    letter-spacing: 1px;
}

.stage-name {
    color: #174f2d;
    font-size: 16px;
    font-weight: 700;
    margin-top: 5px;
}

.stage-dots {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin: 15px 0 25px;
}

.stage-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #9acb83;
    transition: .3s;
}

.stage-dot.active {
    background: #216b3c;
    box-shadow: 0 0 12px #216b3c;
    transform: scale(1.4);
}

/* TOMBOL */

.splash-button {
    padding: 13px 28px;
    border: 1px solid #216b3c;
    background: rgba(33,107,60,.12);
    color: #174f2d;
    border-radius: 30px;
    cursor: pointer;
    font-weight: 700;
    letter-spacing: 1px;
    transition: .3s;
}

.splash-button:hover {
    background: #216b3c;
    box-shadow: 0 0 25px rgba(33,107,60,.35);
    transform: translateY(-3px);
}

.splash-footer {
    color: #47734d;
    font-size: 10px;
    margin-top: 25px;
    letter-spacing: 2px;
}

@media(max-width: 500px) {
    .geometry-area {
        height: 220px;
    }

    .geometry-circle {
        width: 160px;
        height: 160px;
    }
}
        :root {
            --bg-color: #f0f9e9;
            --card-bg: #ffffff;
            --text-dark: #1e293b;
            --text-muted: #47734d;
            --primary: #216b3c;
            
            /* Warna Standar AQI */
            --aqi-good: #a8e05f;
            --aqi-moderate: #fdd64b;
            --aqi-sensitive: #ff9b57;
            --aqi-unhealthy: #fe6a69;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-dark);
            transition: background-color .6s ease;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Navbar */
        .navbar {
            background-color: var(--card-bg);
            box-shadow: 0 1px 3px rgba(0,0,0,0.08);
            padding: 15px 0;
            margin-bottom: 30px;
        }

        .nav-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary);
        }

        .logo span {
            color: var(--text-dark);
        }

        .search-box {
            display: flex;
            gap: 8px;
        }

        .search-box input {
            padding: 8px 14px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            width: 260px;
            outline: none;
        }

        .search-box button {
            padding: 8px 16px;
            background-color: var(--primary);
            color: #174f2d;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
        }

        .search-box button:hover {
            background-color: #185b32;
        }

        /* Hero Card */
        .aqi-hero-card {
            background: var(--card-bg);
            border-radius: 16px;
            padding: 28px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            margin-bottom: 30px;
            border-top: 8px solid var(--aqi-unhealthy);
        }

        .location-info h1 {
            font-size: 1.6rem;
            margin-bottom: 4px;
        }

        .location-info p {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        .aqi-main-display {
            display: flex;
            align-items: center;
            gap: 24px;
            margin: 24px 0;
            padding: 20px;
            background-color: #f8fafc;
            border-radius: 12px;
        }

        .aqi-badge {
            background-color: var(--aqi-unhealthy);
            color: #fff;
            padding: 16px 24px;
            border-radius: 12px;
            text-align: center;
            min-width: 110px;
        }

        .aqi-number {
            display: block;
            font-size: 2.5rem;
            font-weight: 700;
            line-height: 1;
        }

        .aqi-label {
            font-size: 0.75rem;
            font-weight: 600;
            opacity: 0.9;
        }

        .aqi-status-text h2 {
            font-size: 1.4rem;
            margin-bottom: 6px;
        }

        .aqi-status-text p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* Metrics Grid */
        .metrics-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
        }

        .metric-box {
            background: #f8fafc;
            padding: 15px;
            border-radius: 10px;
            border: 1px solid #e2e8f0;
        }

        .metric-title {
            display: block;
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-bottom: 4px;
        }

        .metric-box strong {
            font-size: 1.1rem;
        }

        /* Ranking Table */
        .ranking-section {
            background: var(--card-bg);
            padding: 24px;
            border-radius: 16px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        .ranking-section h3 {
            margin-bottom: 16px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #e2e8f0;
        }

        th {
            color: var(--text-muted);
            font-size: 0.85rem;
        }

        .pill {
            padding: 4px 10px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.85rem;
            display: inline-block;
        }
    </style>
</head>
<body>

<!-- SPLASH SCREEN WHOOSH -->
<div id="splashScreen">

    <div class="splash-grid"></div>

    <div class="splash-content">

        <div class="splash-tag">
            MATHEMATICS × ENVIRONMENT
        </div>

        <h1>WHO<span>OSH</span></h1>

        <p class="splash-description">
            Memahami Transformasi Geometri
            Melalui Visualisasi Kualitas Udara
        </p>

        <div class="geometry-area">

            <div class="geometry-circle"></div>

            <div class="geometry-shape">
                <svg viewBox="0 0 100 100">
                    <path d="M82 12C53 12 25 22 17 47c-5 18 7 35 25 35 26 0 41-31 40-70Z"
                          fill="rgba(33,107,60,.18)" stroke="#176b3a" stroke-width="2.5"/>
                    <path d="M18 88C35 66 51 47 76 25" fill="none"
                          stroke="#176b3a" stroke-width="3" stroke-linecap="round"/>
                    <path d="M39 65c-1-11-7-18-17-22M54 51c10 1 17 5 22 13"
                          fill="none" stroke="#8bcf5b" stroke-width="2.5" stroke-linecap="round"/>
                    <circle cx="76" cy="25" r="4" fill="#8bcf5b"/>
                </svg>
            </div>

        </div>

        <div class="stage-info">
            TAHAP <span id="stageNumber">1/4</span>
        </div>

        <div class="stage-name" id="stageName">
            1. Translasi
        </div>

        <div class="stage-dots">
            <div class="stage-dot active"></div>
            <div class="stage-dot"></div>
            <div class="stage-dot"></div>
            <div class="stage-dot"></div>
        </div>

        <button class="splash-button" id="splashButton" type="button" disabled>
            MENYELESAIKAN TRANSFORMASI...
        </button>

        <div class="splash-footer">
            Whoosh • AIR QUALITY MONITORING
        </div>

    </div>
</div>
    <!-- Navbar -->
    <header class="navbar">
        <div class="container nav-content">
            <div class="logo">WHO<span>OSH</span></div>
            <div class="search-box">
                <input type="text" id="cityInput" placeholder="Cari kota (misal: Jakarta, Surabaya)...">
                <button onclick="searchCity()" style="color: white;">Cari</button>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="container">
        <!-- Kartu Utama Kualitas Udara -->
        <section class="aqi-hero-card" id="heroCard">
            <div class="location-info">
                <h1 id="cityName">Jakarta, Indonesia</h1>
                <p id="updateTime">Diperbarui baru saja</p>
            </div>

            <div class="aqi-main-display">
                <div class="aqi-badge" id="aqiBadge">
                    <span class="aqi-number" id="aqiValue">154</span>
                    <span class="aqi-label">US AQI</span>
                </div>
                <div class="aqi-status-text">
                    <h2 id="aqiStatus">Tidak Sehat</h2>
                    <p id="healthAdvice">Kelompok sensitif sebaiknya mengurangi aktivitas di luar ruangan.</p>
                </div>
            </div>

            <!-- Detail Polutan & Cuaca -->
            <div class="metrics-grid">
                <div class="metric-box">
                    <span class="metric-title">Polutan Utama</span>
                    <strong id="mainPollutant">PM2.5</strong>
                </div>
                <div class="metric-box">
                    <span class="metric-title">Konsentrasi</span>
                    <strong id="pm25Value">61.2 µg/m³</strong>
                </div>
                <div class="metric-box">
                    <span class="metric-title">Suhu</span>
                    <strong id="tempValue">31°C</strong>
                </div>
                <div class="metric-box">
                    <span class="metric-title">Kelembapan</span>
                    <strong id="humidityValue">68%</strong>
                </div>
            </div>
            <!-- Informasi Udara -->
<div class="air-info-grid">

    <div class="air-info-card clean-air">
        <div class="air-icon"></div>
        <h3>Udara Bersih</h3>
        <p>Udara dengan kadar polutan rendah dan relatif aman bagi kesehatan.</p>
        <strong>Ciri-ciri:</strong>
        <ul>
            <li>Jernih dan tidak berasap.</li>
            <li>Tidak berbau menyengat.</li>
            <li>Minim debu dan polutan.</li>
        </ul>
    </div>

    <div class="air-info-card dirty-air">
        <div class="air-icon"></div>
        <h3>Udara Kotor</h3>
        <p>Udara yang mengandung polutan dan zat berbahaya.</p>
        <strong>Ciri-ciri:</strong>
        <ul>
            <li>Berkabut atau berasap.</li>
            <li>Berbau tidak sedap.</li>
            <li>Banyak debu dan polutan.</li>
        </ul>
    </div>

</div>
        </section>

        <!-- Tabel Peringkat Kota -->
        <section class="ranking-section">
            <h3>Peringkat Kualitas Udara Kota</h3>
            <p style="color: var(--text-muted); font-size: 0.82rem; margin: -8px 0 14px;">Data 20 kota merupakan data simulasi untuk demonstrasi website.</p>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>#</th>
                            <th>Kota</th>
                            <th>Status</th>
                            <th>US AQI</th>
                        </tr>
                    </thead>
                    <tbody id="rankingTableBody">
                        <!-- Diisi otomatis oleh JavaScript -->
                    </tbody>
                </table>
            </div>
        </section>
    </main>

    <script>

        const splashStages = [
        ];
        let currentSplashStage = 0;
        const stageDots = document.querySelectorAll(".stage-dot");

        function updateSplashStage() {
            const number = document.getElementById("stageNumber");
            const name = document.getElementById("stageName");
            if (!number || !name) return;
            number.textContent = `${currentSplashStage + 1}/4`;
            name.textContent = splashStages[currentSplashStage];
            stageDots.forEach((dot, index) => {
                dot.classList.toggle("active", index === currentSplashStage);
            });
            currentSplashStage = (currentSplashStage + 1) % 4;
        }
        updateSplashStage();

        // Setiap tahap berlangsung 2 detik: 4 tahap = 8 detik.
        // Website utama baru dibuka setelah seluruh transformasi selesai.
        const splashStageTimer = setInterval(updateSplashStage, 2000);

        setTimeout(() => {
            clearInterval(splashStageTimer);

            const number = document.getElementById("stageNumber");
            const name = document.getElementById("stageName");
            const button = document.getElementById("splashButton");

            if (number) number.textContent = "4/4";
            if (name) name.textContent = "Semua transformasi selesai!";
            stageDots.forEach((dot, index) => {
                dot.classList.toggle("active", index === 3);
            });

            if (button) {
                button.disabled = false;
                button.textContent = "MEMBUKA WEBSITE...";
            }

            // Beri jeda singkat agar tahap terakhir terlihat, lalu masuk ke website.
            setTimeout(closeSplash, 500);
        }, 8000);

        function closeSplash() {
            const splash = document.getElementById("splashScreen");
            if (splash) splash.classList.add("hide");
            setTimeout(() => splash?.remove(), 400);
        }

        // Data simulasi kualitas udara kota-kota di Indonesia
        const citiesData = [
            { name: "Jakarta", country: "Indonesia", aqi: 154, pm25: 61.2, temp: 31, humidity: 68 },
            { name: "Tangerang Selatan", country: "Indonesia", aqi: 162, pm25: 76.5, temp: 32, humidity: 65 },
            { name: "Surabaya", country: "Indonesia", aqi: 92, pm25: 31.8, temp: 33, humidity: 60 },
            { name: "Bandung", country: "Indonesia", aqi: 78, pm25: 24.9, temp: 25, humidity: 78 },
            { name: "Denpasar", country: "Indonesia", aqi: 42, pm25: 10.1, temp: 29, humidity: 75 },
            { name: "Yogyakarta", country: "Indonesia", aqi: 65, pm25: 18.5, temp: 30, humidity: 70 },
            { name: "Semarang", country: "Indonesia", aqi: 108, pm25: 38.4, temp: 31, humidity: 72 },
            { name: "Medan", country: "Indonesia", aqi: 83, pm25: 27.6, temp: 32, humidity: 69 },
            { name: "Palembang", country: "Indonesia", aqi: 126, pm25: 45.2, temp: 32, humidity: 71 },
            { name: "Makassar", country: "Indonesia", aqi: 48, pm25: 11.8, temp: 30, humidity: 74 },
            { name: "Balikpapan", country: "Indonesia", aqi: 36, pm25: 8.7, temp: 29, humidity: 77 },
            { name: "Pontianak", country: "Indonesia", aqi: 142, pm25: 54.3, temp: 31, humidity: 80 },
            { name: "Pekanbaru", country: "Indonesia", aqi: 176, pm25: 82.1, temp: 33, humidity: 66 },
            { name: "Bogor", country: "Indonesia", aqi: 58, pm25: 16.2, temp: 26, humidity: 82 },
            { name: "Malang", country: "Indonesia", aqi: 44, pm25: 10.8, temp: 27, humidity: 76 },
            { name: "Manado", country: "Indonesia", aqi: 29, pm25: 6.9, temp: 29, humidity: 78 },
            { name: "Banjarmasin", country: "Indonesia", aqi: 96, pm25: 32.5, temp: 31, humidity: 75 },
            { name: "Bandar Lampung", country: "Indonesia", aqi: 114, pm25: 40.7, temp: 30, humidity: 73 },
            { name: "Jayapura", country: "Indonesia", aqi: 24, pm25: 5.8, temp: 28, humidity: 79 },
            { name: "Mataram", country: "Indonesia", aqi: 53, pm25: 14.6, temp: 30, humidity: 72 }
        ];

        // Fungsi menentukan kategori & warna AQI
        function getAqiCategory(aqi) {
            if (aqi <= 50) {
                return { status: "Baik", color: "#a8e05f", textColor: "#1e293b", advice: "Kualitas udara sangat baik, nikmati aktivitas di luar ruangan." };
            } else if (aqi <= 100) {
                return { status: "Sedang", color: "#fdd64b", textColor: "#1e293b", advice: "Jika kondisi udara tersebut masih dapat diterima dan aman bagi sebagian besar orang, namun mulai memicu reaksi ringan pada kelompok sensitif maupun lingkungan. ⚠️ tips : Kurangi olahraga berat di luar ruangan." };
            } else if (aqi <= 150) {
                return { status: "Tidak Sehat bagi Kelompok Sensitif", color: "#ff9b57", textColor: "#ffffff", advice: "Untuk kelompok rentan berisiko mengalami iritasi saluran napas hingga kambuhnya penyakit jantung dan paru-paru. ⚠️ tips :Membatasi paparan polutan harian dan menjaga udara di dalam rumah tetap bersih." };
            } else {
                return { status: "Tidak Sehat", color: "#fe6a69", textColor: "#ffffff", advice: "Jika udara mengandung kadar CO₂ tinggi, reseptor di pembuluh darah mendeteksi kenaikan keasaman darah. Otak langsung memerintahkan paru-paru untuk bernapas lebih cepat dan dalam, serta jantung berdetak lebih kencang guna membuang CO₂ berlebih. ⚠️ tips : Maka gunakan masker saat di luar ruangan dan tutup jendela rumah." };
            }
        }

        // Menampilkan data kota ke kartu utama
        function displayCity(city) {
            const category = getAqiCategory(city.aqi);

            document.getElementById("cityName").innerText = `${city.name}, ${city.country}`;
            document.getElementById("aqiValue").innerText = city.aqi;
            document.getElementById("aqiStatus").innerText = category.status;
            document.getElementById("healthAdvice").innerText = category.advice;
            document.getElementById("pm25Value").innerText = `${city.pm25} µg/m³`;
            document.getElementById("tempValue").innerText = `${city.temp}°C`;
            document.getElementById("humidityValue").innerText = `${city.humidity}%`;

            // Update warna tema kartu dan background seluruh website sesuai kategori AQI
            const badge = document.getElementById("aqiBadge");
            badge.style.backgroundColor = category.color;
            badge.style.color = category.textColor;

            document.getElementById("heroCard").style.borderTopColor = category.color;

            const pageBackgrounds = {
                "Baik": "#b9f7a8", // hijau terang
                "Sedang": "#fff09a", // kuning terang
                "Tidak Sehat bagi Kelompok Sensitif": "#ffd09a", // oranye terang
                "Tidak Sehat": "#ffaaaa" // merah terang
            };
            document.body.style.backgroundColor = pageBackgrounds[category.status] || "#f0f9e9";
        }

        // Mengisi tabel peringkat
        function renderRankingTable() {
            const tbody = document.getElementById("rankingTableBody");
            tbody.innerHTML = "";

            // Urutkan dari AQI tertinggi
            const sortedCities = [...citiesData].sort((a, b) => b.aqi - a.aqi);

            sortedCities.forEach((city, index) => {
                const category = getAqiCategory(city.aqi);
                const row = `
                    <tr style="cursor: pointer;" onclick="selectCityFromTable('${city.name}')">
                        <td>${index + 1}</td>
                        <td><strong>${city.name}</strong></td>
                        <td>${category.status}</td>
                        <td><span class="pill" style="background-color: ${category.color}; color: ${category.textColor}">${city.aqi}</span></td>
                    </tr>
                `;
                tbody.innerHTML += row;
            });
        }

        function selectCityFromTable(cityName) {
            const found = citiesData.find(c => c.name === cityName);
            if (found) displayCity(found);
        }

        // Fitur pencarian
        function searchCity() {
            const input = document.getElementById("cityInput").value.trim().toLowerCase();
            const found = citiesData.find(c => c.name.toLowerCase().includes(input));

            if (found) {
                displayCity(found);
            } else {
                alert("Kota tidak ditemukan. Silakan cari salah satu dari 20 kota yang tersedia pada tabel.");
            }
        }

        // Inisialisasi saat halaman dibuka
        displayCity(citiesData[0]);
        renderRankingTable();
    </script>
</body>
</html>
