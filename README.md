# GamePlan Mobile Wrapper

A simple mobile app wrapper for the GamePlan Next.js application using Capacitor. This creates native iOS and Android apps that load your existing web application in a WebView container.

## 🏗️ Architecture Overview

This mobile wrapper uses a **WebView-based approach** that:

1. **Preserves SSR & API Routes**: Your Next.js app continues to run on the server with full SSR and API route functionality
2. **Native WebView Container**: The mobile app is essentially a native container that loads your hosted web app
3. **Zero Refactoring**: No changes needed to your existing Next.js codebase architecture

```
┌─────────────────────────────────────────┐
│           Mobile App (iOS/Android)       │
│  ┌─────────────────────────────────────┐ │
│  │          Native Container           │ │
│  │  ┌─────────────────────────────────┐│ │
│  │  │        WebView                  ││ │
│  │  │  ┌─────────────────────────────┐││ │
│  │  │  │    Your Next.js App         │││ │
│  │  │  │   (Hosted on Server)        │││ │
│  │  │  │                             │││ │
│  │  │  │  • SSR ✅                   │││ │
│  │  │  │  • API Routes ✅            │││ │
│  │  │  │  • Database ✅              │││ │
│  │  │  │  • Authentication ✅        │││ │
│  │  │  └─────────────────────────────┘││ │
│  │  └─────────────────────────────────┘│ │
│  └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

## 📁 Project Structure

### Files Included in Repository

```
mobile-wrapper/
├── .gitignore               # Git ignore rules
├── README.md               # This documentation
├── package.json            # Dependencies and scripts
├── yarn.lock              # Yarn dependency lock file
├── capacitor.config.json  # Capacitor configuration
├── www/                   # Web assets (fallback page)
│   └── index.html        # Simple fallback page
├── ios/                  # iOS native project source
│   ├── .gitignore        # iOS-specific gitignore
│   └── App/
│       ├── Podfile       # CocoaPods configuration
│       ├── AppDelegate.swift
│       ├── Info.plist
│       ├── Assets.xcassets/  # App icons and splash screens
│       └── Base.lproj/   # Storyboards
└── android/              # Android native project source
    ├── .gitignore        # Android-specific gitignore
    ├── app/.gitignore    # App-specific gitignore
    ├── build.gradle      # Root build configuration
    ├── settings.gradle   # Project settings
    ├── gradle.properties  # Gradle properties
    ├── gradlew           # Gradle wrapper script
    └── app/
        ├── build.gradle  # App build configuration
        ├── proguard-rules.pro
        └── src/main/
            ├── AndroidManifest.xml
            ├── java/com/gameplan/mobile/MainActivity.java
            └── res/      # Android resources
