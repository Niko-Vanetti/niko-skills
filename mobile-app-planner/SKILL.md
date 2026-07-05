---
name: mobile-app-planner
description: "Mobile App Planner. Plan, architect, and guide development of mobile apps using React Native, Expo, or native iOS/Android patterns. Usar cuando: Use when planning, designing, or building mobile apps for iOS and Android."
---

# Mobile App Planner

## Purpose
Plan, architect, and guide development of mobile apps using React Native, Expo, or native iOS/Android patterns.

## Trigger
Use when planning, designing, or building mobile apps for iOS and Android.

## Behavior

### Tech Stack Decision
```
Expo (React Native) — recommended for most apps
  Pros: One codebase, fast development, OTA updates, large ecosystem
  Cons: Some native features need custom modules
  Best for: Most B2C and B2B apps

React Native CLI — more control
  Pros: Full native module access, custom native code
  Cons: Complex setup, slower iteration
  Best for: Performance-critical apps, complex native features

Flutter (Dart)
  Pros: Great performance, consistent UI across platforms
  Cons: Different language (Dart), smaller ecosystem
  Best for: Apps needing pixel-perfect custom UI

Native (Swift/Kotlin)
  Pros: Best performance, full platform access
  Cons: Two codebases, 2x resources
  Best for: AR/VR, hardware-intensive apps
```

### Expo Project Structure
```
app/
  (tabs)/
    index.tsx       ← Home tab
    explore.tsx     ← Second tab
    _layout.tsx     ← Tab navigator config
  [slug].tsx        ← Dynamic route
  +not-found.tsx    ← 404
  _layout.tsx       ← Root layout (auth gates, providers)

components/
  ui/               ← Generic UI components
  [Feature]/        ← Feature-specific components

hooks/              ← Custom hooks
stores/             ← Zustand state
services/           ← API calls
constants/          ← Colors, sizes, config
```

### Navigation (Expo Router)
```tsx
import { Link, router } from "expo-router";

// Declarative navigation
<Link href="/profile/123">View Profile</Link>

// Programmatic navigation
router.push("/settings");
router.replace("/login"); // Can't go back
router.back();

// With params
router.push({ pathname: "/product/[id]", params: { id: "abc" } });

// Get params
import { useLocalSearchParams } from "expo-router";
const { id } = useLocalSearchParams<{ id: string }>();
```

### Mobile-Specific Patterns
```tsx
// Platform-specific code
import { Platform } from "react-native";
const styles = { paddingTop: Platform.OS === "ios" ? 44 : 24 };

// Safe area (notch, home indicator)
import { SafeAreaView } from "react-native-safe-area-context";

// Keyboard avoiding
import { KeyboardAvoidingView } from "react-native";
<KeyboardAvoidingView behavior={Platform.OS === "ios" ? "padding" : "height"}>

// Haptic feedback
import * as Haptics from "expo-haptics";
await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium);
```

### App Store Checklist
- [ ] App icon (1024x1024 for iOS, adaptive for Android)
- [ ] Splash screen
- [ ] Privacy policy URL
- [ ] App Store screenshots (6.7", 5.5" for iOS)
- [ ] Age rating questionnaire filled
- [ ] Push notification permissions flow
- [ ] Deep link / universal link configuration

## Rules
- Design for 60fps scrolling — avoid heavy computations in render
- Test on real devices, not just simulators
- Handle network errors and offline states explicitly
- Use `FlatList` not `map()` for lists > 20 items
