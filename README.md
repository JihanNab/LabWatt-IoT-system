# LabWatt: Smart Energy Meter System

Sistem monitoring energi listrik tiga fasa secara *real-time* dengan integrasi Firebase Realtime Database dan antarmuka *web dashboard* berbasis React.

# Features
- **Data Acquisition:** Membaca parameter listrik (tegangan, arus, daya) secara akurat.
- **Cloud Database:** Mengintegrasikan Firebase Realtime Database sebagai pusat penyimpanan dan sinkronisasi data secara *real-time*.
- **Interactive Dashboard:** Visualisasi grafik dan parameter energi menggunakan Recharts/ApexCharts untuk memudahkan monitoring operasional laboratorium.

# Tech Stack & Tools
- **Frontend & Dashboard:** React, Vite, JavaScript, TailwindCSS/CSS.
- **Charts & Visualization:** Recharts, React-ApexCharts.
- **Backend & Database:** Firebase Realtime Database.
- **Hardware Integration:** ESP32, PZEM-004T Sensors.

# How to Run Locally
To run this dashboard project on your local machine:

1. Clone this repository:
```bash
git clone https://github.com/JihanNab/labwatt-iot-system.git
```
2. Navigate to the project directory and install dependencies:
```bash
npm install
```
3. Run the development server:
```bash
npm run dev
```