```

### Files Generated Locally (Not in Repository)

These files are created when you run `yarn sync` and `pod install`:

- `ios/App/Pods/` - CocoaPods dependencies
- `ios/App/Podfile.lock` - CocoaPods lock file
- `ios/App/App.xcworkspace/xcuserdata/` - Xcode user data
- `android/.gradle/` - Gradle cache
- `android/app/build/` - Android build output
- `android/gradle/wrapper/gradle-wrapper.jar` - Gradle wrapper
- `node_modules/` - Node.js dependencies

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- Yarn
- Xcode (for iOS development)
- Android Studio (for Android development)

## 📱 Platform Setup

### iOS Development Setup

1. **Install Xcode**:
   - Download from Mac App Store (requires macOS)
   - Install Xcode Command Line Tools: `xcode-select --install`

2. **Install CocoaPods**:
   ```bash
   sudo gem install cocoapods
   # Or using Homebrew:
   brew install cocoapods
   ```

3. **Install iOS Dependencies**:
   ```bash
   cd ios/App
   pod install
   cd ../..
   ```

### Android Development Setup

1. **Install Android Studio**:
   - Download from [developer.android.com](https://developer.android.com/studio)
   - Install Android SDK (API level 33+ recommended)
   - Install Android SDK Build-Tools

2. **Set Environment Variables**:
   ```bash
   # Add to your ~/.zshrc or ~/.bash_profile
   export ANDROID_HOME=$HOME/Library/Android/sdk
   export PATH=$PATH:$ANDROID_HOME/emulator
   export PATH=$PATH:$ANDROID_HOME/tools
   export PATH=$PATH:$ANDROID_HOME/tools/bin
   export PATH=$PATH:$ANDROID_HOME/platform-tools
   ```

3. **Accept Android Licenses**:
   ```bash
   $ANDROID_HOME/tools/bin/sdkmanager --licenses
   ```

4. **Create Android Virtual Device (AVD)**:
   - Open Android Studio
   - Go to Tools → AVD Manager
   - Create a new virtual device (recommended: Pixel 6, API 33)

## 🔄 After Cloning This Repository

When you clone this repository, you'll need to generate the native project files locally:

### 1. Install Dependencies

```bash
yarn install
```

### 2. Generate Native Projects

```bash
# This will create the missing native files and sync everything
yarn sync
```

This command will:
- Create `ios/App/Pods/` directory and install CocoaPods dependencies
- Generate Android build files and gradle wrapper
- Copy web assets to native projects
- Update native project configurations

### 3. Install Platform-Specific Dependencies

**For iOS:**
```bash
cd ios/App
pod install
cd ../..
```

**For Android:**
```bash
# Gradle wrapper will be generated automatically by yarn sync
# No additional steps needed
```

### 4. Configure Server URL

Update `capacitor.config.json` to point to your hosted Next.js app:

```json
{
  "server": {
    "url": "https://gameplan-nu.vercel.app/",
    "cleartext": true
  }
}
```

For local development:
```json
{
  "server": {
    "url": "http://localhost:3000",
    "cleartext": true
  }
}
```

### 5. Open in Native IDEs

**For iOS:**
```bash
yarn ios
```

**For Android:**
```bash
yarn android
```

## 📱 Available Scripts

- `yarn ios` - Open iOS project in Xcode
- `yarn android` - Open Android project in Android Studio
- `yarn sync` - Sync web assets with native projects
- `yarn build:ios` - Sync and open iOS project
- `yarn build:android` - Sync and open Android project

## 🔧 Configuration

### App Settings

The app is configured with:

- **App ID**: `com.gameplan.mobile`
- **App Name**: `GamePlanMobile`
- **Splash Screen**: 2-second branded splash with GamePlan colors
- **Server URL**: Points to your deployed Next.js app

### Customization

You can customize the app by editing:

- **`capacitor.config.json`**: App settings, server URL, splash screen
- **`ios/App/App/Assets.xcassets/`**: iOS app icons and splash screens
- **`android/app/src/main/res/`**: Android app icons and splash screens

## 🎯 Key Benefits

### ✅ Preserved Functionality
- **SSR**: Server-side rendering works exactly as before
- **API Routes**: All your existing API endpoints remain functional
- **Database**: Full database access through your server
- **Authentication**: Existing auth flows work seamlessly
- **SEO**: Search engine optimization maintained

### ✅ Native App Experience
- **App Store Distribution**: Deploy to iOS App Store and Google Play
- **Native Performance**: Native container performance
- **Offline Capability**: Can implement offline functionality
- **Push Notifications**: Can add native push notifications later

### ✅ Development Benefits
- **No Refactoring**: Existing codebase unchanged
- **Single Codebase**: One Next.js app for web and mobile
- **Rapid Development**: Leverage existing web development skills
- **Easy Updates**: App updates through your web deployment

## 🔄 Development Workflow

### Local Development
1. Start your Next.js app: `cd ../gameplan && yarn dev`
2. Configure `capacitor.config.json` to use `http://localhost:3000`
3. Run `yarn sync` and open native IDEs
4. Test on simulators/emulators

### Production Deployment
1. Deploy your Next.js app to production (Vercel, etc.)
2. Update `capacitor.config.json` with production URL
3. Build and deploy mobile apps through respective app stores

## 🛠️ Troubleshooting

### Common Issues

**CORS Issues**: Add your mobile app's origin to your Next.js CORS configuration.

**Local Network Access**: Ensure your mobile device/emulator can access your development server's network.

**Build Errors**: Run `yarn sync` after making configuration changes.

### iOS Specific
- Ensure Xcode is installed and updated
- Run `pod install` in `ios/App/` if you encounter CocoaPods issues

### Android Specific
- Ensure Android Studio is installed with SDK
- Check that Android emulator or device is properly configured

## 🔒 Security Considerations

- Use HTTPS for production deployments
- Implement proper authentication
- Follow mobile app security best practices
- Validate all data from your web app

## 📈 Performance Tips

- Optimize your Next.js app for mobile viewports
- Use lazy loading for heavy components
- Implement proper caching strategies
- Consider offline functionality for critical features

---

This mobile wrapper provides a simple way to distribute your GamePlan web application as native mobile apps while preserving all existing functionality and requiring zero changes to your Next.js codebase.