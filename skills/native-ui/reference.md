# Native UI: Menus, Tray, Dialogs, Notifications — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/api/menu, /menu-item, /tray, /dialog, /notification, /native-image, /native-theme, /touch-bar, /touch-bar-button — pinned to Electron 42 (v42.3.2). All identifiers verbatim.

---

## `Menu`

Main process. Build with `Menu.buildFromTemplate(template)`, then set or pop up.

### Static methods
| Signature | Returns | Notes |
| --- | --- | --- |
| `Menu.setApplicationMenu(menu)` | `void` | `menu` is `Menu \| null`. macOS: sets the menu bar. Windows/Linux: sets each window's top menu. `null` removes it. |
| `Menu.getApplicationMenu()` | `Menu \| null` | Current application menu. |
| `Menu.buildFromTemplate(template)` | `Menu` | `template` is `(MenuItemConstructorOptions \| MenuItem)[]`. |
| `Menu.sendActionToFirstResponder(action)` | `void` | **macOS only.** Sends an Cocoa action to the first responder. |

### Instance methods
| Signature | Returns | Notes |
| --- | --- | --- |
| `menu.popup([options])` | `void` | Shows as a context menu. Options below. |
| `menu.closePopup([browserWindow])` | `void` | Closes the popped-up menu in `browserWindow` (defaults to focused). |
| `menu.append(menuItem)` | `void` | Appends a `MenuItem`. |
| `menu.insert(pos, menuItem)` | `void` | Inserts `MenuItem` at index `pos`. |
| `menu.getMenuItemById(id)` | `MenuItem \| null` | Find item by its `id`. |

### `popup()` options
| Field | Type | Notes |
| --- | --- | --- |
| `window` | `BaseWindow` | Defaults to the focused window. |
| `frame` | `WebFrameMain` | Provides a target frame's spellcheck/context. |
| `x` | `number` | Default: current mouse cursor X. |
| `y` | `number` | Default: current mouse cursor Y. Must be set if `x` is. |
| `positioningItem` | `number` | **macOS only.** Item index aligned under the cursor. |
| `sourceType` | `string` | **Windows/Linux.** `'mouse'`, `'keyboard'`, `'touch'`, etc. |
| `callback` | `Function` | Called once the menu is closed. |

### Events
| Event | Notes |
| --- | --- |
| `'menu-will-show'` | Emitted when `menu.popup()` is called. |
| `'menu-will-close'` | Emitted when the menu closes (manually or via `closePopup`). |

### Properties
| Property | Type | Notes |
| --- | --- | --- |
| `menu.items` | `MenuItem[]` | The items in the menu. |

---

## `MenuItem`

### Constructor `new MenuItem(options)`
| Option | Type | Notes |
| --- | --- | --- |
| `click` | `Function` | `click(menuItem, window, event)`. Ignored if `role`/`type` make it non-clickable. |
| `role` | `string` | Predefined action (see roles below). Supplies a default `label` + `accelerator`. |
| `type` | `string` | `'normal'`, `'separator'`, `'submenu'`, `'checkbox'`, `'radio'`, `'header'`*, `'palette'`* (*macOS 14+). |
| `label` | `string` | Visible text. |
| `sublabel` | `string` | Secondary text. macOS ≥ 14.4. |
| `toolTip` | `string` | Hover text. **macOS.** |
| `accelerator` | `Accelerator` | Shortcut, e.g. `'CmdOrCtrl+Shift+I'`. |
| `icon` | `NativeImage \| string` | Item icon. |
| `enabled` | `boolean` | Default `true`. |
| `acceleratorWorksWhenHidden` | `boolean` | **macOS.** Default `true`. |
| `visible` | `boolean` | Default `true`. |
| `checked` | `boolean` | Only meaningful for `checkbox`/`radio`. |
| `registerAccelerator` | `boolean` | **Linux/Windows.** Default `true`. If `false`, Electron won't intercept the shortcut. |
| `sharingItem` | `SharingItem` | **macOS.** For `shareMenu` role. |
| `submenu` | `MenuItemConstructorOptions[] \| Menu` | Required when `type: 'submenu'` (implied if present). |
| `id` | `string` | For `getMenuItemById` and `before`/`after` references. |
| `before` | `string[]` | Place this item before the items with these ids. |
| `after` | `string[]` | Place after the items with these ids. |
| `beforeGroupContaining` | `string[]` | Group ordering hint. |
| `afterGroupContaining` | `string[]` | Group ordering hint. |

