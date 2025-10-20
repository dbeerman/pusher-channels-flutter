# Contributing to Pusher Channels Flutter

Thank you for your interest in contributing to the Pusher Channels Flutter plugin! This document provides standard operating procedures (SOP) for contributing to this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Development Setup](#development-setup)
- [Development Workflow](#development-workflow)
  - [Making Changes](#making-changes)
  - [Code Style](#code-style)
  - [Testing](#testing)
  - [Building](#building)
- [Submitting Changes](#submitting-changes)
  - [Pull Request Process](#pull-request-process)
  - [Commit Message Guidelines](#commit-message-guidelines)
- [Release Process](#release-process)
- [Getting Help](#getting-help)

## Code of Conduct

This project follows the Pusher Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to support@pusher.com.

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Flutter SDK** (version 3.0.5 or higher)
  - Download from [flutter.dev](https://flutter.dev/docs/get-started/install)
- **Dart SDK** (version 2.12.0 or higher, included with Flutter)
- **Platform-specific tools:**
  - **For Android development:**
    - Android Studio or Android SDK
    - Java Development Kit (JDK) 11
  - **For iOS development:**
    - Xcode (latest stable version)
    - CocoaPods (`gem install cocoapods`)
  - **For Web development:**
    - Chrome browser (for testing)

### Development Setup

1. **Fork the repository**
   ```bash
   # Fork via GitHub UI, then clone your fork
   git clone https://github.com/YOUR_USERNAME/pusher-channels-flutter.git
   cd pusher-channels-flutter
   ```

2. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/pusher/pusher-channels-flutter.git
   ```

3. **Install dependencies**
   ```bash
   flutter pub get
   ```

4. **Setup platform-specific dependencies**

   **iOS:**
   ```bash
   cd example/ios
   pod install
   cd ../..
   ```

   **Web:**
   Ensure pusher-js is included in `example/web/index.html`:
   ```html
   <script src="https://js.pusher.com/7.0/pusher.min.js"></script>
   ```

## Development Workflow

### Making Changes

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or for bug fixes
   git checkout -b fix/bug-description
   ```

2. **Keep your branch up to date**
   ```bash
   git fetch upstream
   git rebase upstream/master
   ```

3. **Make your changes**
   - Write clean, maintainable code
   - Follow existing code patterns and style
   - Add or update tests as needed
   - Update documentation if required

### Code Style

- Follow [Effective Dart](https://dart.dev/guides/language/effective-dart) guidelines
- Use the project's `analysis_options.yaml` for linting rules
- Run the analyzer before committing:
  ```bash
  flutter analyze
  ```
- Format your code:
  ```bash
  flutter format .
  ```

### Testing

Currently, this project uses the example app for testing. Future test infrastructure may be added.

**Manual Testing Steps:**

1. **Test on Android**
   ```bash
   cd example
   flutter run -d android
   ```

2. **Test on iOS**
   ```bash
   cd example
   flutter run -d ios
   ```

3. **Test on Web**
   ```bash
   cd example
   flutter run -d chrome
   ```

4. **Verify all platforms**
   - Test connection to Pusher servers
   - Test subscribing to channels (public, private, presence, encrypted)
   - Test receiving events
   - Test triggering client events
   - Test reconnection scenarios

### Building

**Build Android APK:**
```bash
cd example
flutter build apk
flutter build appbundle
```

**Build iOS (no codesign):**
```bash
cd example
flutter build ios --release --no-codesign
```

**Build Web:**
```bash
cd example
flutter build web
```

## Submitting Changes

### Pull Request Process

1. **Ensure your code passes all checks**
   ```bash
   flutter analyze
   flutter format .
   ```

2. **Update CHANGELOG.md**
   Add an entry at the top of CHANGELOG.md describing your change:
   ```markdown
   * [ADDED/CHANGED/FIXED] Description of your change
   ```
   Use these prefixes:
   - `[ADDED]` - New features
   - `[CHANGED]` - Changes in existing functionality
   - `[FIXED]` - Bug fixes
   - `[BREAKING CHANGE]` - Breaking changes

3. **Push your changes**
   ```bash
   git push origin feature/your-feature-name
   ```

4. **Create a Pull Request**
   - Go to your fork on GitHub
   - Click "New Pull Request"
   - Select your feature branch
   - Fill out the pull request template:
     - Add a clear description of your changes
     - Reference any related issues
     - Include the CHANGELOG entry

5. **Address review feedback**
   - Respond to comments
   - Make requested changes
   - Push updates to the same branch

6. **Wait for CI checks**
   - All CI checks must pass before merging
   - CI runs: analyze, build-android, build-ios, build-web

### Commit Message Guidelines

- Use clear and descriptive commit messages
- Start with a verb in the imperative mood (e.g., "Add", "Fix", "Update")
- Keep the first line under 72 characters
- Add more details in the body if needed

**Examples:**
```
Add support for custom authorizers

This commit adds the ability to provide custom authorization
logic through the onAuthorizer callback.

Fixes #123
```

```
Fix reconnection issue on iOS

Updates PusherSwift dependency to resolve reconnection
problems when WebSocket encounters POSIX errors.
```

## Release Process

**Note:** Releases are managed by the Pusher team. This section is for informational purposes.

1. **Version Update**
   - Update version in `pubspec.yaml`
   - Update `CHANGELOG.md` with release notes

2. **Create Release Commit**
   ```bash
   git add pubspec.yaml CHANGELOG.md
   git commit -m "Release v2.x.x"
   git push origin master
   ```

3. **Automated Publishing**
   - GitHub Actions automatically publishes to pub.dev when changes are pushed to master
   - A new GitHub release is created with the changelog
   - The release is tagged as `vX.Y.Z`

## Getting Help

- **Issues:** Report bugs or request features via [GitHub Issues](https://github.com/pusher/pusher-channels-flutter/issues)
- **Documentation:** Check the [README](README.md) for usage instructions
- **Support:** Contact Pusher support at support@pusher.com
- **Community:** Join the Pusher community on [Twitter](https://twitter.com/Pusher)

## Additional Resources

- [Pusher Channels Documentation](https://pusher.com/docs/channels)
- [Flutter Documentation](https://flutter.dev/docs)
- [Effective Dart Style Guide](https://dart.dev/guides/language/effective-dart)
- [Pusher Channels Protocol](https://pusher.com/docs/channels/library_auth_reference/pusher-websockets-protocol)

---

Thank you for contributing to Pusher Channels Flutter! 🚀
