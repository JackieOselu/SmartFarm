# SmartFarm — Intelligent Irrigation System

A low-cost IoT-based automated irrigation system for smallholder farmers in sub-Saharan Africa.

**Developer:** Jackline Akoth Oselu  
**Institution:**   

---

## Files

| File | Description |
|------|-------------|
| `index.html` | Project landing page |
| `dashboard.html` | Live farmer dashboard (connects to Google Sheets) |

---

## One-time setup — connect your Google Sheets data

1. Open `dashboard.html` in a text editor
2. Find the line: `var SCRIPT_URL = "https://script.google.com/..."`
3. Replace the URL with your deployed Google Apps Script Web App URL
4. Save the file

---

## Deploy on GitHub Pages (free, takes 2 minutes)

1. Create a new repository on GitHub (can be named `smartfarm` or anything you like)
2. Upload all files in this folder to the repository root
3. Go to **Settings → Pages**
4. Under **Source**, select `main` branch and `/ (root)` folder
5. Click **Save**
6. Your site will be live at: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME`

---

## Hardware

- NodeMCU ESP8266 microcontroller
- Capacitive soil moisture sensor (pin A0)
- 5V relay module (pin D4)
- Submersible water pump
- 5V USB power supply

**Total cost: GHS 673.60 (~USD 45)**

---

## Supported crops

| Crop | Dry threshold | Wet threshold | Critical |
|------|--------------|---------------|---------|
| Beans | < 40% | > 65% | < 20% |
| Maize | < 35% | > 60% | < 15% |
| Kale | < 45% | > 68% | < 18% |

---

## Contact

**Jackline Akoth Oselu** — jackline.oselu@ashesi.edu.gh