### Roles (valid `role` values)
`undo`, `redo`, `cut`, `copy`, `paste`, `pasteAndMatchStyle`, `delete`, `selectAll`, `reload`, `forceReload`, `toggleDevTools`, `resetZoom`, `zoomIn`, `zoomOut`, `toggleSpellChecker`, `togglefullscreen`, `window`, `minimize`, `close`, `help`, `about`, `services`, `hide`, `hideOthers`, `unhide`, `quit`, `showSubstitutions`, `toggleSmartQuotes`, `toggleSmartDashes`, `toggleTextReplacement`, `startSpeaking`, `stopSpeaking`, `zoom`, `front`, `appMenu`, `fileMenu`, `editMenu`, `viewMenu`, `shareMenu`, `recentDocuments`, `toggleTabBar`, `selectNextTab`, `selectPreviousTab`, `showAllTabs`, `mergeAllWindows`, `clearRecentDocuments`, `moveTabToNewWindow`, `windowMenu`.

macOS-only roles include: `about`, `hide`, `hideOthers`, `unhide`, `front`, `zoom`, `window`, `appMenu`, `fileMenu`, `editMenu`, `viewMenu`, `shareMenu`, `recentDocuments`, `clearRecentDocuments`, `startSpeaking`, `stopSpeaking`, `toggleTabBar`, `selectNextTab`, `selectPreviousTab`, `showAllTabs`, `mergeAllWindows`, `moveTabToNewWindow`, `windowMenu`, and the `toggle*`/`show*` text-substitution roles.

### Instance properties
`id`, `label`, `click`, `submenu`, `type`, `role`, `accelerator` (`Accelerator | null`), `userAccelerator` (readonly, **macOS**), `icon`, `sublabel`, `toolTip` (**macOS**), `enabled`, `visible`, `checked`, `registerAccelerator`, `sharingItem` (**macOS**), `commandId` (`number`), `menu` (parent `Menu`). Most are dynamically mutable.

---

## `Tray`

Status-bar/notification-area icon. **Keep the instance referenced** or it is GC'd and disappears.

### Constructor
`new Tray(image, [guid])` — `image` is `NativeImage | string`; `guid` (string, **Windows/macOS**) persists icon position.

### Instance methods
| Signature | Returns | Platform |
| --- | --- | --- |
| `tray.destroy()` | `void` | All |
| `tray.setImage(image)` | `void` | All |
| `tray.setPressedImage(image)` | `void` | **macOS** |
| `tray.setToolTip(toolTip)` | `void` | All |
| `tray.setTitle(title[, options])` | `void` | **macOS** — `options.fontType: 'monospaced' \| 'monospacedDigit'` |
| `tray.getTitle()` | `string` | **macOS** |
| `tray.setIgnoreDoubleClickEvents(ignore)` | `void` | **macOS** |
| `tray.getIgnoreDoubleClickEvents()` | `boolean` | **macOS** |
| `tray.displayBalloon(options)` | `void` | **Windows** |
| `tray.removeBalloon()` | `void` | **Windows** |
| `tray.focus()` | `void` | **Windows** |
| `tray.popUpContextMenu([menu, position])` | `void` | **macOS/Windows** |
| `tray.closeContextMenu()` | `void` | **macOS/Windows** |
| `tray.setContextMenu(menu)` | `void` | All — `menu` is `Menu \| null` |
| `tray.getBounds()` | `Rectangle` | **macOS/Windows** |
| `tray.getGUID()` | `string \| null` | **macOS/Windows** |
| `tray.isDestroyed()` | `boolean` | All |

