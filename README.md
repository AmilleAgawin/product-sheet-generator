# Product Sheet Generator

A Claude Code skill for generating professional, self-contained HTML product sheets for AI Ambassador marketing materials.

## Features

- ✅ Consistent branding with predefined color scheme
- 🎨 Use-case-specific accent colors
- 📱 Responsive design (mobile, tablet, desktop)
- 🖨️ Print-friendly styles
- 🚀 Single-file HTML output with embedded CSS

## Color Scheme

### Main Colors
- **Navy**: `#033367` - Primary color
- **Teal**: `#08bec3` - Secondary color
- **Orange**: `#ff914d` - Supporting accent

### Accent Colors by Use Case
- **Events**: `#3eb489` (green)
- **Hotels**: `#ff914d` (orange)
- **Vacation Rentals**: `#6a4c93` (purple)
- **Partner Assistants**: `#00b0ff` (blue)
- **Nonprofit**: `#5e17eb` (purple)

## Installation

1. Copy this skill to your Claude Code skills directory:
   ```bash
   cp -r product-sheet-generator ~/.claude/skills/
   ```

2. Restart Claude Code

## Usage

```
/product-sheet-generator
```

Or:
```
Use product-sheet-generator to create a product sheet for events
```

## Requirements

Provide the following information:
1. **Use Case**: events, hotels, vacation-rentals, partner-assistants, or nonprofit
2. **Title**: Main headline
3. **Subtitle**: Subtitle text
4. **Lead Paragraph**: Brief description (2-3 sentences)
5. **Badge Text**: Header badge text
6. **CTA Button Text**: Primary call-to-action
7. **Stats**: 3 statistics with labels
8. **Benefits**: 4-6 key benefits
9. **Features**: 4-6 core features
10. **Target Audience**: Who this is for

## Output

Generates a self-contained HTML file saved to:
```
/docs/pdf/[use-case]-product-sheet.html
```

## Supported Use Cases

- **Events**: Event organizers, conference planners, trade show managers
- **Hotels**: Hotel managers, front desk staff, hospitality teams
- **Vacation Rentals**: Property managers, Airbnb hosts, resort operators
- **Partner Assistants**: Partner organizations, resellers, channel partners
- **Nonprofit**: Nonprofit organizations, charities, foundations

## License

MIT

## Author

msg2ai
