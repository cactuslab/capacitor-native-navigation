# capacitor-native-navigation-react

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

- ba74470: React: copy stylesheet rules into new windows through the DOM

  Emotion, which styles MUI and react-select, adds its rules with `insertRule` in
  production, so the `<style>` element it puts in the head stays empty. We copied
  those rules into each view window through the CSSOM of that window.

  That does not work. A window's `document.styleSheets` does not hold a `<style>`
  element we copied in until some time after we add it, so
  `findMatchingStyleSheet` returned nothing and the rules went nowhere. Rules
  added later hit the same problem and were lost for good, and the failed copies
  also produced `IndexSizeError` warnings, because we passed the rule index from
  the main window straight through to a copy that held fewer rules.

  The first view kept its styles. Every view after it lost all of them.

  We now copy the rules as text. `copyOfHeadNode` fills an empty `<style>` element
  from the rules it holds, and each new rule is added to the text of the copy
  instead of to its stylesheet. Rules are batched into a microtask, so a window
  parses its stylesheet once per task rather than once per rule. A stylesheet with
  no owner element no longer throws either.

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

- 6cd68f5: Fix `leafComponentAlias` and `updateLeafComponentAlias` to target the last (deepest) component in a stack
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
- a648a2c: Use react-jsx in TypeScript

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
- fd8354d: Fix missing export of NativeNavigationReact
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

- 5d72bb2: Add alias option to replace id for user-specified way to reference components

  This is because allowing the user to specify an actual component id was troublesome
  as it meant the id could be used to present, dismiss and then present again, which
  results in two different component models in the native code that share the same
  component id.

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

- 5d72bb2: Add alias option to replace id for user-specified way to reference components

  This is because allowing the user to specify an actual component id was troublesome
  as it meant the id could be used to present, dismiss and then present again, which
  results in two different component models in the native code that share the same
  component id.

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

- 63e89de: navigation: Fix issue where modal is closed natively and remove listener missed it
- 65b9585: Fix fault where a modal that never fired viewReady would never be dismissed
- Updated dependencies [aa9599f]
- Updated dependencies [ec8aadd]
- Updated dependencies [d88b6ce]
- Updated dependencies [c15bb76]
  - capacitor-native-navigation@0.6.0

## 5.0.0

### Minor Changes

- 90a909b: Add ViewUpdate as an optional parameter to `useNativeNavigationViewContext`

### Patch Changes

- Updated dependencies [86e67e8]
- Updated dependencies [9842b3f]
- Updated dependencies [3a92a06]
- Updated dependencies [10fe5f1]
- Updated dependencies [991eceb]
  - capacitor-native-navigation@0.5.0

## 4.1.0

### Minor Changes

- 4d7405b: Add open and onClose to NativeNavigationModal

### Patch Changes

- 136b67d: Catch errors from viewReady plugin call
- 7ea0af6: Context dismiss function doesn't require options
- Updated dependencies [f2c453a]
- Updated dependencies [8840a5b]
- Updated dependencies [58c59fa]
- Updated dependencies [0af59f1]
- Updated dependencies [209789b]
- Updated dependencies [a18842c]
  - capacitor-native-navigation@0.4.1

## 4.0.0

### Major Changes

- 4d741e8: Move NativeNavigationViews from native-navigation-react to native-navigation-react-router as NativeNavigationRouter
- ea64a47: Change to using React portals from roots.

  This is in order to be able to wrap contexts and providers around the whole application, as you would
  usually do in a React application using routing.

### Minor Changes

- cd866e4: NativeNavigationModel now supports context and fires viewReady correctly
- 02b0af8: Add debounce to NativeNavigationModal
- ed67a32: Upgrade to Capacitor 5 and update other dependencies

### Patch Changes

- 2862c55: Capacitor: Fix peer dependency for Capacitor 5
- d17babb: Add animated and cancellable to NativeNavigationModal
- 64a3844: native-navigation-modal: Handle native navigation api errors
- ad8cd03: Fix development remount fault in NativeNavigationModal
- 8cbf96b: Fire viewReady when NativeNavigationViews first mounts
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

## 3.1.0

### Minor Changes

- ebcc558: Add useNativeNavigationView hook to support portaling
- 7e78dd6: Add NativeNavigationModal component

### Patch Changes

- Updated dependencies [ad0c767]
- Updated dependencies [e0dc757]
  - capacitor-native-navigation@0.3.1

## 3.0.0

### Minor Changes

- 8eb7b84: Fix race condition when removing plugin listeners before the addListener Promise completes

### Patch Changes

- 815da46: Upgrade dependencies
- Updated dependencies [3f25211]
- Updated dependencies [e2706c1]
- Updated dependencies [f6b3925]
  - capacitor-native-navigation@0.3.0

## 2.0.0

### Minor Changes

- 1c09146: Context always wants ViewOptions

### Patch Changes

- Updated dependencies [07a0376]
- Updated dependencies [e6ef6ea]
- Updated dependencies [c7971af]
  - capacitor-native-navigation@0.2.0

## 1.0.0

### Minor Changes

- a0a7df3: Modal navigation support

### Patch Changes

- Updated dependencies [c901c24]
- Updated dependencies [a0a7df3]
- Updated dependencies [cf84e19]
  - capacitor-native-navigation@0.1.0

## 0.0.9

### Patch Changes

- da2dc51: Support copying CSSStyleSheet.insertRule actions between native windows to support Emotion in production
- Updated dependencies [65565e2]
- Updated dependencies [740123c]
  - capacitor-native-navigation@0.0.8

## 0.0.8

### Patch Changes

- 477dbd8: Improve error reporting
- 1b2463c: setOptions gets specific component id support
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

## 0.0.7

### Patch Changes

- Updated dependencies [d45530c]
- Updated dependencies [e1abe83]
  - capacitor-native-navigation@0.0.6

## 0.0.6

### Patch Changes

- Updated dependencies [51ca1de]
- Updated dependencies [fb4fec9]
  - capacitor-native-navigation@0.0.5

## 0.0.5

### Patch Changes

- b11eb70: Provide a default context to make it easier to use context
- Updated dependencies [f8ef128]
- Updated dependencies [e66a5a7]
- Updated dependencies [33377b1]
- Updated dependencies [258b8cc]
  - capacitor-native-navigation@0.0.4

## 0.0.4

### Patch Changes

- 9b285f1: Fix adding of sentinel to new windows
- 6933f34: Improve copying head nodes to new windows
- 520c98a: Native React context no longer throws errors on web platform
- 5654446: Add updateView event to use to replace current webview's content
- bb9dbd9: Support syncing head nodes that have an unknown sibling
- 0851d48: Make a view's stack id available
- 364955d: Sync updated nodes to other views
- a4b2f23: NativeNavigationContext now optional to avoid generating errors on the web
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

## 0.0.3

### Patch Changes

- c5bd5ba: Synchronise elements added to the head to the new webviews

  This provides compatibility with libraries such as `emotion` that dynamically add `<style>` elements to the `<head>`.

## 0.0.2

### Patch Changes

- Updated dependencies [d8075be]
  - capacitor-native-navigation@0.0.2