### `displayBalloon()` options (Windows)
`icon` (`NativeImage \| string`), `iconType` (`'none' \| 'info' \| 'warning' \| 'error' \| 'custom'`), `title` (string), `content` (string), `largeIcon` (boolean, default `true`), `noSound` (boolean, default `false`), `respectQuietTime` (boolean, default `false`).

### Events
| Event | Params | Platform |
| --- | --- | --- |
| `'click'` | `event`, `bounds`, `position` | All |
| `'right-click'` | `event`, `bounds` | **macOS/Windows** |
| `'double-click'` | `event`, `bounds` | **macOS/Windows** |
| `'middle-click'` | `event`, `bounds` | **Windows** |
| `'balloon-show'` / `'balloon-click'` / `'balloon-closed'` | — | **Windows** |
| `'drop'`, `'drop-files'` (`files`), `'drop-text'` (`text`), `'drag-enter'`, `'drag-leave'`, `'drag-end'` | — | **macOS** |
| `'mouse-up'` / `'mouse-down'` (`event`, `position`) | — | **macOS** |
| `'mouse-enter'` / `'mouse-leave'` / `'mouse-move'` | `event`, `position` | **macOS/Windows** |

**Platform notes.** macOS: use Template Images (monochrome + alpha), ship `@2x`; do not embed color. Windows: prefer `.ico`. Linux: backed by `StatusNotifierItem`/`GtkStatusIcon`; you must call `setContextMenu()` after editing individual `MenuItem`s, and click events are not reliably emitted.

---

## `dialog`

Main process. Async variants return Promises; pass a `BrowserWindow` first to make the dialog modal (a sheet on macOS).

### Methods
| Signature | Returns |
| --- | --- |
| `dialog.showOpenDialog([window, ]options)` | `Promise<{ canceled: boolean, filePaths: string[], bookmarks?: string[] }>` |
| `dialog.showOpenDialogSync([window, ]options)` | `string[] \| undefined` |
| `dialog.showSaveDialog([window, ]options)` | `Promise<{ canceled: boolean, filePath: string, bookmark?: string }>` |
| `dialog.showSaveDialogSync([window, ]options)` | `string \| undefined` |
| `dialog.showMessageBox([window, ]options)` | `Promise<{ response: number, checkboxChecked: boolean }>` |
| `dialog.showMessageBoxSync([window, ]options)` | `number` (clicked button index) |
| `dialog.showErrorBox(title, content)` | `void` — safe to call before `app` is ready |
| `dialog.showCertificateTrustDialog([window, ]options)` | `Promise<void>` — **macOS/Windows** |

### `OpenDialogOptions`
`title`, `defaultPath`, `buttonLabel`, `filters` (`FileFilter[]` = `{ name, extensions }`), `message` (**macOS**), `securityScopedBookmarks` (**macOS MAS**), and `properties`:
`'openFile'`, `'openDirectory'`, `'multiSelections'`, `'showHiddenFiles'` (deprecated), `'createDirectory'` (**macOS**), `'promptToCreate'` (**Windows**), `'noResolveAliases'` (**macOS**), `'treatPackageAsDirectory'` (**macOS**), `'dontAddToRecent'` (**Windows**).

### `SaveDialogOptions`
`title`, `defaultPath`, `buttonLabel`, `filters`, `message`, `nameFieldLabel` (**macOS**), `showsTagField` (**macOS**), `securityScopedBookmarks` (**macOS MAS**), and `properties`: `'showHiddenFiles'`, `'createDirectory'` (**macOS**), `'treatPackageAsDirectory'` (**macOS**), `'showOverwriteConfirmation'` (**Linux**), `'dontAddToRecent'` (**Windows**).

