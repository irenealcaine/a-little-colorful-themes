# A Little Colorful Themes

A collection of colorful dark themes for Visual Studio Code. Pick the one you like and enjoy colorful, comfortable coding.

## Themes

### A Little Colorful: Pinkish

Dark theme with a vibrant palette of pinks, purples and magentas over a dark background.

## Installation

### From VSIX

1. Download the generated `.vsix` file
2. In VS Code, press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS)
3. Select "Extensions: Install from VSIX..."
4. Select the downloaded file

### From the repository

```bash
git clone https://github.com/irenealcaine/a-little-colorful-themes
cd a-little-colorful-themes
npm install -g @vscode/vsce
vsce package
```

Then install the generated `.vsix` file from VS Code.

## Usage

1. Open VS Code
2. Press `Ctrl+K Ctrl+T` (or `Cmd+K Cmd+T` on macOS) to open the theme picker
3. Select the theme you want

## Project structure

```
a-little-colorful-themes/
├── themes/
│   └── pinkish-color-theme.json      # Pinkish theme definition
├── package.json                      # Extension metadata
├── icon.png                          # Extension icon
├── LICENSE                           # MIT license
├── CHANGELOG.md                      # Changelog
└── README.md                         # This documentation
```

## Supported languages

- JavaScript / TypeScript
- HTML / CSS / SCSS / Sass / Less
- JSON
- Markdown
- Git (file states)

## Requirements

- Visual Studio Code >= 1.125.0