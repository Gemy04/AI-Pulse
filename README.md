# ⚡ AI Pulse — Global Activity Monitor

> A stunning, real-time dashboard to monitor global working hours and optimize your productivity, operating entirely on your browser.

![AI Pulse](https://via.placeholder.com/1200x630/030712/00f5c4?text=AI+Pulse+-+Global+Usage+Monitor)

## 🌟 Overview

**AI Pulse** is a sleek, modern, and fully client-side dashboard that visualizes global working hours across major tech hubs. Built with a futuristic "liquid glass" aesthetic and fluid animations, it uses your local device clock and the real IANA timezone database to accurately determine when key international regions are online and active.

Whether you're looking for the quietest window for deep work or the peak times to collaborate with international teams, AI Pulse provides you with the data you need at a glance.

## ✨ Features

- **🌐 Real-Time Global Map**: Interactive world map with glowing pins showing live activity for major tech hubs (Silicon Valley, New York, London, Berlin, Arabian Region, Bangalore).
- **⏱️ Live Local Clocks**: Accurate real-time clocks for each tracked region.
- **📊 Advanced Analytics**:
  - **Gauge Chart**: Visualizes the current load of working hours.
  - **24H Timeline**: Bar chart displaying today's regional activity per UTC hour.
  - **Donut Chart**: Shows total working hours per region today.
  - **6-Hour Forecast**: Predicts active regions for the next 6 hours.
- **💡 Smart Productivity Insights**: Automatically calculates the "Best Time to Work Today" based on maximum overlap (for collaboration) and quietest windows (for deep work).
- **📡 Live Activity Feed**: A simulated real-time feed describing the business state of each region (e.g., "workday started", "peak midday activity", "off-hours").
- **🌍 Bilingual Support**: Full support for English and Arabic (RTL layout included), toggleable with a single click.
- **🛡️ 100% Client-Side**: No backend, no API keys, no tracking. All computations are done safely and privately in your browser using standard JavaScript APIs (`Intl.DateTimeFormat`).

## 🚀 Getting Started

Since AI Pulse is a completely static frontend application, there is no installation or build process required!

1. Clone or download this repository.
2. Open `index.html` in any modern web browser.
3. Enjoy the dashboard!

## 🛠️ Technology Stack

- **HTML5**: Semantic structure.
- **CSS3**: Vanilla CSS with modern features (CSS Variables, Grid, Flexbox, Keyframe Animations, Backdrop Filter). No external CSS frameworks!
- **JavaScript (ES6+)**: Pure vanilla JS for real-time timezone calculations and DOM manipulation.
- **Chart.js**: Utilized for rendering responsive and beautiful charts (Timeline, Donut, Forecast).
- **Fonts**: Custom typography using Google Fonts (`Syne` for headings, `JetBrains Mono` for data and metrics).

## 🎨 Design Philosophy

The aesthetic of AI Pulse is heavily influenced by modern, premium web design trends:
- **Dark Mode First**: A deep, rich background (`#030712`) with vibrant neon accents.
- **Glassmorphism**: Subtle translucent cards with blur effects (`backdrop-filter`) to create depth.
- **Dynamic Animations**: Continuous, subtle background shifts, pulsing icons, and smooth transitions ensure the interface feels alive.
- **Curated Colors**: A carefully selected palette of high-contrast colors (Cyan, Purple, Amber, Indigo) instead of generic defaults.

## ⚙️ Configuration (Adding/Modifying Regions)

You can easily customize the tracked regions by modifying the `REGIONS` array within the `<script>` tag in `index.html`:

```javascript
const REGIONS = [
  { 
    id: 'sv', 
    name: 'Silicon Valley', 
    nameAr: 'سيليكون فالي', 
    flag: '🇺🇸', 
    tz: 'America/Los_Angeles', 
    peakStart: 8,  // Local start hour
    peakEnd: 18,   // Local end hour
    color: '#00f5c4', 
    workDays: [1,2,3,4,5] // 0=Sun, 1=Mon...
  },
  // ... add or edit more regions
];
```

Make sure to adjust the `PIN_POS` object if you want to add new pins to the global map!

## 📜 License

This project is open-source and available under the [MIT License](LICENSE). Feel free to use, modify, and distribute it as you see fit.
