# @digicroz/uxui

A modern React component library built with Tailwind CSS and shadcn/ui design principles.

## Installation

```bash
npm install @digicroz/uxui
```

## Peer Dependencies

Make sure you have the following peer dependencies installed:

```bash
npm install react react-dom
```

## Setup

### 1. Install Tailwind CSS

If you haven't already, install Tailwind CSS in your project:

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### 2. Configure Tailwind

Update your `tailwind.config.js` to include the component library:

```js
module.exports = {
  content: [
    "./src/**/*.{js,ts,jsx,tsx}",
    "./node_modules/@digicroz/uxui/dist/**/*.{js,mjs}"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### 3. Import Styles

Import the component library styles in your main CSS/entry file:

```css
@import "@digicroz/uxui/styles.css";
```

Or in your main JavaScript/TypeScript file:

```tsx
import "@digicroz/uxui/styles.css";
```

## Usage

### Button Component

```tsx
import { Button } from "@digicroz/uxui";

function App() {
  return (
    <div>
      <Button>Click me</Button>
      <Button variant="destructive">Delete</Button>
      <Button variant="outline" size="sm">Small</Button>
      <Button variant="ghost" size="lg">Large</Button>
    </div>
  );
}
```

### Button Variants

- `default` - Primary button style (default)
- `destructive` - For destructive actions
- `outline` - Outlined button
- `secondary` - Secondary style
- `ghost` - Minimal style
- `link` - Link style

### Button Sizes

- `default` - Standard size (default)
- `sm` - Small
- `lg` - Large
- `icon` - Square icon button

## Development

### Build

```bash
npm run build
```

### Development Mode

```bash
npm run dev
```

### Type Check

```bash
npm run type-check
```

### Lint

```bash
npm run lint
```

## License

MIT
