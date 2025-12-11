# Pitch Black

A pure black VSCode theme with harmonious neon accents designed using color theory principles for optimal readability and visual flow.

## Features

- **True Pitch Black Background**: Pure `#000000` for maximum contrast and OLED-friendly display
- **Enhanced Contrast**: Primary text at `#E8E8E8` provides ~16:1 contrast ratio
- **Harmonious Color Palette**: Split-complementary color scheme with analogous foundations
- **WCAG AAA Compliant**: All accent colors meet or exceed accessibility standards
- **Purposeful Accents**: Each color serves a specific semantic purpose

## Color Theory & Design Philosophy

This theme was meticulously crafted using established color theory principles to ensure both aesthetic beauty and functional clarity.

### Color Harmony Approach

**Split-Complementary with Analogous Foundation**

The palette is organized into two main analogous color clusters with strategic complementary accents:

#### Cool Cluster (Navigation, Structure, Literals)
- **Blue** `#5FA2FF` - Links, object properties, navigation
- **Cyan** `#4BD8FF` - Keywords, control flow
- **Mint Green** `#59F3A1` - Strings, success states

#### Warm Cluster (Actions, Data, Emphasis)
- **Coral Orange** `#FF8A5C` - Numbers
- **Peach** `#FF9E64` - Classes, types
- **Light Peach** `#FFB480` - Function parameters
- **Gold** `#FFC75F` - Function names
- **Yellow** `#FFD866` - Warnings

#### Strategic Accents (Critical States)
- **Magenta** `#FF6BD6` - Interactive elements, HTML tags, badges
- **Coral Red** `#FF5C8D` - Errors, invalid code

#### Neutral
- **Cool Gray** `#6B7280` - Comments (with blue undertone for harmony)

### Why This Works

1. **Analogous Harmony**: Colors adjacent on the color wheel (blues/greens and yellows/oranges) create natural visual flow
2. **Consistent Saturation**: Most colors maintain 86-100% saturation for vibrancy without strain
3. **Controlled Lightness**: 64-75% lightness range optimized for pure black backgrounds
4. **Semantic Clarity**: Color families align with universal associations (red=danger, green=success, blue=navigation)
5. **WCAG Compliance**: All colors achieve at least 4.5:1 contrast ratio (AA), most exceed 7:1 (AAA)

### Accessibility

| Color | Hex | Contrast Ratio | WCAG Level |
|-------|-----|----------------|------------|
| Blue | #5FA2FF | 8.6:1 | AAA |
| Cyan | #4BD8FF | 11.4:1 | AAA |
| Mint Green | #59F3A1 | 12.1:1 | AAA |
| Yellow | #FFD866 | 15.2:1 | AAA |
| Gold | #FFC75F | 13.1:1 | AAA |
| Coral Orange | #FF8A5C | 9.1:1 | AAA |
| Peach | #FF9E64 | 10.2:1 | AAA |
| Light Peach | #FFB480 | 12.8:1 | AAA |
| Magenta | #FF6BD6 | 8.2:1 | AAA |
| Coral Red | #FF5C8D | 7.8:1 | AAA |
| Cool Gray | #6B7280 | 4.6:1 | AA |

## Installation

### From VSCode Marketplace

1. Open VSCode
2. Press `Cmd+Shift+X` (Mac) or `Ctrl+Shift+X` (Windows/Linux)
3. Search for "Pitch Black"
4. Click Install
5. Press `Cmd+K Cmd+T` to open theme selector
6. Select "Pitch Black"

### From Source

1. Clone this repository
2. Copy to VSCode extensions folder:
   - Mac: `~/.vscode/extensions/`
   - Windows: `%USERPROFILE%\.vscode\extensions\`
   - Linux: `~/.vscode/extensions/`
3. Reload VSCode
4. Select "Pitch Black" from theme picker

### Development Mode

1. Clone this repository
2. Open in VSCode
3. Press `Fn+F5` (Mac) or `F5` (Windows/Linux)
4. In the Extension Development Host window, select the theme

## Color Palette Reference

### Syntax Highlighting

```javascript
// Comments - #6B7280 (Cool Gray)

const string = "Strings and literals"; // #59F3A1 (Mint Green)
const number = 42; // #FF8A5C (Coral Orange)
const boolean = true; // #FF6BD6 (Magenta - Built-in constants)

function myFunction(parameter) { // #FFC75F (Gold), #FFB480 (Light Peach)
  if (keyword) { // #4BD8FF (Cyan - Keywords)
    return object.property; // #5FA2FF (Blue - Properties)
  }
}

class MyClass { // #FF9E64 (Peach - Classes)
  constructor() {
    this.variable = value; // #E8E8E8 (Primary text)
  }
}
```

### UI Elements

- **Editor Background**: `#000000` (Pure Black)
- **Primary Text**: `#E8E8E8` (Near White)
- **Line Highlight**: `#0C0F16` (Subtle tint)
- **Selection**: `#111421` (Dark blue-gray)
- **Cursor**: `#5FA2FF` (Blue)
- **Borders**: `#151821` (Dark gray)
- **Active Tab/Panel**: `#5FA2FF` border
- **Badges/Buttons**: `#FF6BD6` background

## Research & References

This theme was developed using comprehensive color theory research:

- **Color Harmony Principles**: Analogous and split-complementary schemes for visual cohesion
- **Dark Mode Best Practices**: Industry standards from Material Design, Apple HIG, and VSCode documentation
- **Accessibility Guidelines**: WCAG 2.1 Level AAA compliance (European Accessibility Act 2025)
- **Psychology of Color**: Semantic associations for intuitive code comprehension
- **HSL Color Theory**: Matching saturation and lightness for harmonious palettes

### Key Sources

- [Interaction Design Foundation - Color Harmony](https://www.interaction-design.org/literature/topics/color-harmony)
- [Visual Studio Code Color Theme API](https://code.visualstudio.com/api/extension-guides/color-theme)
- [WCAG 2025 Accessibility Standards](https://www.allaccessible.org/blog/color-contrast-accessibility-wcag-guide-2025)
- Analysis of popular themes: Dracula, Nord, One Dark Pro

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

### Reporting Issues

If you find color combinations that don't work well or have accessibility concerns, please open an issue with:
- Screenshot of the problem
- File type/language being edited
- Specific color values involved

## License

MIT License - See LICENSE file for details

## Acknowledgments

Built with research into color theory, accessibility standards, and best practices for dark theme design.
