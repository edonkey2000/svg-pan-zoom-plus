# svg-pan-zoom-plus

[svg-pan-zoom](https://github.com/bumbu/svg-pan-zoom) v3.6.0 with added two-finger pinch-to-zoom for touch screens. Drop-in replacement, same API.

![Pinch-to-zoom demo](demo.gif)

```html
<script src="svg-pan-zoom-plus.js"></script>
```

Tip: set `touch-action: none` on your SVG element.

BSD 2-Clause License, see [LICENSE](LICENSE).

Project page: https://github.com/edonkey2000/svg-pan-zoom-plus

## Why `svg-pan-zoom-plus`?

This library solves the biggest limitation of the original `svg-pan-zoom` (lack of native mobile pinch-to-zoom) without forcing you to use abandoned dependencies like `Hammer.js` or rewrite your code for a different library.

| Feature | `svg-pan-zoom-plus` | `bumbu/svg-pan-zoom` | `anvaka/panzoom` | `@panzoom/panzoom` |
| :--- | :---: | :---: | :---: | :---: |
| **Native Pinch-to-Zoom** | ✅ Built-in | ❌ Requires Hammer.js | ✅ Built-in | ✅ Built-in |
| **Zero Dependencies** | ✅ Yes | ⚠️ No (for touch) | ✅ Yes | ✅ Yes |
| **`svg-pan-zoom` API Compatible** | ✅ 100% Drop-in | ✅ Original | ❌ Different API | ❌ Different API |
| **Rendering Method** | Native SVG Matrix | Native SVG Matrix | SVG Matrix / CSS | CSS `transform` |
| **Crisp Vector Zoom (No Blur)** | ✅ Always sharp | ✅ Always sharp | ✅ Sharp | ⚠️ Can blur on zoom |
| **Built-in UI Controls (`+`/`-`/`Reset`)** | ✅ Yes | ✅ Yes | ❌ No | ❌ No |
| **Viewport Containment (`contain`)** | ✅ Built-in | ✅ Built-in | ⚠️ Basic | ✅ Built-in |

### Key Advantages
* **True Drop-in Replacement:** Already using `svg-pan-zoom`? Just swap the script file—no code changes required, and mobile touch gestures work instantly.
* **No `Hammer.js` Workarounds:** Eliminates the need for `customEventsHandler` and outdated third-party touch libraries.
* **Sharp Vector Rendering:** Unlike CSS-based libraries (`@panzoom/panzoom`), it uses native SVG matrix transformations so complex maps and diagrams stay crisp at any zoom level.
