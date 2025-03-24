# Elecriciview GitHub Wiki

## Overview
Elecriciview is an Android application designed to view and manage electricity consumption data. The app allows users to browse, open, and analyze electricity-related documents stored in JSON format.

---

## 🏗 Technical Architecture

### Core Components
- **MainActivity**: Handles navigation and file browsing.
- **ElectricityDetailsScreen**: Displays detailed electricity consumption data from JSON files.

### Technology Stack
- **Language**: Kotlin
- **UI Framework**: Jetpack Compose
- **File Handling**: Android DocumentFile API
- **Data Parsing**: JSON processing using `JSONObject`

### UI Components
Built with **Material Design 3**, including:
- **ElevatedButtons**
- **Icons**
- **Column layouts**
- **Typography-based text components**

---

## ✨ Features

### ✅ Current Features (v1.0)
#### 📂 File Browser
- Browse device storage for electricity consumption files.
- Display file names in a scrollable list.
- Select files to view details.

#### 🔍 Electricity Data Viewer
- Parse and display JSON-formatted electricity consumption data.
- Navigate back to file browser.
- Clean, modern UI with Material Design components.

#### 📑 File Management
- Read JSON files from device storage.
- Handle file permissions through Android's content resolver.

---

## 📥 Installation

### Requirements
- Android device/emulator running **Android 5.0 (API 21)** or higher.
- ~15MB of free storage space.

### Installation Steps
1. Download the APK from the **Releases** section.
2. Enable installation from unknown sources in device settings.
3. Open the APK file to install.
4. Grant necessary permissions when prompted.

---

## 📖 Usage Guide

### 🔓 Opening Files
1. Launch **Elecriciview**.
2. Browse device storage to locate JSON files.
3. Tap on a file to open and view details.

### 📊 Viewing Electricity Data
- Once a file is selected, the app displays electricity consumption details.
- Use the **back button** to return to the file browser.

### 📄 Expected Data Format
Example JSON structure:
```json
{
  "00:00 - 01:00": { "price": "0.1542", "cost": "high" },
  "01:00 - 02:00": { "price": "0.133", "cost": "high" },
  "02:00 - 03:00": { "price": "0.1316", "cost": "high" },
  "03:00 - 04:00": { "price": "0.1262", "cost": "high" },
  "04:00 - 05:00": { "price": "0.1203", "cost": "normal" },
  "05:00 - 06:00": { "price": "0.1154", "cost": "normal" },
  "06:00 - 07:00": { "price": "0.124", "cost": "high" },
  "07:00 - 08:00": { "price": "0.1259", "cost": "high" },
  "08:00 - 09:00": { "price": "0.1216", "cost": "normal" },
  "09:00 - 10:00": { "price": "0.1123", "cost": "normal" },
  "10:00 - 11:00": { "price": "0.0886", "cost": "low" },
  "11:00 - 12:00": { "price": "0.0756", "cost": "low" },
  "12:00 - 13:00": { "price": "0.069", "cost": "low" },
  "13:00 - 14:00": { "price": "0.0685", "cost": "low" },
  "14:00 - 15:00": { "price": "0.0634", "cost": "low" },
  "15:00 - 16:00": { "price": "0.0602", "cost": "low" },
  "16:00 - 17:00": { "price": "0.0681", "cost": "low" },
  "17:00 - 18:00": { "price": "0.0737", "cost": "low" },
  "18:00 - 19:00": { "price": "0.102", "cost": "normal" },
  "19:00 - 20:00": { "price": "0.1079", "cost": "normal" },
  "20:00 - 21:00": { "price": "0.1185", "cost": "normal" },
  "21:00 - 22:00": { "price": "0.1187", "cost": "normal" },
  "22:00 - 23:00": { "price": "0.1247", "cost": "high" },
  "23:00 - 24:00": { "price": "0.1046", "cost": "normal" }
}
```

---

## 🛠 Development

### 🚀 Building from Source
```bash
git clone https://github.com/yourusername/elecriciview.git
```
1. Open the project in **Android Studio**.
2. Build the project:
```bash
./gradlew assembleDebug
```

### 🔬 Running Tests
#### Unit Tests
```bash
./gradlew test
```
#### Instrumented Tests
```bash
./gradlew connectedAndroidTest
```

---

## 🗺 Roadmap

### 🏗 Version 1.1
- Support for different JSON schemas.
- Data visualization (charts & graphs).
- Dark mode.
- UI responsiveness improvements.

### 🔧 Version 1.5
- Edit and save consumption data.
- Export data to CSV/PDF.
- Monthly/yearly summaries.
- High consumption notifications.

### 🤖 Version 2.0
#### 🔄 Automated Data Collection
- Web scraper to fetch electricity data from provider portals.
- Background synchronization.
- Secure credential storage.

#### 📈 Enhanced Analytics
- Predictive consumption analysis.
- Cost optimization suggestions.
- Historical data comparison.
- Anomaly detection.

#### ☁️ Cloud Integration
- Sync data across devices.
- Backup & restore functionality.
- Share reports with family members.

### 🚀 Version 2.5
- **Smart home integration** (Google Home, Alexa).
- **Real-time monitoring** via IoT devices.
- **Machine learning** for usage patterns.
- **Community features** for comparing consumption.

---

## 🤝 Contributing

### 🔧 How to Contribute
1. Fork the repository.
2. Create a feature branch:
```bash
git checkout -b feature/your-feature-name
```
3. Commit changes:
```bash
git commit -m "Add some feature"
```
4. Push to your branch:
```bash
git push origin feature/your-feature-name
```
5. Open a **Pull Request**.

### 📏 Coding Standards
- Follow **Kotlin coding conventions**.
- Write **unit tests** for new features.
- Ensure UI follows **Material Design**.
- Document **public APIs & complex logic**.

---

## 🛠 Troubleshooting

### ⚠️ Common Issues
**App crashes when opening files**
- Ensure JSON format is correct.
- Check if the file is corrupted.

**Permission denied errors**
- Grant storage permissions in Android settings.

**UI elements not displaying correctly**
- Ensure you're running the latest app version.
- Try clearing the app cache.

---

## 📜 License
Elecriciview is released under the **MIT License**. See the `LICENSE` file for details.

---

## 📬 Contact
For **support, feature requests, or bug reports**, please open an **issue** on the GitHub repository.