### `MessageBoxOptions`
`message` (required), `type` (`'none' \| 'info' \| 'error' \| 'question' \| 'warning'`), `buttons` (`string[]`), `defaultId`, `title`, `detail`, `checkboxLabel`, `checkboxChecked`, `icon` (`NativeImage \| string`), `textWidth` (**macOS**), `cancelId`, `noLink`, `normalizeAccessKeys`, `signal` (`AbortSignal`).

---

## `Notification`

Main process. Renderers can use the standard Web `Notification` API instead.

### Static
`Notification.isSupported()` → `boolean`.

### Constructor `new Notification([options])`
| Option | Type | Platform |
| --- | --- | --- |
| `title` | `string` | All |
| `subtitle` | `string` | **macOS** |
| `body` | `string` | All |
| `silent` | `boolean` | All |
| `icon` | `string \| NativeImage` | All |
| `hasReply` | `boolean` | **macOS/Windows** |
| `timeoutType` | `'default' \| 'never'` | **Linux/Windows** |
| `replyPlaceholder` | `string` | **macOS/Windows** |
| `sound` | `string` | **macOS** |
| `urgency` | `'normal' \| 'critical' \| 'low'` | **Linux** |
| `actions` | `NotificationAction[]` | **macOS/Windows** |
| `closeButtonText` | `string` | **macOS** |
| `toastXml` | `string` | **Windows** — overrides all other props |
| `id` / `groupId` | `string` | **macOS/Windows** |
| `groupTitle` | `string` | **Windows** |

`NotificationAction` = `{ type: 'button' \| 'selection', text?: string, items?: string[] }`.

### Instance methods & events
`notification.show()`, `notification.close()`.
Events: `'show'`, `'click'`, `'close'` (Windows `reason`: `'userCanceled' \| 'applicationHidden' \| 'timedOut'`), `'reply'` (param `reply: string`, **macOS/Windows**), `'action'` (`actionIndex`, Windows `selectionIndex`, **macOS/Windows**), `'failed'` (param `error: string`, **macOS/Windows**).

**Note.** On Windows set `app.setAppUserModelId(id)` for notifications (and the icon) to render correctly.

---

## `nativeImage`

Immutable image wrapper used by `Tray`, `MenuItem`, `Notification`, `BrowserWindow`, `TouchBar`, etc.

### Static factories
| Signature | Returns | Notes |
| --- | --- | --- |
| `nativeImage.createEmpty()` | `NativeImage` | |
| `nativeImage.createThumbnailFromPath(path, size)` | `Promise<NativeImage>` | **macOS/Windows** |
| `nativeImage.createFromPath(path)` | `NativeImage` | Reads `@2x`/`@3x` and `*Template` variants by filename. |
| `nativeImage.createFromBitmap(buffer, options)` | `NativeImage` | `options`: `width`, `height`, `scaleFactor` (default `1.0`). |
| `nativeImage.createFromBuffer(buffer[, options])` | `NativeImage` | `options`: `width`, `height` (required for raw), `scaleFactor`. |
| `nativeImage.createFromDataURL(dataURL)` | `NativeImage` | Base64 data URL. |
| `nativeImage.createFromNamedImage(imageName[, hslShift])` | `NativeImage` | **macOS** — NSImage name / SF Symbol. |

