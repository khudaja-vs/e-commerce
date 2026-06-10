# React + Tailwind CSS Project

A modern React project bootstrapped with Vite and styled with Tailwind CSS.

## Features

- ⚡ **Vite** - Lightning fast build tool and dev server
- ⚛️ **React 18** - Latest React with hooks support
- 🎨 **Tailwind CSS** - Utility-first CSS framework
- 📦 **PostCSS & Autoprefixer** - CSS processing and vendor prefixes

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

### Development

Start the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:5173`

### Build

Build for production:
```bash
npm run build
```

### Preview

Preview the production build:
```bash
npm run preview
```

## Project Structure

```
frontend/
├── src/
│   ├── main.jsx       # Application entry point
│   ├── App.jsx        # Root component
│   └── index.css      # Global styles with Tailwind
├── index.html         # HTML template
├── vite.config.js     # Vite configuration
├── tailwind.config.js # Tailwind CSS configuration
├── postcss.config.js  # PostCSS configuration
└── package.json       # Project dependencies
```

## Tailwind CSS

Tailwind CSS is configured and ready to use. All utility classes are available in your components.

Example:
```jsx
<button className="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded">
  Click me
</button>
```

## Learn More

- [Vite Documentation](https://vitejs.dev)
- [React Documentation](https://react.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com)
