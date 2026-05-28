# 📊 IDX Smart Screener

> **End-to-end equity analytics platform** untuk 100+ emiten IDX — menggabungkan analisis fundamental, teknikal, dan smart ranking dalam satu dashboard interaktif.

🔗 **Live Demo:** [idx-smart-screener.vercel.app](https://idx-smart-screener.vercel.app)

![Dashboard Preview](https://img.shields.io/badge/Status-Live-brightgreen) ![Python](https://img.shields.io/badge/Python-3.10+-blue) ![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 🚀 Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| 📋 **Leaderboard** | Top 100 emiten IDX diurutkan berdasarkan skor aktivitas pasar harian |
| 🔍 **Smart Screener** | Filter interaktif 7 rasio keuangan + quick filter (High Growth, Value, Defensive, Low Debt) + export CSV |
| 📈 **Analisis Fundamental** | 9 rasio keuangan + 3-Statement viewer (Balance Sheet, Income Statement, Cash Flow) |
| 🕯️ **Analisis Teknikal** | RSI · MACD · MA 20/50/200 · Bollinger Bands · Volume dengan sinyal BUY/SELL/HOLD otomatis |
| ⚖️ **Komparasi** | Bandingkan hingga 3 emiten side-by-side dengan Radar Chart + Bar Chart |
| 🔄 **Auto Update** | Data diperbarui otomatis setiap hari via Windows Task Scheduler + GitHub + Vercel |

---

## 📐 Arsitektur Sistem

```
Yahoo Finance (yfinance)
        │
        ▼
┌─────────────────┐
│  fetch_data.py  │  ← Python script (lokal, terjadwal harian)
│                 │
│  1. Scan ~130+  │
│     emiten IDX  │
│  2. Smart rank  │
│     (scoring)   │
│  3. Fetch 3-    │
│     Statement   │
│  4. Hitung 9    │
│     rasio       │
│  5. Indikator   │
│     teknikal    │
└────────┬────────┘
         │
         ▼
   database.json  ← Output (~100 emiten, ~5MB)
         │
         ▼
┌─────────────────┐
│   GitHub Repo   │  ← git push otomatis
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vercel CDN     │  ← Auto deploy dalam ~30 detik
└────────┬────────┘
         │
         ▼
   index.html     ← Dashboard interaktif (vanilla JS + Chart.js + Tailwind)
```

---

## 🧮 Smart Ranking Algorithm

Setiap hari sistem men-scan ~130 emiten IDX dan menghitung skor gabungan:

```
Skor = Volume × 35% + Frekuensi × 25% + Market Cap × 25% + |ΔHarga| × 15%
```

Nilai dinormalisasi (min-max scaling 0–1) sebelum dikalikan bobot, sehingga perbandingan antar emiten adil meski satuan berbeda.

---

## 📊 9 Rasio Keuangan

### Profitabilitas
| Rasio | Formula | Interpretasi |
|-------|---------|--------------|
| **GPM** | Gross Profit / Revenue | Efisiensi produksi — margin setelah HPP |
| **OPM** | Operating Income / Revenue | Efisiensi operasional sebelum bunga & pajak |
| **NPM** | Net Income / Revenue | Laba bersih akhir per rupiah pendapatan |
| **ROE** | Net Income / Equity | Return yang dihasilkan dari modal sendiri |
| **ROA** | Net Income / Total Assets | Efisiensi aset dalam menghasilkan laba |

### Leverage & Likuiditas
| Rasio | Formula | Interpretasi |
|-------|---------|--------------|
| **DER** | Total Debt / Equity | Risiko utang — makin rendah makin aman |
| **CR** | Current Assets / Current Liabilities | Kemampuan bayar utang jangka pendek |

### Kualitas Laba
| Rasio | Formula | Interpretasi |
|-------|---------|--------------|
| **OCF/NI** | Operating Cash Flow / Net Income | >1 = laba didukung kas riil (Buffett favorite) |
| **FCF** | OCF − Capex | Kas bebas yang bisa dibagikan atau reinvest |

---

## 🕯️ Indikator Teknikal

| Indikator | Parameter | Sinyal |
|-----------|-----------|--------|
| **RSI** | Period 14 | >70 Overbought · <30 Oversold |
| **MACD** | 12/26/9 | Bullish/Bearish crossover |
| **Moving Average** | MA 20/50/200 | Golden cross · Death cross · Trend |
| **Bollinger Bands** | 20 period, 2σ | Volatilitas & breakout |
| **Volume** | Daily | Konfirmasi pergerakan harga |

---

## 🛠️ Tech Stack

**Backend (Data Pipeline)**
- `Python 3.10+` — scripting & automation
- `yfinance` — Yahoo Finance API wrapper
- `pandas` — data manipulation
- `numpy` — kalkulasi indikator teknikal

**Frontend (Dashboard)**
- `HTML5 / Vanilla JavaScript` — no framework, pure performance
- `Tailwind CSS` — utility-first styling
- `Chart.js` — interactive charts
- `Lucide Icons` — icon library

**Infrastructure**
- `Git + GitHub` — version control & storage
- `Vercel` — hosting & CDN (auto deploy)
- `Windows Task Scheduler` — cron job lokal

---

## ⚡ Quick Start

### Prerequisites
```bash
Python 3.10+
pip install yfinance pandas numpy
```

### Jalankan lokal
```bash
# Clone repository
git clone https://github.com/wahyusyptr/idx-smart-screener.git
cd idx-smart-screener

# Install dependencies
pip install yfinance pandas numpy

# Fetch data (pertama kali ~15-20 menit)
python fetch_data.py

# Buka dashboard
# Klik kanan index.html → Open with Live Server (VSCode)
```

### Perintah tersedia
```bash
python fetch_data.py              # Fetch semua emiten (skip yang masih fresh)
python fetch_data.py --force      # Paksa update semua
python fetch_data.py --ticker ASII # Fetch satu emiten saja
python fetch_data.py --top 50     # Ambil top 50 saja
python fetch_data.py --scan-only  # Hanya tampilkan ranking tanpa fetch financials
```

---

## 📁 Struktur Project

```
idx-smart-screener/
├── index.html              # Dashboard utama
├── database.json           # Data emiten (auto-generated)
├── fetch_data.py           # Script fetch & ranking
├── master_tickers.json     # Daftar ~130 emiten IDX (auto-generated)
├── ranking_today.json      # Ranking harian (auto-generated)
├── setup_scheduler.bat     # Setup Windows Task Scheduler
├── run_now.bat             # Jalankan fetch manual
├── push_update.bat         # Push update ke GitHub → Vercel
└── README.md
```

---

## 🔄 Auto Update Flow

```
Setiap hari 07:30 (Windows Task Scheduler)
    ↓
fetch_data.py → database.json terupdate
    ↓
push_update.bat → git push ke GitHub
    ↓ (~30 detik)
Vercel auto deploy
    ↓
Dashboard online terupdate otomatis
```

---

## 📌 Roadmap

- [x] Smart ranking algorithm (Volume + Frekuensi + Market Cap + Price Change)
- [x] 9 rasio fundamental (GPM, OPM, NPM, ROE, ROA, DER, CR, OCF/NI, FCF)
- [x] 3-Statement viewer (BS, IS, CF)
- [x] Indikator teknikal (RSI, MACD, MA, Bollinger, Volume)
- [x] Screener filter + quick filter + export CSV
- [x] Komparasi side-by-side + Radar chart
- [x] Auto-deploy pipeline (GitHub + Vercel)
- [ ] Valuasi: PER, PBV, EV/EBITDA
- [ ] Dividen history
- [ ] Notifikasi sinyal teknikal via email/Telegram
- [ ] Mobile app (PWA)

---

## 👨‍💻 Author

**Wahyu Adi Saputra**
Data Analyst | Business Intelligence | Python · Excel · SQL | Turning Data into Actionable Insights

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/wahyusyptr)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/wahyusyptr)

---

## ⚠️ Disclaimer

Data bersumber dari Yahoo Finance (publik). Dashboard ini dibuat untuk tujuan edukasi dan portofolio. Bukan merupakan rekomendasi investasi. Selalu lakukan riset mandiri sebelum mengambil keputusan investasi.

---

*Built with ❤️ using Python, vanilla JS, and a lot of coffee ☕*
