# React + Webpack Sample

This is a sample React project configured with Webpack and the oobee-genome.

## Setup

```bash
cd examples/react-webpack
npm install
```

## Development

```bash
npm run dev
# or
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Build

```bash
npm run build
```

Output will be in the `dist/` directory.

## DNA Injector Details

The Webpack loader is configured in `webpack.config.js`:

```javascript
use: ["babel-loader", oobeeWebpack({ verbose: true })];
```

> [!NOTE]
> This example puts the plugin straight in `webpack.config.js` so that `npm run dev` works with no extra steps. The loader only injects when webpack `mode` is `development` (and never in CI or when `NODE_ENV=production`). See "Built-in safeguards" in the [oobee-genome README](../../oobee-genome/README.md#built-in-safeguards).
>
> In your own project, keep the plugin out of your production config: use a separate dev-only config (`webpack.config.oobee.js`) and run it with `npm run dev:oobee`, as described in the [oobee-genome README](../../oobee-genome/README.md).

Each element in the rendered HTML will have three data attributes:

- `data-oobee-path` - Source file path
- `data-oobee-line` - Line number in the source file
- `data-oobee-column` - Column number in the source file

Example rendered output:

```html
<div
  class="container"
  data-oobee-path="/path/to/App.jsx"
  data-oobee-line="1"
  data-oobee-column="5"
></div>
```

## Inspect DNA Attributes

Use browser DevTools to inspect the DNA attributes:

1. Right-click any element → Inspect
2. Look for `data-oobee-*` attributes in the HTML
3. Use these to trace elements back to their source code
