# Pinkish Theme

Tema oscuro para Visual Studio Code con paleta de colores rosas y purpuras.

## Descripcion

Pinkish Theme es un tema oscuro para VS Code que utiliza una paleta de colores vibrantes de tonos rosas, purpuras y magentas sobre un fondo oscuro. Diseñado para ofrecer una experiencia visual agradable y cómoda durante sesiones largas de programacion.

## Paleta de colores

| Elemento | Color |
| --- | --- |
| Fondo | #0e0c22 |
| Texto | #e2daeb |
| Rosa primario | #f562bf |
| Magenta | #d946ef |
| Purpura | #a855f7 |
| Purpura claro | #c084fc |
| Rosa | #f472b6 |
| Rosa caliente | #ff79c6 |
| Indigo | #725cf0 |
| Fucsia | #e879f9 |

## Caracteristicas

- Fondo oscuro con contraste suave
- Syntax highlighting para multiples lenguajes
- Soporte para JavaScript, TypeScript, HTML, CSS, JSON y Markdown
- Colores diferenciados para variables, funciones, clases y strings
- Niveles de anidacion en JSON con colores progresivos
- Comentarios en estilo italico
- Barra de titulo, tabs y sidebar personalizados
- Activity bar y status bar tematizados

## Instalacion

### Desde el Marketplace de VS Code

1. Abre VS Code y ve a la vista de Extensiones (`Ctrl+Shift+X` o `Cmd+Shift+X` en macOS)
2. Busca **"pinkish theme"**
3. Haz clic en "Instalar"

Tambien puedes instalarlo desde el Marketplace en el navegador: [marketplace.visualstudio.com](https://marketplace.visualstudio.com)

### Desde VSIX

1. Descarga el archivo `pinkish-theme-0.0.2.vsix`
2. En VS Code, presiona `Ctrl+Shift+P` (o `Cmd+Shift+P` en macOS)
3. Selecciona "Extensions: Install from VSIX..."
4. Selecciona el archivo descargado

### Desde el repositorio

```bash
git clone https://github.com/irenealcaine/pinkish_theme
cd pinkish_theme
npm install -g @vscode/vsce
vsce package
```

Luego instala el archivo `.vsix` generado desde VS Code.

## Uso

1. Abre VS Code
2. Presiona `Ctrl+K Ctrl+T` (o `Cmd+K Cmd+T` en macOS) para abrir el selector de temas
3. Selecciona "pinkish theme"

## Estructura del proyecto

```
pinkish_theme/
├── themes/
│   └── pinkish_theme-color-theme.json  # Definicion del tema
├── package.json                        # Metadatos de la extension
├── icon.png                            # Icono de la extension
├── LICENSE                             # Licencia MIT
├── CHANGELOG.md                        # Registro de cambios
└── README.md                           # Esta documentacion
```

## Lenguajes soportados

- JavaScript / TypeScript
- HTML / CSS / SCSS / Sass / Less
- JSON
- Markdown
- Git (estados de archivos)

## Requisitos

- Visual Studio Code >= 1.125.0
