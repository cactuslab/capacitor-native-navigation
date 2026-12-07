# capacitor-native-navigation-history

## 7.0.0

### Major Changes

- df81a16: Require Capacitor 6, and install the iOS plugin with Swift Package Manager instead of CocoaPods

  The iOS plugin now ships a `Package.swift` and no podspec. Apps must use Swift
  Package Manager. In apps that still use CocoaPods, `pod install` fails because
  the plugin has no podspec.

  The plugin now registers through `CAPBridgedPlugin` in Swift, which requires
  Capacitor 6 or later. The `@capacitor/core` peer dependency is now `>=6` in all
  packages.

### Patch Changes

- 9aa39d5: Accept React 19 and React Router 7 as peer dependencies, alongside React 18 and React Router 6. The packages are already built and run against them in the example app, but the peer ranges only allowed React 18 and React Router 6, so `npm install` into a React 19 app failed with `ERESOLVE`.
- Updated dependencies [df81a16]
  - capacitor-native-navigation@0.14.0

## 6.4.3

### Patch Changes

- Updated dependencies [7554a3a]
- Updated dependencies [4fe086c]
- Updated dependencies [2aac102]
- Updated dependencies [d284da4]
- Updated dependencies [960f2f7]
- Updated dependencies [8d59dd6]
- Updated dependencies [11ed9d3]
- Updated dependencies [d5370ee]
- Updated dependencies [2900980]
- Updated dependencies [4bae739]
- Updated dependencies [3b0ad26]
- Updated dependencies [93e80b8]
- Updated dependencies [30487c0]
- Updated dependencies [49c6c51]
- Updated dependencies [c5bb825]
- Updated dependencies [9b649ef]
- Updated dependencies [59036a1]
  - capacitor-native-navigation@0.13.0

## 6.4.2

### Patch Changes

- Updated dependencies [3807ca9]
  - capacitor-native-navigation@0.12.1

## 6.4.1

### Patch Changes

- 36955a2: Fix `compareState` comparing object against itself instead of the other object
- 34ed3ed: Fix: prevent double `?` and `#` prefixes in `createHref`
- c006e82: Fix: handle async result of `NativeNavigation.pop()` in `go`/`goBack`
- 26dab37: Fix: copy listeners array before iterating in `FixedHistoryWrapper`
- Updated dependencies [06028f0]
- Updated dependencies [9ab9cc2]
- Updated dependencies [4f74a59]
- Updated dependencies [2ce3aa6]
- Updated dependencies [8f13b0b]
- Updated dependencies [abcdf1c]
- Updated dependencies [5d9ad98]
- Updated dependencies [74a8392]
- Updated dependencies [255e42f]
- Updated dependencies [8e9f41f]
- Updated dependencies [543dce3]
- Updated dependencies [708d089]
- Updated dependencies [79d2144]
- Updated dependencies [26d91bb]
- Updated dependencies [cfba1eb]
- Updated dependencies [cb6640e]
- Updated dependencies [37421db]
- Updated dependencies [a250fe2]
- Updated dependencies [c968383]
- Updated dependencies [01a3b10]
  - capacitor-native-navigation@0.12.0

## 6.4.0

### Minor Changes

- 17a7658: Update dependencies

### Patch Changes

- Updated dependencies [17a7658]
- Updated dependencies [2781b03]
  - capacitor-native-navigation@0.11.0

## 6.3.4

### Patch Changes

- Updated dependencies [68d43f2]
  - capacitor-native-navigation@0.10.2

## 6.3.3

### Patch Changes

- Updated dependencies [324bfee]
  - capacitor-native-navigation@0.10.1

## 6.3.2

### Patch Changes

- Updated dependencies [4c3e387]
- Updated dependencies [5fe2132]
- Updated dependencies [51710b7]
- Updated dependencies [d5d87b8]
- Updated dependencies [15aec09]
  - capacitor-native-navigation@0.10.0

## 6.3.1

### Patch Changes

- b667720: Update peer dependencies to be more lenient
- Updated dependencies [b667720]
- Updated dependencies [689da2c]
  - capacitor-native-navigation@0.9.1

## 6.3.0

### Minor Changes

- 4d4c694: Build to ES2020 so we don't output so many shims
- b16c1c9: No longer output IIFE

  We don't believe anyone needs to use IIFE versions of this library, and they're a pain to maintain with all these global names!

### Patch Changes

- 3316211: Upgrade dependencies
- Updated dependencies [4d4c694]
- Updated dependencies [b16c1c9]
- Updated dependencies [3316211]
  - capacitor-native-navigation@0.9.0

## 6.2.0

### Minor Changes

- 79e38e8: Rename packages from `@cactuslab` to no scope

### Patch Changes

- Updated dependencies [79e38e8]
  - capacitor-native-navigation@0.8.0

## 6.1.0

### Minor Changes

- 660661b: Rename ViewState to StateObject

### Patch Changes

- Updated dependencies [5385d2d]
- Updated dependencies [07e361a]
- Updated dependencies [42ec557]
- Updated dependencies [5d72bb2]
- Updated dependencies [bf30927]
- Updated dependencies [85ac89c]
- Updated dependencies [2b2f1f7]
- Updated dependencies [660661b]
  - capacitor-native-navigation@0.7.0

