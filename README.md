# 🌟 GlassTab

<div align="center">

**A Beautiful Glass-Morphism Chrome New Tab Extension**

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chrome.google.com/webstore)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg?style=for-the-badge)](https://github.com/the-abhishekroy/glasstab)

Transform your Chrome new tab into a stunning glass-themed productivity dashboard with widgets, multi-engine search, weather updates, and complete customization.

[Features](#-features) • [Installation](#-installation) • [Development](#-development) • [Contributing](#-contributing)

</div>

---

## ✨ Features

### 🎨 **Beautiful Design**
- Modern glass morphism UI with transparency effects
- Smooth animations and transitions
- Responsive layout that works on all screen sizes
- Dark/Light theme support with automatic switching
- Custom background support (images & videos)

### 🔍 **Smart Search**
Multi-engine search with 10 search providers:
- Google (Default)
- DuckDuckGo
- GitHub
- Bing
- Brave
- YouTube
- Google Images
- Reddit
- Wikipedia
- Quora

Click the globe icon to switch between search engines instantly.

### 🌤️ **Weather Widget**
- Real-time weather updates
- Location-based forecasting
- Temperature, conditions, and more
- Clean, minimal interface

### ✅ **To-Do List**
- Add, edit, and delete tasks
- Drag & drop to reorder
- Mark tasks as complete
- Persistent storage

### 📚 **Bookmarks Manager**
- Organize bookmarks in groups
- Quick access to favorite sites
- Import existing Chrome bookmarks
- Drag & drop organization

### 🚀 **Google Apps Suite**
Quick access to all 36 Google applications:
- Gmail, Drive, Calendar, Meet, Photos
- YouTube, Maps, Translate, Keep
- Docs, Sheets, Slides, Forms
- And 24 more Google services!

### 🕐 **Clock & Date Widget**
- Analog and digital clock modes
- Real-time updates
- Calendar integration
- Clean minimal design

### 🗺️ **Map Integration**
- Embedded OpenStreetMap
- Location search
- Quick navigation access

### ⚙️ **Full Customization**
- Drag widgets to reposition
- Hide/show individual widgets
- Free layout mode
- Adjust transparency levels
- Widget size controls
- Save custom layouts

### 🔒 **Privacy Focused**
- All data stored locally on your device
- No tracking or analytics
- No external data collection
- Complete privacy control

---

## 🚀 Installation

### For Users

#### Option 1: Chrome Web Store (Recommended)
1. Visit the [Chrome Web Store page](#) *(Coming soon)*
2. Click "Add to Chrome"
3. Click "Add Extension"
4. Open a new tab to see GlassTab!

#### Option 2: Load Unpacked (Developer Mode)
1. Download the latest release from [Releases](https://github.com/the-abhishekroy/glasstab/releases)
2. Extract the ZIP file
3. Open Chrome and go to `chrome://extensions/`
4. Enable "Developer mode" (toggle in top-right)
5. Click "Load unpacked"
6. Select the `Main` folder
7. Open a new tab to start using GlassTab!

---

## 💻 Development

### Tech Stack

- **HTML5** - Structure and markup
- **CSS3** - Styling with glass morphism effects
- **JavaScript (ES6+)** - Core functionality
- **Chrome Extension APIs** - Storage, Tabs, Bookmarks
- **Manifest V3** - Latest Chrome extension standard

### Prerequisites

- Google Chrome (v88 or higher)
- Basic knowledge of HTML/CSS/JavaScript
- Text editor (VS Code recommended)

### Project Structure

```
Main/
├── manifest.json           # Extension configuration
├── newtab.html            # Main UI structure (812 lines)
├── newtab.css             # Styles with glass effects (5,723 lines)
├── newtab.js              # Core functionality (5,287 lines)
├── bg.js                  # Background service worker (273 lines)
├── README.md              # This file
├── SUBMISSION_GUIDE.md    # Chrome Web Store guide
├── icons/                 # Extension icons
│   ├── icon16.png
│   ├── icon32.png
│   ├── icon48.png
│   ├── icon128.png
│   └── icon.json
├── assets/                # Background images & resources
└── _metadata/             # Chrome metadata
    ├── computed_hashes.json
    └── verified_contents.json
```

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/the-abhishekroy/glasstab.git
   cd glasstab/Main
   ```

2. **Load in Chrome**
   - Open `chrome://extensions/`
   - Enable "Developer mode"
   - Click "Load unpacked"
   - Select the `Main` folder

3. **Make changes**
   - Edit HTML/CSS/JS files
   - Click the refresh icon in `chrome://extensions/` to reload
   - Open new tab to test changes

4. **Testing**
   - Test all widgets functionality
   - Test both light and dark themes
   - Test on different screen sizes
   - Verify data persistence (localStorage)

### Key Files Explained

#### `manifest.json`
Extension metadata and permissions. Manifest V3 compliant.

#### `newtab.html`
Main UI structure including:
- Search widget (lines 155-170)
- Dashboard grid layout
- All widget containers
- Sidebar navigation
- About Developer modal (lines 750-809)

#### `newtab.css`
Complete styling system:
- CSS variables for theming (lines 28-70)
- Glass morphism effects
- Grid layout (3-column: 420px | 1fr | 420px)
- Widget positioning and styling
- Responsive design breakpoints
- Animations and transitions

#### `newtab.js`
Core functionality:
- Search engine management
- Widget initialization
- Bookmarks handling
- Weather API integration
- Drag & drop system
- Theme switching
- Local storage management
- About Developer modal (lines 3084-3109)

#### `bg.js`
Background service worker:
- Bookmark management
- Default groups initialization
- Context menu handlers

---

## 🎨 Customization Guide

### Changing Colors

Edit CSS variables in `newtab.css` (lines 28-70):

```css
body.dark {
  --text: rgba(255,255,255,0.92);
  --card-bg: rgba(255,255,255,0.10);
  --card-br: rgba(255,255,255,0.16);
  /* Modify these for custom colors */
}
```

### Adding New Search Engines

Edit the search engines array in `newtab.js`:

```javascript
const searchEngines = [
  { name: 'Your Engine', url: 'https://example.com/search?q=' },
  // Add your custom search engine
];
```

### Adding New Google Apps

Edit `newtab.html` Google Apps section:

```html
<a href="https://app.google.com" class="gapp-item" title="App Name">
  <svg><!-- Your SVG icon --></svg>
  <span>App Name</span>
</a>
```

### Modifying Widget Layout

The dashboard uses CSS Grid. Modify in `newtab.css`:

```css
#dashboard {
  display: grid;
  grid-template-columns: 420px 1fr 420px;
  gap: 24px;
}
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Reporting Bugs

1. Check if the bug is already reported in [Issues](https://github.com/the-abhishekroy/glasstab/issues)
2. Create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable
   - Chrome version

### Suggesting Features

1. Open an issue with the "enhancement" label
2. Describe the feature and its benefits
3. Provide mockups/examples if possible

### Submitting Pull Requests

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow existing code style
- Comment complex logic
- Test thoroughly before submitting
- Update documentation if needed
- Keep commits atomic and well-described

---

## 🗺️ Roadmap

Planned features for future releases:

- [ ] **v1.1.0**
  - Notes widget with rich text
  - Pomodoro timer
  - Quick calculator
  - Multiple theme presets

- [ ] **v1.2.0**
  - Cloud sync (optional)
  - Import/export settings
  - More widget options
  - Advanced customization panel

- [ ] **v2.0.0**
  - Firefox support
  - Widget marketplace
  - Custom widget API
  - Advanced animations

---

## 📋 Chrome Web Store Submission

See [SUBMISSION_GUIDE.md](SUBMISSION_GUIDE.md) for detailed instructions on:
- Preparing files for submission
- Creating store listing
- Writing compelling descriptions
- Adding screenshots and promotional images
- Handling the review process

---

## 🐛 Known Issues

- Weather widget requires location permission on first use
- Some custom background videos may affect performance
- Drag & drop may be laggy on lower-end devices

See [Issues](https://github.com/the-abhishekroy/glasstab/issues) for the full list.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 Abhishek Roy

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Acknowledgments

- Glass morphism design inspiration from modern UI trends
- Weather data from OpenWeatherMap API
- Map integration using OpenStreetMap
- Icons and SVGs from various open-source projects
- Chrome Extension documentation from Google

---

## 📞 Contact & Support

<div align="center">

**Developed with ❤️ by Abhishek Roy**

[![GitHub](https://img.shields.io/badge/GitHub-the--abhishekroy-181717?style=for-the-badge&logo=github)](https://github.com/the-abhishekroy/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-theabhishekroy-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/theabhishekroy/)
[![Instagram](https://img.shields.io/badge/Instagram-_abhishekkroy-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/_abhishekkroy/)

[![Email](https://img.shields.io/badge/Email-the.abhishekkroy@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:the.abhishekkroy@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-+91_7001286115-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/917001286115)
[![PayPal](https://img.shields.io/badge/PayPal-Support-00457C?style=for-the-badge&logo=paypal)](https://www.paypal.com/paypalme/theabhishekroy)

**Found a bug?** [Open an issue](https://github.com/the-abhishekroy/glasstab/issues)  
**Have a question?** [Start a discussion](https://github.com/the-abhishekroy/glasstab/discussions)  
**Love GlassTab?** Give it a ⭐ on [GitHub](https://github.com/the-abhishekroy/glasstab)!

</div>

---

## 📊 Stats

![GitHub Stars](https://img.shields.io/github/stars/the-abhishekroy/glasstab?style=social)
![GitHub Forks](https://img.shields.io/github/forks/the-abhishekroy/glasstab?style=social)
![GitHub Issues](https://img.shields.io/github/issues/the-abhishekroy/glasstab)
![GitHub Pull Requests](https://img.shields.io/github/issues-pr/the-abhishekroy/glasstab)

---

<div align="center">

### ⭐ Star this repository if you find it helpful!

**GlassTab v1.0.0** | Last Updated: February 2026

Made with ❤️ using HTML, CSS & JavaScript

</div>
