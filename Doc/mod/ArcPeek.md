English | [简体中文](https://github.com/PaRr0tBoY/Awesome-Vivaldi/blob/main/Doc/mod/modzh/ArcPeek.md)

---

# ArcPeek Design and Implementation

ArcPeek lets you inspect a link without leaving the current tab. A modified click or a long press opens a floating panel over the page. You can dismiss it, expand it into a tab, or tile the destination beside the original page.

This guide covers the Vivaldi 7.9 implementation in [ArcPeek.js](https://github.com/PaRr0tBoY/Awesome-Vivaldi/blob/e387193b14ce2050f75bcb5b95a202653aa01345/Vivaldi7.9Stable/Javascripts/ArcPeek.js) and [ArcPeek.css](https://github.com/PaRr0tBoY/Awesome-Vivaldi/blob/e387193b14ce2050f75bcb5b95a202653aa01345/Vivaldi7.9Stable/CSS/ArcPeek.css). For the later implementation, see [VividPeek](https://github.com/PaRr0tBoY/Awesome-Vivaldi/blob/main/Doc/mod/VividPeek.md).

## 0. Architecture

Three components work together to open a preview and return it to the link that launched it.

1. **Browser UI.** `PeekMod` creates and removes the container, panel, and `webview`. It manages screenshots, animations, shortcuts, backdrop clicks, and the sidebar buttons. It also guards against clicks passing through to the page after the panel closes.
2. **Page scripts.** `WebsiteInjectionUtils` injects `WebsiteLinkInteractionHandler` into the active `webview`. The handler captures the link URL, bounds, appearance, and a `sourceToken`, then sends them to the browser UI through `chrome.runtime.sendMessage`.
3. **Styles.** `ArcPeek.css` positions the panel and its controls, defines fallback keyframes, dims and scales the page behind the panel, and styles the preview and its closing matte.

### From link to panel

The page records the link geometry before requesting a preview. `PeekMod.openPeek()` checks the window and calls `showPeek()`. Then `buildPeek()` creates the panel and starts navigation and the opening animation. When the user closes the panel or moves the page into a tab, the host releases the preview's resources.

### State

| Field on `PeekMod` | What it stores |
| --- | --- |
| `webviews` | A map keyed by `webviewId`. Each entry tracks the container, webview, source tab and rectangle, preview state, listeners, and timers. |
| `previewCache` | Screenshots keyed by URL, link text, and geometry so repeated previews can reuse a capture. |
| `previewCaptureTasks` | Pending screenshot requests, so multiple requests for the same source share one capture. |
| `lastRecordedLinkData` | The latest link snapshot, which keeps the geometry available between the page event and the host opening the panel. |

## 1. Event flow

### 1.1 Initialization and injection

`bootstrapPeekMod()` waits for `#browser` before creating a `PeekMod`. Its constructor calls `checkPeekCSSSupport()`, `registerPeekCloseShortcuts()`, and `registerPeekCloseGuard()`, then creates a `WebsiteInjectionUtils` instance.

`WebsiteInjectionUtils` listens for `chrome.webNavigation.onCommitted`, `onDOMContentLoaded`, and `onCompleted`. A `MutationObserver` also watches for changes to the active view. `injectActiveWebview()` checks eligibility with `isInjectableWebview()`. The injection path uses `injectCode()` and `webview.executeScript({ code, runAt: "document_start" })` to install the page handler.

### 1.2 Link gestures

`WebsiteLinkInteractionHandler.#setupMouseHandling()` listens at the document level. It handles `pointerdown`, `pointerup`, `pointermove`, `mouseup`, `mousemove`, `click`, `auxclick`, `contextmenu`, `selectstart`, and `dragstart`.

| Gesture | Trigger | What happens |
| --- | --- | --- |
| Alt, Command, or Ctrl with a left click | `event.button === 0` with `altKey`, `metaKey`, or `ctrlKey` | `#openPeekFromEvent(event)` opens the preview immediately. `preventAllClicks()` suppresses the original navigation. |
| Hold the middle button | `event.button === 1` | A 500 ms timer opens the preview if the gesture is still active. |
| Hold the left button on a link | `event.button === 0` on a link | `#startLinkHoldFeedback()` starts after `rightClickHoldDelay`. The preview opens at `rightClickHoldTime`. These setting names refer to the left-button gesture in this version. |

On press, `#recordLinkSnapshot(event, link)` records `left`, `top`, `width`, and `height`. The snapshot also includes a `sourceToken` to locate the link again, plus `preview.text`, `preview.color`, `preview.backgroundColor`, `preview.borderColor`, and the font properties `fontFamily`, `fontSize`, `fontWeight`, and `lineHeight`. These values help the preview match the source as the panel opens.

### 1.3 Messaging between the page and the host

`#openPeekFromEvent()` calls `#sendPeekMessage()` to pass the URL and snapshot to the browser UI.

```js
chrome.runtime.sendMessage({ url, fromPanel: this.fromPanel, rect });
```

The `WebsiteInjectionUtils` constructor registers the receiving listener.

```js
chrome.runtime.onMessage.addListener((message) => {
  if (message.url) {
    openPeek(message.url, message.fromPanel, message.rect, message.meta);
  }
});
```

The listener forwards the request to `PeekMod.openPeek()`.

### 1.4 Opening the panel

1. `openPeek()` calls `reconcilePeeks()` to remove stale entries. It returns if a preview is already open. It also checks that the last focused window is the current Vivaldi window and that the window is visible.
2. `showPeek()` calls `buildPeek()`. If the build fails, the host restores the source link's visibility.
3. `buildPeek()` creates `peekContainer`, `peekPanel`, `peekContent`, `sidebarControls`, and the `webview`. It checks for a cached screenshot, prepares any required capture, and saves the state in `webviews`.
4. The host registers backdrop handlers and calls `showSidebarControls()`. It computes the panel geometry with `applyPeekAnimationGeometry()` and chooses between the screenshot and live views.
5. `startPeekNavigation()` loads the destination. `animatePeekMotion("opening")` animates the panel.
6. `finalizePeekOpening()` sets `openingState = "finished"` and `data-has-finished-animation="true"`, removes the preview layer, and shows the live webview.

### 1.5 Closing the panel

| Trigger | Handler |
| --- | --- |
| Esc or Ctrl/Cmd + W | `registerPeekCloseShortcuts()` routes the shortcut to `closeLastPeek()`. |
| Click outside the panel | `pointerdown` or `mousedown` on the backdrop calls `armBackdropClose()`. On `pointerup` or `mouseup`, `finalizeBackdropClose()` completes the gesture. |
| Close button | The action registered by `showSidebarControls()` calls `closeLastPeek()`. |
| Source tab removed | The `chrome.tabs.onRemoved` listener registered in `buildPeek()` calls `disposePeek(..., { animated: false, closeRuntimeTab: false })` for that preview. |

All four paths reach `disposePeek(webviewId, options)`. It ignores duplicate requests, clears timers and listeners, and obtains the closing rectangle when needed. If a screenshot is available, it prepares the `preview-closing` state. After the animation, it removes the DOM, restores the link, closes the runtime tab when requested, and sends `peek-closed`.

## 2. Animation

### 2.1 The source link as the origin

The preview grows from the link's bounds into a centered panel and shrinks back to the link on dismissal. A screenshot keeps the link visible during the transition. Without one, ArcPeek translates and scales the panel.

### 2.2 CSS fallback

`ArcPeek.css` defines `@keyframes peek-pop-in` for `.peek-container.open .peek-panel` and `@keyframes peek-pop-out` for `.peek-container.closing .peek-panel`. During setup, JavaScript selects the Web Animations API.

```js
peekContainer.dataset.motion = "js";
```

The following selectors set `animation: none` to prevent the CSS keyframes from running alongside JavaScript.

- `.peek-container[data-motion="js"].open .peek-panel`
- `.peek-container[data-motion="js"].closing .peek-panel`

### 2.3 Geometry

`applyPeekAnimationGeometry()` compares `sourceRect`, the link rectangle in browser UI coordinates, with `finalRect`, the panel's resting bounds. Opening moves from the first rectangle to the second. Closing reverses the motion.

- `--peek-translate-x` and `--peek-translate-y` describe the offset between the rectangles.
- `--peek-scale-x` and `--peek-scale-y` hold the ratios of the source dimensions to the final dimensions.
- `--peek-source-radius` preserves the rounded corners of a small link or button.
- `--peek-backdrop-origin-x` and `--peek-backdrop-origin-y` set the origin for the backdrop effect.

### 2.4 Choosing an animation

`animatePeekMotion()` checks for both a source rectangle and a preview layer.

```js
sourceRect && peekPanel.querySelector(":scope > .peek-source-preview")
```

**With a screenshot**, `getPanelRectMotionGeometry()` supplies the bounds for `animatePanelRectMotion()`. It interpolates `left`, `top`, `width`, `height`, and `borderRadius`. The static image hides layout changes as the live webview resizes.

**Without a screenshot**, `getPanelScaleMotionGeometry()` supplies the values for `animatePanelTransformMotion()`. A combined `translate(...) scale(...)` transform moves the entire panel. The opening motion briefly reaches `scale(1.008)` before settling at `scale(1)`. Closing starts with a small overshoot to `scale(1.006)`.

### 2.5 Opening sequence

1. `buildPeek()` creates the DOM in the `pre-open` state. The panel defaults to about 80% of the viewport width and nearly the full content height.
2. `applyPeekAnimationGeometry()` stores the source bounds and animation parameters.
3. On a cache hit, `mountPreviewLayer()` adds the screenshot. `setPreviewAnimationState(true)` and `preparePeekContentForPreview()` hide the live content initially.
4. On the next `requestAnimationFrame()`, the container switches from `pre-open` to `open`. `startPeekNavigation()` replaces `about:blank` with the destination URL.
5. If a preview is present, `animatePeekContentIn()` fades in the page and `animatePreviewLayerOut()` fades out the screenshot.
6. `animatePeekMotion("opening")` moves the panel into place. `finalizePeekOpening()` removes the temporary classes and screenshot and reveals the live page.

### 2.6 Closing sequence

1. `disposePeek()` clears the timers and removes the tab and backdrop listeners. When the last panel closes, removing `body.peek-open` restores the background page to its normal size.
2. `getPeekClosingSourceRect()` uses the recorded opening bounds when available. Otherwise, it asks the page for the link's current rectangle with `peek-source-rect-request`.
3. If a screenshot is available, `ensurePreviewAsset()` and `mountPreviewLayer()` prepare it. `flushPreviewLayerForClosing()`, `setPreviewAnimationState(false)`, and `preparePreviewLayerForClosing()` reset the layer for the return trip.
4. `hideSidebarControls()` and `suppressPeekContentForClosing()` hide the controls and live content. `animatePreviewLayerIn()` brings back the screenshot. `setPreviewClosingState(true)` starts the closing state and `setPreviewClosingMatteState(true)` adds the matte on the next frame.
5. `animatePeekMotion("closing", sourceRect)` returns the panel to the link.
6. In the `finally` block, `finishCleanup()` stops the webview, handles the runtime tab, removes the preview and container, restores the link, and sends `peek-closed`.

### 2.7 Background effects

While the panel is open, `body.peek-open #browser #webpage-stack` applies `transform: scale(0.97)`, rounded corners, and a shadow to the underlying page. A translucent dark overlay on `.peek-container::before` fades to `opacity: 1` on open and back to `opacity: 0` on close.

## 3. Sidebar controls

### 3.1 Creating buttons

`showSidebarControls(webviewId, thisElement)` adds three buttons to `peek-sidebar-controls` on the right side of the panel. Each button comes from `createOptionsButton()`, which wraps an SVG in a `button` and handles `pointerdown`, `mousedown`, `pointerup`, `mouseup`, and `click`.

The `actionTriggered` flag limits each press to one action. The handler calls `preventDefault()`, `stopPropagation()`, and `stopImmediatePropagation()` before invoking the callback. This keeps a button press from dismissing the backdrop, changing webview focus, or activating a link beneath the panel.

### 3.2 Close

```js
{
  content: this.iconUtils.close,
  action: () => this.closeLastPeek(),
  cls: "peek-sidebar-button close-button",
  label: "Close",
}
```

The Close button uses `IconUtils.close`. It calls `closeLastPeek()` and lets `disposePeek()` handle the return animation and cleanup. Only this button turns red on hover.

```css
.peek-container .peek-sidebar-button.close-button:hover {
  background: rgb(220, 53, 69);
  color: white;
}
```

### 3.3 Expand

```js
{
  content: this.iconUtils.newTab,
  action: () => this.openNewTab(webviewId, true),
  cls: "peek-sidebar-button expand-button",
  label: "Expand",
}
```

`openNewTab(webviewId, active)` expands the preview to fill the content area before handing it off to a tab.

1. `getPeekUrl(webviewId)` reads the pending or current URL.
2. `disableSourceCloseAnimation = true` prevents the panel from shrinking back to the link.
3. The container gains `expanding-to-tab` and the document body loses `peek-open`.
4. The host measures the panel and the active tab's viewport. A CSS transition animates `left`, `top`, `width`, and `height` to fill that viewport.
5. `chrome.tabs.create({ url, active: true })` opens the destination. Once the new tab finishes loading, `dismissPeekInstant(webviewId)` removes the preview.

### 3.4 Split View

```js
{
  content: this.iconUtils.splitView,
  action: () => this.openInSplitView(webviewId),
  cls: "peek-sidebar-button split-button",
  label: "Split View",
}
```

`openInSplitView(webviewId)` uses Vivaldi's native tab tiling.

1. Query the active tab and read its `vivExtData`.
2. Reuse the existing `tiling.id` or generate a new `tileId`. For an existing tile group, find the next available tile index.
3. Create an active tab next to the source tab with the source as its `openerTabId`.
4. Call `dismissPeekInstant(webviewId)` as soon as the new tab exists.
5. Use `updateTabVivExtData()` to write the `tiling` fields `id`, `index`, `layout: "row"`, and `type: "selection"`. The source tab needs an update only when it has no existing tile.
6. Mark the two tabs as `highlighted`.

### 3.5 Icons

`IconUtils` supplies static SVGs for `ellipsis`, `close`, `readerView`, `newTab`, `splitView`, and `backgroundTab`. It can also clone Vivaldi's `back`, `forward`, and `reload` icons. The sidebar uses only `close`, `newTab`, and `splitView`. Helpers such as `showReaderView(webview)` have no corresponding button in this version.

## 4. Dependencies

### 4.1 Vivaldi UI structure

ArcPeek waits for `#browser`, scales `#webpage-stack`, and uses `#webview-container` and `.active.visible.webpageview webview` to identify the active view and measure its viewport. Changes to these selectors can affect initialization, positioning, or the backdrop.

### 4.2 Page injection

`webview.executeScript(...)` installs `WebsiteLinkInteractionHandler` in the page. The handler needs access to the page DOM to capture the actual link's bounds, text, and computed styles.

### 4.3 Extension APIs

| API | Purpose |
| --- | --- |
| `chrome.runtime.sendMessage` and `chrome.runtime.onMessage` | Exchange open and close requests, link visibility changes, and source rectangle queries. |
| `chrome.webNavigation.*` | Detect when navigation requires the page handler to be injected again. |
| `chrome.tabs.query`, `get`, `create`, `update`, and `remove` | Read and manage tabs. |
| `chrome.tabs.onUpdated` and `chrome.tabs.onRemoved` | Track the source and runtime tabs and detect accidental closes. |
| `chrome.sessions.restore` | Attempt to restore a source tab closed by Ctrl/Cmd + W. |
| `chrome.windows.getLastFocused` | Check that the request belongs to the focused Vivaldi window. |

### 4.4 Vivaldi private APIs

- `vivaldi.tabsPrivate.onKeyboardShortcut` receives Esc, Ctrl + W, and Cmd + W from the browser UI.
- `vivaldi.thumbnails.captureUI` captures the source link for the preview layer. `window.vivaldiWindowId` identifies the window to capture. If capture is unavailable, the panel can still use the transform animation.

### 4.5 Web Animations API

`element.animate(...)` animates panel geometry and the opacity of the screenshot and content layers. The host can wait for `animation.finished` and use `element.getAnimations()` to cancel conflicting animations before starting a new one.

### 4.6 Other browser features

- `AbortController` removes page event listeners together.
- `crypto.randomUUID()` generates a unique `sourceToken`.
- `visualViewport` provides viewport offsets and zoom information.
- `requestAnimationFrame` synchronizes hold feedback and animation frames.
- `Image.decode()` checks that a screenshot is ready to display.

### 4.7 Keeping state consistent

`reconcilePeeks()` clears orphaned panels so only one preview remains active. `closeShortcutGuard` handles the case where Ctrl/Cmd + W closes the original tab. `postClosePointerGuard` suppresses a mouse release that would otherwise reach the page after dismissal. The `sourceToken` lets the page identify the correct link when it receives a `peek-source-rect-request`.

## Summary

The page supplies the link's position and appearance. The browser UI owns the panel, navigation, and cleanup. A cached screenshot lets ArcPeek animate between the link and the panel while the destination loads. Close, Expand, and Split View share the same preview state, so each action can release it once the user dismisses the panel or moves the page into a tab.
