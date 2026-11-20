# React Color Picker

A React-based application that provides a visual interface for color selection and conversion.

## Features

- **Color Picker:** Select a color using a color wheel, saturation, and alpha controls.
- **Color Values:** View the selected color in various formats, including HEX, RGBA, HSLA, and HSVA.
- **Copy to Clipboard:** Easily copy the color values to your clipboard.
- **Color History:** A history of previously selected colors is maintained for easy access.
- **Responsive Design:** The application is designed to work on various screen sizes, from desktops to mobile devices.

## Technologies

### Core & Build

- **React** (`^19.3.1`) — UI component library
- **Vite** (`^8.3.8`) with `@vitejs/plugin-react` — Development server and production bundler

### Styling & Layout

- **Tailwind CSS** (`^4.3.5`, via `@tailwindcss/vite`) — Utility-first styling
- **styled-components** (`^6.6.0`) — CSS-in-JS styling
- **react-resizable-panels** (`^4.24.1`) — Resizable split-panel layout

### Color Selection & Manipulation

- **@uiw/react-color-wheel** & **@uiw/color-convert** — Interactive color wheel, color space conversions, and contrast calculation
- **react-colorful** — Saturation and alpha channel picker controls
- **tinycolor2** — Color parsing, formatting (HEX, RGB, HSL, HSV, named colors), and complementary color generation

### Code Quality & Tooling

- **ESLint** (`^9.39.5`) — JavaScript/React linting (`eslint-plugin-react`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`)
- **Prettier** (`^3.10.1`) — Code formatting
- **Husky** & **lint-staged** — Git pre-commit hooks for automated linting and formatting
