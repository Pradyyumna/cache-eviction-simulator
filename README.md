# ⚡ Cache Eviction Simulation

![Cache Eviction Simulation](https://img.shields.io/badge/Status-Active-brightgreen)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=flat&logo=vercel)](https://cache-eviction-sim.vercel.app)
![License](https://img.shields.io/badge/License-MIT-blue)

A professional, interactive web application for simulating **cache eviction algorithms** with **real-time visualization**. Built for university Data Structures education and mid-semester demonstrations.

---

## 🎯 Project Overview

This application implements three fundamental cache eviction algorithms and provides an intuitive, animated interface to visualize how each algorithm responds to access sequences:

- **LRU (Least Recently Used)** - Evicts the least recently accessed item
- **LFU (Least Frequently Used)** - Evicts the least frequently accessed item
- **FIFO (First In, First Out)** - Evicts the oldest item

Perfect for:
- 📚 University Data Structures courses
- 🎓 Teaching cache management concepts
- 💻 Operating Systems education (page replacement, OS caches)
- 📊 Algorithm visualization and analysis

---

## ✨ Features (Part 1 & Part 2)

### Part 1: Core Simulation Engine
- ✅ Three cache eviction algorithms implemented from scratch
- ✅ Configurable cache size (2–10 slots)
- ✅ Hit/miss tracking with accuracy statistics
- ✅ Real-time cache state management
- ✅ Detailed operation history tracking

### Part 2: Animated Visualization UI
- ✅ **Color-coded animations**:
  - 🟢 **GREEN flash** = Cache HIT
  - 🔴 **RED shake** = Cache MISS with eviction
  - 🟠 **ORANGE slide** = Item eviction
- ✅ Step-by-step playback with "Next" button
- ✅ Auto-play mode with adjustable speed (0–100%)
- ✅ Animated cache rack with smooth transitions
- ✅ Live statistics panel (Hits, Misses, Hit Rate %)
- ✅ Scrollable access log with operation badges
- ✅ Progress bar with step counter
- ✅ Current operation display with feedback
- ✅ Fully responsive design (desktop, tablet, mobile)
- ✅ Dark theme UI with modern styling

---

## 🚀 How to Use

### Local Setup

1. **Clone or download** the project:
   ```bash
   cd cache-eviction-sim
   ```

2. **Open in browser** - Two options:
   - **Option A**: Double-click `index.html` to open directly
   - **Option B**: Use a local web server:
     ```bash
     # Python 3
     python -m http.server 8000
     # Then open: http://localhost:8000

     # Node.js (with http-server)
     npx http-server
     ```

3. **Use the simulator**:
   - Select **cache size** (2–10 slots)
   - Choose an **eviction algorithm** (LRU/LFU/FIFO)
   - Enter an **access sequence** (e.g., `1,2,3,1,4,2,5`)
   - Click **"Start Simulation"**
   - Step through manually (**Next button**) or watch auto-play (**Play button**)
   - Adjust playback speed with the **speed slider**

### Example Access Sequences

Test different behaviors with sample sequences:

- **LRU showcase**: `1,2,3,4,1,2,3,5` (cache size 3)
- **LFU showcase**: `1,2,3,1,1,2,2,4,5` (cache size 3, freq differences)
- **FIFO showcase**: `1,2,3,4,5,6,7,8` (cache size 4, steady eviction)
- **Real OS pattern**: `0,1,2,3,0,4,0,1,2,3,4` (page reference pattern)

---

## 📁 Project Structure

```
cache-eviction-sim/
├── index.html          # Main HTML structure
├── style.css           # Styling + CSS animations
├── app.js              # UI logic & simulation controller
├── algorithms.js       # LRU, LFU, FIFO implementations
├── vercel.json         # Deployment configuration
└── README.md           # This file
```

### File Descriptions

| File | Purpose |
|------|---------|
| **index.html** | Semantic HTML5 markup; responsive grid layout with controls & visualizations |
| **style.css** | Dark theme styling, CSS keyframe animations for hits/misses/evictions, responsive design |
| **algorithms.js** | Pure JavaScript implementation of cache algorithms; no dependencies |
| **app.js** | Simulation engine, UI state management, event handling, playback logic |
| **vercel.json** | Vercel static site configuration |

---

## 🎨 UI Components

### Left Control Panel
- **Configuration**: Cache size, algorithm selection, sequence input
- **Playback Controls**: Next, Play/Pause, speed slider, Reset
- **Statistics**: Real-time hit/miss/hit rate display

### Right Visualization Panel
- **Current Operation**: Display of current access (HIT/MISS/EVICTED)
- **Cache Slots**: Animated visual representation of cache contents
- **Progress Bar**: Step-by-step simulation progress
- **Access Log**: Scrollable history of all operations with badges

---

## 🎬 Animation Details

All animations use CSS keyframes—**no JavaScript animation libraries**:

| Animation | Trigger | Effect | Duration |
|-----------|---------|--------|----------|
| **hitFlash** | Cache HIT | Green glow pulse, scale 1.05 | 0.4s |
| **missShake** | Cache MISS | Red shake (8px left-right) | 0.5s |
| **slideUp** | Eviction | Item slides up and fades out | 0.5s |
| **slideDown** | Insertion | New item slides down from top | 0.4s |
| **countPulse** | Stat update | Stat value scales 1 → 1.1 → 1 | 0.3s |

---

## 🛠️ Technical Stack

- **Frontend**: Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Styling**: CSS Grid, Flexbox, CSS animations, CSS variables
- **Algorithms**: Pure JavaScript implementations (no external libraries)
- **Responsive**: Mobile-first design with breakpoints at 1200px, 768px, 480px
- **Browser Support**: All modern browsers (Chrome, Firefox, Safari, Edge)

---

## 📊 Algorithm Implementations

### LRU (Least Recently Used)
- Tracks access order
- On HIT: moves item to end (most recent)
- On MISS: evicts item at start (least recent)
- **Use case**: OS page replacement, CPU cache policies

### LFU (Least Frequently Used)
- Tracks access frequency (count per item)
- On HIT: increments frequency counter
- On MISS: evicts item with lowest frequency
- **Use case**: Browser caches, CDN edge caches

### FIFO (First In, First Out)
- Tracks insertion order
- On HIT: no change to insertion order
- On MISS: evicts first inserted item
- **Use case**: Simple queue-based caches, circular buffers

---

## 📈 Future Enhancements (Part 3 & 4)

### Part 3: Advanced Features
- [ ] **Comparison Mode**: Run all 3 algorithms side-by-side on same input
- [ ] **CSV Upload**: Import custom access sequences from CSV files
- [ ] **Performance Graphs**: Chart.js integration for hit rate over time
- [ ] **Statistical Analysis**: Mean hit rate, variance, percentiles

### Part 4: Real-World Scenarios
- [ ] **Preset Scenarios**: OS page replacement, browser cache, DB buffer pool
- [ ] **Leaderboard**: Compare algorithm performance across multiple test cases
- [ ] **PDF Export**: Generate simulation report with charts and statistics
- [ ] **Complexity Analysis**: Big-O time/space complexity displays

---

## 🚀 Deployment

### Deploy to Vercel (1 Click)

1. **Push to GitHub** (or create git repo):
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Cache Eviction Simulator"
   git branch -M main
   git remote add origin https://github.com/yourusername/cache-eviction-sim.git
   git push -u origin main
   ```

2. **Connect to Vercel**:
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Framework: Select "HTML"
   - Deploy!

3. **Your site is live**: `https://your-project-name.vercel.app`

### Manual Vercel Deployment
```bash
npm install -g vercel
vercel
# Follow prompts to deploy
```

---

## 🎓 Educational Value

This project demonstrates:

1. **Algorithm Implementation** - Code cache algorithms from scratch
2. **Data Structures** - Maps, Sets, linked list concepts
3. **Performance Analysis** - Hit/miss metrics, cache efficiency
4. **UI/UX Design** - Responsive layout, animations, user feedback
5. **Web Standards** - Semantic HTML, CSS3, modern JavaScript

### Discussion Topics
- Why do different algorithms perform differently on the same input?
- How does cache size affect hit rate?
- Real-world implications for OS, browsers, databases
- Trade-offs between complexity and performance

---

## 📝 License

MIT License - Free for educational and commercial use.

---

## 👨‍💻 Author

Built as a **University Data Structures Project** for mid-semester demonstration and review.

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| **Sequence not accepting input** | Ensure format is comma-separated numbers (e.g., `1,2,3`) |
| **Animations not playing** | Check browser supports CSS animations (all modern browsers do) |
| **Page looks wrong on mobile** | Zoom out or rotate screen; responsive design adapts automatically |
| **Stats not updating** | Ensure simulation started correctly; click "Start" after entering sequence |

---

## 📞 Support

For questions or issues:
1. Check the README and example sequences
2. Verify browser console for errors (F12 → Console tab)
3. Test with simple sequences first (e.g., `1,2,3,1,2`)

---

**Happy Learning! 🎉**

*Perfect for university presentations, lab demonstrations, and algorithm interviews.*
"# Cache-Eviction-System" 