## 6.1.0-next.0

### Minor Changes

- 660661b: Rename ViewState to StateObject

### Patch Changes

- Updated dependencies [5385d2d]
- Updated dependencies [07e361a]
- Updated dependencies [42ec557]
- Updated dependencies [5d72bb2]
- Updated dependencies [bf30927]
- Updated dependencies [85ac89c]
- Updated dependencies [660661b]
  - capacitor-native-navigation@0.7.0-next.0

## 6.0.0

### Patch Changes

- Updated dependencies [aa9599f]
- Updated dependencies [ec8aadd]
- Updated dependencies [d88b6ce]
- Updated dependencies [c15bb76]
  - capacitor-native-navigation@0.6.0

## 5.0.0

### Patch Changes

- Updated dependencies [86e67e8]
- Updated dependencies [9842b3f]
- Updated dependencies [3a92a06]
- Updated dependencies [10fe5f1]
- Updated dependencies [991eceb]
  - capacitor-native-navigation@0.5.0

## 4.0.0

### Minor Changes

- ed67a32: Upgrade to Capacitor 5 and update other dependencies

### Patch Changes

- 2862c55: Capacitor: Fix peer dependency for Capacitor 5
- Updated dependencies [2862c55]
- Updated dependencies [f745451]
- Updated dependencies [bb4fc40]
- Updated dependencies [b6b815d]
- Updated dependencies [bc843cb]
- Updated dependencies [51cec3b]
- Updated dependencies [7bef20b]
- Updated dependencies [6c144ab]
- Updated dependencies [13a6e92]
- Updated dependencies [52b7329]
- Updated dependencies [ec75c6c]
- Updated dependencies [905e941]
- Updated dependencies [2d8d41d]
- Updated dependencies [72d857c]
- Updated dependencies [d0261dd]
- Updated dependencies [35f49ff]
- Updated dependencies [2add2a5]
- Updated dependencies [ed67a32]
- Updated dependencies [a83dd7e]
  - capacitor-native-navigation@0.4.0

## 3.0.0

### Patch Changes

- 815da46: Upgrade dependencies
- Updated dependencies [3f25211]
- Updated dependencies [e2706c1]
- Updated dependencies [f6b3925]
  - capacitor-native-navigation@0.3.0

## 2.0.0

### Patch Changes

- Updated dependencies [07a0376]
- Updated dependencies [e6ef6ea]
- Updated dependencies [c7971af]
  - capacitor-native-navigation@0.2.0

## 1.0.0

### Patch Changes

- Updated dependencies [c901c24]
- Updated dependencies [a0a7df3]
- Updated dependencies [cf84e19]
  - capacitor-native-navigation@0.1.0

## 0.0.8

### Patch Changes

- Updated dependencies [65565e2]
- Updated dependencies [740123c]
  - capacitor-native-navigation@0.0.8

## 0.0.7

### Patch Changes

- 477dbd8: Improve error reporting
- Updated dependencies [1056118]
- Updated dependencies [8a817cd]
- Updated dependencies [fa55c7a]
- Updated dependencies [da0bb70]
- Updated dependencies [fade427]
- Updated dependencies [edc92bf]
- Updated dependencies [4f61d1c]
- Updated dependencies [304ab7a]
- Updated dependencies [2cef744]
- Updated dependencies [5959ada]
- Updated dependencies [718edfe]
- Updated dependencies [99b56d7]
- Updated dependencies [35fd1ce]
  - capacitor-native-navigation@0.0.7

## 0.0.6

### Patch Changes

- Updated dependencies [d45530c]
- Updated dependencies [e1abe83]
  - capacitor-native-navigation@0.0.6

## 0.0.5

### Patch Changes

- 97c7913: Fix root push / replace
- Updated dependencies [51ca1de]
- Updated dependencies [fb4fec9]
  - capacitor-native-navigation@0.0.5

## 0.0.4

### Patch Changes

- Updated dependencies [f8ef128]
- Updated dependencies [e66a5a7]
- Updated dependencies [33377b1]
- Updated dependencies [258b8cc]
  - capacitor-native-navigation@0.0.4

## 0.0.3

### Patch Changes

- ff0779e: Change get() method to return more contextual information
- 30b0b52: Add options for navigation decider about how to treat root level
- efb9b90: FixedHistoryWrapper adapted to support new replace semantics
- 324870c: Change PushMode from an enum to a string literal
- Updated dependencies [7148148]
- Updated dependencies [08188df]
- Updated dependencies [a035895]
- Updated dependencies [7395386]
- Updated dependencies [06493e9]
- Updated dependencies [2e34b18]
- Updated dependencies [5654446]
- Updated dependencies [00c33e8]
- Updated dependencies [5c463f7]
- Updated dependencies [b877369]
- Updated dependencies [ff0779e]
- Updated dependencies [881a70e]
- Updated dependencies [be55f83]
- Updated dependencies [e739c20]
- Updated dependencies [6981173]
- Updated dependencies [92bfc86]
- Updated dependencies [324870c]
  - capacitor-native-navigation@0.0.3

## 0.0.2

### Patch Changes

- Updated dependencies [d8075be]
  - capacitor-native-navigation@0.0.2
