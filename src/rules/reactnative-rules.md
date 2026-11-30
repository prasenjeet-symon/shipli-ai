# React Native Best Practices & Guidelines

## Architecture & State Management
- Prefer functional components and hooks (`useState`, `useEffect`, `useMemo`, `useCallback`) over class components.
- Choose a scalable state management solution appropriate for app complexity (e.g., Redux Toolkit, Zustand, React Context, MobX, TanStack Query).
- Separate business logic from UI components via custom hooks or services.
- Ensure proper cleanup in `useEffect` returns to prevent memory leaks (e.g., subscription unsubscriptions, timer clearances).

## Performance & Optimization
- Use `FlatList` or `SectionList` with proper `keyExtractor`, `getItemLayout`, and `maxToRenderPerBatch` for long or virtualized lists rather than mapping over arrays in a `ScrollView`.
- Memoize expensive computations with `useMemo` and stable callbacks with `useCallback` to prevent unnecessary child re-renders.
- Avoid inline object/array creation in render props and frequently rendered components.
- Optimize images using proper sizing, caching libraries (e.g., `react-native-fast-image`), and WebP formats.

## Navigation & Routing
- Use robust and typed navigation libraries such as React Navigation or Expo Router.
- Handle deep linking and universal links correctly on both iOS and Android.
- Manage nested navigators cleanly and avoid deep navigation stacks that trap users or degrade performance.

## Native Modules & Bridge
- Minimize heavy synchronous calls across the React Native bridge.
- Ensure native modules and TurboModules handle errors gracefully and throw meaningful exceptions.
- Verify that permissions required by native modules are declared in `Info.plist` (iOS) and `AndroidManifest.xml` (Android) with clear usage descriptions.

## Security
- Never hardcode API keys, secrets, or sensitive tokens in JavaScript/TypeScript bundle files.
- Store sensitive tokens securely using `react-native-secure-storage` or Keychain/Keystore wrappers rather than `AsyncStorage`.
- Ensure secure network communication with enforced HTTPS and proper SSL pinning where high security is required.
- Beware of dynamic code loading and OTA update mechanisms (e.g., CodePush) against platform store policies.