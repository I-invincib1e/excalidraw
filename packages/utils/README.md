# @excalidraw/utils

## Install

```bash
npm install @excalidraw/utils
```

If you prefer Yarn over npm, use this command to install the Excalidraw utils package:

```bash
yarn add @excalidraw/utils
```

With PNPM, similarly install the package with this command:

```bash
pnpm add @excalidraw/utils
```

## API

### `exportScene` (async)

Export an Excalidraw scene to a canvas, a PNG or JPEG [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob), or an [SVGSVGElement](https://developer.mozilla.org/en-US/docs/Web/API/SVGSVGElement), depending on the `type` option (`"canvas"`, `"png"`, `"jpeg"` or `"svg"`).

```ts
const svg = await exportScene({ type: "svg", data });
const blob = await exportScene({ type: "png", data });
```

`data` is an `ExportSceneData` object (`{ elements, appState?, files? }`), and rendering options go in the optional `config` (`ExportSceneConfig`).

### `exportToClipboard` (async)

Export an Excalidraw scene to the clipboard as PNG, SVG or JSON, depending on the `type` option (`"png"`, `"svg"` or `"json"`).

### `serializeAsJSON`

`serializeAsJSON` is exported from [`@excalidraw/excalidraw`](https://www.npmjs.com/package/@excalidraw/excalidraw), not from this package. See the [API docs](https://plus.excalidraw.com/docs/sdk/excalidraw/api) for details.

## Usage

`@excalidraw/utils` is published as an ES module. Import it with a module bundler (for instance, Webpack) or any ESM-capable environment:

```js
import { exportScene } from "@excalidraw/utils";
```

Here's `exportScene` in action:

```js
const excalidrawDiagram = {
  type: "excalidraw",
  version: 2,
  source: "https://excalidraw.com",
  elements: [
    {
      id: "vWrqOAfkind2qcm7LDAGZ",
      type: "ellipse",
      x: 414,
      y: 237,
      width: 214,
      height: 214,
      angle: 0,
      strokeColor: "#000000",
      backgroundColor: "#15aabf",
      fillStyle: "hachure",
      strokeWidth: 1,
      strokeStyle: "solid",
      roughness: 1,
      opacity: 100,
      groupIds: [],
      roundness: null,
      seed: 1041657908,
      version: 120,
      versionNonce: 1188004276,
      isDeleted: false,
      boundElementIds: null,
    },
  ],
  appState: {
    viewBackgroundColor: "#ffffff",
    gridSize: null,
  },
};

const data = {
  elements: excalidrawDiagram.elements,
  appState: excalidrawDiagram.appState,
};

// Export the Excalidraw diagram as an SVG element
const svg = await exportScene({ type: "svg", data });
console.log(svg.outerHTML);

// Export the Excalidraw diagram as a PNG Blob URL
const blob = await exportScene({ type: "png", data });
const urlCreator = window.URL || window.webkitURL;
console.log(urlCreator.createObjectURL(blob));
```
