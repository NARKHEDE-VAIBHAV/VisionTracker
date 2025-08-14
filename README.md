
# VisionTracker 👁️‍🗨️

**VisionTracker** is a web-based client tracking system that collects device information, geolocation history, and webcam snapshots from visitors.

> ⚠️ **Disclaimer:** Use responsibly and only on systems or networks you own or have explicit permission to monitor. Unauthorized use may violate privacy and legal regulations.

---

## 🚀 Features

- **Device & OS Info**
  - Platform, OS, OS version
  - Browser name & version
  - CPU cores, RAM, GPU info
  - Screen resolution & color depth
  - Language & timezone
  - Installed plugins
  - Canvas fingerprinting

- **Geolocation Tracking**
  - Latitude, longitude, accuracy
  - Altitude, heading, speed
  - Maintains historical records in JSON

- **Webcam Capture**
  - High-quality 720x960 snapshots every 3 seconds
  - Stored per visitor IP

- **Visitor-Specific Storage**
  - Data saved under `data/<IP_ADDRESS>/`
  - `info.json` → Device info
  - `geo_history.json` → Location history
  - `img_<timestamp>.png` → Webcam images

---

## ⚡ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/NARKHEDE-VAIBHAV/VisionTracker.git
   ```

2. **Upload to a PHP-enabled server.**

3. **Make `data/` folder writable:**

   ```bash
   chmod -R 777 data/
   ```

4. **Open `run.php`** in a browser to start tracking.

---

## 📋 Usage

* Device info is captured on page load.
* Geolocation is tracked every 5 seconds.
* Webcam snapshots captured every 3 seconds.
* Data is stored locally per visitor IP.

---

## 📁 Folder Structure

```
VisionTracker/
├─ data/            # Visitor-specific data
├─ run.php          # Main tracking page
└─ README.md        # Project documentation
```

---

## 🔒 Security & Privacy

* Only use on systems you own or have permission to monitor.
* Inform users that their device, location, and webcam data may be collected.
* Must run on HTTPS for geolocation & webcam access.
* Ensure browser permissions allow location and webcam access.

---

## 🌐 Notes

* Optional: Embed external iframe content (full-screen) if needed.
* Designed for educational or authorized monitoring purposes only.



