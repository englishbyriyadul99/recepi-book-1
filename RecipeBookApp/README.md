# 📖 Recipe Book Android App

A beautiful, offline Android app for browsing and viewing recipes. Built with HTML/CSS/JavaScript wrapped in Android WebView for a native-like experience.

## ✨ Features

- 🍽️ **6 Professional Recipes** - Ribeye Steak, Burgers, Pasta, Chicken, Salmon, Tiramisu
- 📱 **Offline Support** - Works completely without internet
- 🌍 **Bilingual** - English & Arabic recipe names and descriptions
- 🎨 **Beautiful UI** - Dark theme with smooth animations
- 📋 **Detailed Instructions** - Ingredients, cooking steps, prices
- ⚡ **Fast & Lightweight** - Minimal app size
- 🔄 **Easy to Customize** - Add your own recipes easily

## 📲 Screenshots

- Menu navigation with smooth sidebar
- Recipe grid view
- Detailed recipe cards with ingredients and instructions
- Responsive design for all phone sizes

## 🏗️ Technology Stack

- **Language**: Kotlin + HTML/CSS/JavaScript
- **Build System**: Gradle
- **Target API**: Android 7.0+ (API 24+)
- **UI Framework**: Android WebView

## 📋 Project Structure

```
RecipeBookApp/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── assets/
│   │       │   └── recipe_book_UI.html    ← Your recipes
│   │       ├── java/
│   │       │   └── MainActivity.kt        ← App launcher
│   │       └── res/
│   │           ├── layout/
│   │           │   └── activity_main.xml
│   │           └── values/
│   │               ├── colors.xml
│   │               ├── strings.xml
│   │               └── themes.xml
│   └── build.gradle
├── build.gradle
└── settings.gradle
```

## 🚀 Quick Start

### Prerequisites
- Android Studio (any recent version)
- Android SDK 24+ (Android 7.0+)
- 5GB free disk space

### Steps to Build

1. **Clone the repository**
   ```bash
   git clone https://github.com/englishbyriyadul99/recepi-book.git
   cd recepi-book
   ```

2. **Open in Android Studio**
   - Launch Android Studio
   - File → Open
   - Select the `RecipeBookApp` folder
   - Wait for Gradle sync

3. **Build & Run**
   - Click **Run** (or press Shift+F10)
   - Select your device (emulator or physical phone)
   - App will launch automatically

4. **Create APK** (to share/install)
   - Build → Build Bundle(s)/APK(s) → Build APK(s)
   - APK file created in: `app/build/outputs/apk/debug/`

## 📱 Installation

### On Physical Device
1. Connect Android phone via USB
2. Enable Developer Mode (Settings → About Phone → tap Build Number 7 times)
3. Enable USB Debugging (Settings → Developer Options → USB Debugging)
4. Android Studio auto-detects device
5. Click Run → Select device → Install

### On Emulator
1. Tools → Device Manager → Create Device
2. Select Pixel 4 (or any model)
3. Download system image (Android 14 recommended)
4. Click Play to start emulator
5. Run → Select emulator → Launch

## 🛠️ Customization

### Add More Recipes
1. Edit `app/src/main/assets/recipe_book_UI.html`
2. Find the last recipe section
3. Copy and paste it
4. Update: ID, title, category, ingredients, steps
5. Rebuild the app

### Change App Name
1. Edit `app/src/main/res/values/strings.xml`
2. Change: `<string name="app_name">Recipe Book</string>`
3. Rebuild

### Modify Colors
1. Edit `app/src/main/res/values/colors.xml`
2. Update color hex codes
3. Rebuild

### Change App Icon
1. Right-click `app` → New → Image Asset
2. Upload PNG image
3. Name it and finish
4. Rebuild

## 📊 App Details

| Property | Value |
|----------|-------|
| Package Name | `com.example.recipebook` |
| Min SDK | 24 (Android 7.0) |
| Target SDK | 34 (Android 14) |
| Language | Kotlin |
| License | MIT |

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Gradle sync fails | File → Invalidate Caches → Restart Studio |
| SDK not found | Tools → SDK Manager → Install API 34 |
| Device not found | Check USB Debugging is ON + re-plug cable |
| Build fails | Clean Project → Rebuild |
| App crashes | Check logcat at bottom of Studio |

## 📚 File Descriptions

- **MainActivity.kt** - Main app launcher, loads HTML file
- **recipe_book_UI.html** - All recipes and UI code
- **activity_main.xml** - Layout definition (WebView)
- **colors.xml** - Color scheme
- **build.gradle** - Dependencies and build config
- **AndroidManifest.xml** - App permissions and configuration

## 🎯 Future Enhancements

- [ ] Add search functionality
- [ ] Add favorite recipes feature
- [ ] Add rating system
- [ ] Add shopping list generator
- [ ] Add nutrition information
- [ ] Add recipe timer
- [ ] Sync with cloud
- [ ] Multiple recipe categories

## 📝 Recipes Included

1. **Ribeye Steak** (65 SR) - Prime beef with garlic butter
2. **Smash Glaze Burger** (28 SR) - Crispy patty with special sauce
3. **Fettuccine Truffle** (45 SR) - Silky pasta with black truffle
4. **Grilled Chicken** (32 SR) - Herb marinated perfection
5. **Salmon Ceviche** (38 SR) - Fresh citrus-cured salmon
6. **French Toast Tiramisu** (40 SR) - Decadent dessert

## 👨‍💻 Developer

**RM Riyadul**
- Professional Chef & App Developer
- Specialized in kitchen operations and menu development
- Location: Riyadh, Saudi Arabia

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For issues, questions, or suggestions:
- Open an Issue on GitHub
- Check existing issues first
- Provide detailed error messages and screenshots

## ⭐ Show Your Support

If you find this project helpful, please:
- Star the repository ⭐
- Share with friends 👥
- Contribute improvements 🚀

---

**Made with ❤️ for food lovers and Android developers**

Last Updated: May 2026