### Instance methods
| Signature | Returns | Notes |
| --- | --- | --- |
| `image.toPNG([options])` | `Buffer` | `options.scaleFactor`. |
| `image.toJPEG(quality)` | `Buffer` | `quality` 0–100. |
| `image.toBitmap([options])` | `Buffer` | |
| `image.toDataURL([options])` | `string` | |
| `image.getBitmap([options])` | `Buffer` | |
| `image.getNativeHandle()` | `Buffer` | **macOS** |
| `image.isEmpty()` | `boolean` | |
| `image.getSize([scaleFactor])` | `Size` | |
| `image.setTemplateImage(option)` | `void` | **macOS** |
| `image.isTemplateImage()` | `boolean` | **macOS** |
| `image.crop(rect)` | `NativeImage` | `rect` = `{ x, y, width, height }`. |
| `image.resize(options)` | `NativeImage` | `options`: `width`, `height`, `quality` (`'good' \| 'better' \| 'best'`). |
| `image.getAspectRatio([scaleFactor])` | `number` | |
| `image.getScaleFactors()` | `number[]` | |
| `image.addRepresentation(options)` | `void` | Add a per-scale representation. |

**High-DPI.** Filename suffixes `@1x`…`@5x` (incl. `@1.5x`, `@3x`) are auto-picked per display. **Template images** (macOS menu bar/tray): name the file `…Template.png`, monochrome + alpha; Electron inverts it for light/dark.

---

## `nativeTheme`

Main process, read-mostly. Emits `'updated'` when any property changes.

| Property | Type | Notes |
| --- | --- | --- |
| `nativeTheme.shouldUseDarkColors` | `boolean` (readonly) | Effective dark mode. To change it, set `themeSource`. |
| `nativeTheme.themeSource` | `'system' \| 'light' \| 'dark'` (writable) | Overrides the OS theme; also drives the renderer's `prefers-color-scheme`. `'system'` clears the override. |
| `nativeTheme.shouldUseHighContrastColors` | `boolean` (readonly) | **macOS/Windows** |
| `nativeTheme.shouldUseInvertedColorScheme` | `boolean` (readonly) | **macOS/Windows** |
| `nativeTheme.inForcedColorsMode` | `boolean` (readonly) | **Windows** |
| `nativeTheme.prefersReducedTransparency` | `boolean` (readonly) | All |

Event: `'updated'` — re-read the properties to learn what changed.

**CSS sync.** Setting `themeSource = 'dark'` makes `@media (prefers-color-scheme: dark)` match in your renderer; `'light'` matches light. Use this so native chrome and web content stay in sync.

---

## `TouchBar` (macOS only)

Attach with `win.setTouchBar(touchBar)` on a `BrowserWindow`. Considered experimental.

### Constructor
`new TouchBar(options)` — `options.items` (`TouchBarItem[]`), `options.escapeItem` (an item or `null`).

### Item classes (static on `TouchBar`)
| Class | Key constructor options |
| --- | --- |
| `TouchBarButton` | `label`, `accessibilityLabel`, `backgroundColor` (hex `#ABCDEF`), `icon` (`NativeImage \| string`), `iconPosition` (`'left' \| 'right' \| 'overlay'`, default `'overlay'`), `click`, `enabled` (default `true`). Writable: `label`, `accessibilityLabel`, `backgroundColor`, `icon`, `enabled`. |
| `TouchBarColorPicker` | `availableColors`, `selectedColor`, `change(color)`. |
| `TouchBarGroup` | `items` (a nested `TouchBar`). |
| `TouchBarLabel` | `label`, `accessibilityLabel`, `textColor`. |
| `TouchBarPopover` | `label`, `icon`, `items` (`TouchBar`), `showCloseButton`. |
| `TouchBarScrubber` | `items`, `select(index)`, `highlight(index)`, `selectedStyle`, `overlayStyle`, `showArrowButtons`, `mode`, `continuous`. |
| `TouchBarSegmentedControl` | `segmentStyle`, `mode`, `segments`, `selectedIndex`, `change(selectedIndex, isSelected)`. |
| `TouchBarSlider` | `label`, `value`, `minValue`, `maxValue`, `change(newValue)`. |
| `TouchBarSpacer` | `size` (`'small' \| 'large' \| 'flexible'`). |
| `TouchBarOtherItemsProxy` | (no options) — placeholder for system-controlled items. |
