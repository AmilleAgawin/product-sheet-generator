---
name: product-sheet-generator
description: Generate professional HTML product sheets for AI Ambassador use cases. Creates self-contained HTML files with consistent branding, responsive design, and use-case-specific accent colors.
---

# Product Sheet Generator

This skill generates professional, self-contained HTML product sheets for AI Ambassador marketing materials. The product sheets feature consistent branding, responsive design, and use-case-specific accent colors.

## Color Scheme

### Main Colors (used across all product sheets)
- **Navy**: `#033367` - Primary color for headings, text, and backgrounds
- **Teal**: `#08bec3` - Secondary color for accents and highlights
- **Orange**: `#ff914d` - Supporting accent color
- **Ink**: `#10213a` - Dark text color
- **Muted**: `#61728a` - Secondary text color
- **Soft**: `#f4fbfc` - Light background color
- **Line**: `#d9edf0` - Border color
- **White**: `#fff` - White color

### Accent Colors (use case specific)
- **Events**: `#3eb489` (green)
- **Hotels**: `#ff914d` (orange)
- **Vacation Rentals**: `#6a4c93` (purple)
- **Partner Assistants**: `#00b0ff` (blue)
- **Nonprofit**: `#5e17eb` (purple)

## Product Sheet Structure

Each product sheet follows this structure:

1. **Header**: Logo and badge
2. **Hero Section**: Title, description, CTA buttons, stats
3. **Key Benefits**: Grid of benefit cards
4. **Core Features**: Grid of feature cards
5. **Automation and Insights**: Split section with lists
6. **Why AI Ambassador**: Description with info cards
7. **Footer**: Call-to-action
8. **Contact Section**: Contact info and social media

## Use This Skill When

You need to create a product sheet for:
- Events industry
- Hotels and hospitality
- Vacation rentals
- Partner assistants
- Nonprofit organizations

## Quick Start

```
Use product-sheet-generator to create a product sheet for [use case]
```

## Required Information

To generate a product sheet, provide:

1. **Use Case**: One of: events, hotels, vacation-rentals, partner-assistants, nonprofit
2. **Title**: Main headline (e.g., "Smarter Guest Experiences")
3. **Subtitle**: Subtitle text (e.g., "For Hotels")
4. **Lead Paragraph**: Brief description (2-3 sentences)
5. **Badge Text**: Header badge text
6. **CTA Button Text**: Primary call-to-action text
7. **Pill Text**: Secondary button text (optional)
8. **Stats**: 3 statistics with labels
9. **Benefits**: 4-6 key benefits with icons
10. **Features**: 4-6 core features with icons
11. **Target Audience**: Who this is for
12. **Image References**: Paths to logo and hero images

## Output Format

The skill generates a single, self-contained HTML file with:
- Embedded CSS styles
- Responsive design (mobile, tablet, desktop)
- Print-friendly styles
- No external dependencies

## File Naming Convention

Save as: `[use-case]-product-sheet.html` in `/docs/pdf/`

Examples:
- `events-product-sheet.html`
- `hotels-product-sheet.html`
- `vacation-rentals-product-sheet.html`
- `partner-assistants-product-sheet.html`
- `nonprofit-product-sheet.html`

## Customization

For each use case, the skill will:
1. Apply the correct accent color throughout the design
2. Customize content sections based on the target audience
3. Adjust features and benefits to match industry needs
4. Update stats and metrics relevant to the use case
