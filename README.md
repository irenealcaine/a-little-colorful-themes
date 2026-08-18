# A Little Colorful Themes

A collection of colorful dark themes for Visual Studio Code. Pick the one you like and enjoy colorful, comfortable coding.

## Themes

### A Little Pink Theme

Dark theme with a vibrant palette of pinks, purples and magentas over a dark background.

### A Little Blue Theme

Dark theme with a palette of blues, electric blues and turquoises over a very dark blue background.

### A Little Green Theme

Dark theme with a palette of light greens and limes over a very dark green background.

### A Little Orange Theme

Dark theme with a palette of oranges and yellows over a very dark brown background.

### A Little Rainbow Theme

Dark theme with a palette of all rainbow colors over a dark gray, almost black background.

## Installation

## Indentation background

VS Code only colors the indentation guide lines natively (`editorIndentGuide.*`). To fill the indentation column background, install the [Indent Rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow) extension and add the matching colors for your theme to `settings.json`.

### A Little Blue Theme

```json
"indentRainbow.colors": [
  "rgba(53,180,237,0.10)",
  "rgba(44,145,192,0.10)",
  "rgba(34,109,147,0.10)",
  "rgba(26,82,114,0.10)"
]
```

### A Little Green Theme

```json
"indentRainbow.colors": [
  "rgba(71,212,122,0.10)",
  "rgba(57,171,99,0.10)",
  "rgba(43,130,75,0.10)",
  "rgba(32,100,57,0.10)"
]
```

### A Little Orange Theme

```json
"indentRainbow.colors": [
  "rgba(240,139,57,0.10)",
  "rgba(194,113,47,0.10)",
  "rgba(148,86,36,0.10)",
  "rgba(114,66,28,0.10)"
]
```

### A Little Pink Theme

```json
"indentRainbow.colors": [
  "rgba(183,126,241,0.10)",
  "rgba(148,102,198,0.10)",
  "rgba(112,78,154,0.10)",
  "rgba(85,60,121,0.10)"
]
```

### A Little Rainbow Theme

```json
"indentRainbow.colors": [
  "rgba(255,107,107,0.10)",
  "rgba(255,169,77,0.10)",
  "rgba(255,212,59,0.10)",
  "rgba(105,219,124,0.10)",
  "rgba(77,171,247,0.10)",
  "rgba(177,151,252,0.10)"
]
```

## Usage

1. Open VS Code
2. Press `Ctrl+K Ctrl+T` (or `Cmd+K Cmd+T` on macOS) to open the theme picker
3. Select the theme you want

## Project structure

```
a-little-colorful-themes/
├── themes/
│   ├── pink-color-theme.json          # Pink theme definition
│   ├── blue-color-theme.json          # Blue theme definition
│   ├── green-color-theme.json         # Green theme definition
│   ├── orange-color-theme.json        # Orange theme definition
│   └── rainbow-color-theme.json       # Rainbow theme definition
├── package.json                       # Extension metadata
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

- Visual Studio Code >= 1.125.0git status
