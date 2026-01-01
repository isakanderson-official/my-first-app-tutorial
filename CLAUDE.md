# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Expo React Native application created with `create-expo-app`. It uses:
- **Expo SDK 54** with React Native 0.81.5 and React 19.1.0
- **expo-router** (v6) for file-based navigation
- **TypeScript** with strict mode enabled
- React's new architecture enabled (`newArchEnabled: true`)
- Experimental features: typed routes and React Compiler

## Development Commands

```bash
# Start development server
npm start
# or
npx expo start

# Run on specific platforms
npm run android          # Android device/emulator
npm run ios             # iOS simulator
npm run web             # Web browser

# Linting
npm run lint            # Run ESLint

# Reset project to blank template
npm run reset-project   # Moves starter code to app-example/
```

## Architecture

### File-Based Routing (expo-router)

The app uses expo-router's file-based routing system located in the `app/` directory:

- `app/_layout.tsx` - Root layout that wraps the entire app with ThemeProvider and Stack navigator
  - Uses `unstable_settings.anchor: '(tabs)'` to set initial route
  - Configures two screens: `(tabs)` group and `modal`
- `app/(tabs)/_layout.tsx` - Tab bar layout with bottom tabs navigation
  - Two tabs: "Home" (`index`) and "Explore" (`explore`)
  - Uses custom `HapticTab` component for tab buttons with haptic feedback
- `app/(tabs)/index.tsx` - Home screen
- `app/(tabs)/explore.tsx` - Explore screen
- `app/modal.tsx` - Modal screen accessible via navigation

Route groups use parentheses `(tabs)` to organize routes without adding path segments.

### Theming System

The app supports light/dark mode with a structured theming approach:

- **Theme constants**: `constants/theme.ts` exports `Colors` and `Fonts` objects
  - `Colors.light` and `Colors.dark` define color tokens (text, background, tint, icon, etc.)
  - `Fonts` provides platform-specific font families (iOS, web, default)

- **Theme detection**: `hooks/use-color-scheme.ts` and `hooks/use-color-scheme.web.ts`
  - Platform-specific hooks for detecting system color scheme

- **Theme consumption**: `hooks/use-theme-color.ts`
  - Custom hook to get appropriate color based on current theme

- **Themed components**: `components/themed-text.tsx` and `components/themed-view.tsx`
  - Wrapper components that automatically adapt to current theme
  - Accept optional `lightColor` and `darkColor` props for custom theming

### Cross-Platform Icon System

The app uses `IconSymbol` component (`components/ui/icon-symbol.tsx` and `icon-symbol.ios.tsx`):

- iOS: Uses native SF Symbols via `expo-symbols` for optimal performance
- Android/Web: Falls back to Material Icons from `@expo/vector-icons`
- Icon names are based on SF Symbols and require manual mapping in `MAPPING` object

When adding new icons:
1. Use SF Symbol name as the key
2. Map to corresponding Material Icon name
3. Update both platform-specific files if needed

### Path Aliases

TypeScript is configured with `@/*` path alias pointing to root directory:
```typescript
import { Colors } from '@/constants/theme';
import { useColorScheme } from '@/hooks/use-color-scheme';
```

## Platform Configuration

- **iOS**: Bundle identifier is `com.my-first-app`, supports tablets
- **Android**: Edge-to-edge mode enabled, predictive back gesture disabled
- **Web**: Static output mode for deployment

## Project Structure

```
app/              # File-based routes (expo-router)
components/       # Reusable UI components
  ui/            # Platform-specific UI primitives
constants/        # Theme constants and configuration
hooks/            # Custom React hooks (platform-specific variants)
assets/           # Images, fonts, and other static resources
scripts/          # Utility scripts (e.g., reset-project.js)
```
