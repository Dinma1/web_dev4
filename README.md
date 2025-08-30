# Responsive Multi-Section Webpage

A clean, modern responsive webpage layout built with CSS Grid and Flexbox.

## Features

- **CSS Grid Layout**: Uses modern grid system for main page structure
- **Responsive Design**: Mobile-first approach with breakpoint at 768px
- **Semantic HTML**: Proper use of header, nav, main, aside, and footer elements
- **Flexbox Navigation**: Horizontal navigation that stacks vertically on mobile
- **Cross-browser Compatible**: Works on all modern browsers

## Structure

```
├── index.html          # Main HTML file with embedded CSS
├── Header              # Site title and branding
├── Navigation          # 5-item horizontal menu
├── Main Content        # Primary content area (2/3 width on desktop)
├── Sidebar             # Secondary content (1/3 width on desktop)
└── Footer              # Copyright information
```

## Layout Breakdown

### Desktop (768px+)
- Header spans full width
- Navigation displays horizontally
- Main content and sidebar in 2:1 ratio columns
- Footer spans full width

### Mobile (<768px)
- All sections stack vertically
- Navigation becomes vertical menu
- Content and sidebar take full width

## CSS Grid Areas

```css
grid-template-areas: 
  "header"
  "nav"
  "main"
  "footer";
```

## Quick Start

1. Save the HTML code as `index.html`
2. Open in any web browser
3. Resize window to see responsive behavior

## Browser Support

- Chrome 57+
- Firefox 52+
- Safari 10.1+
- Edge 16+

## Customization

- **Colors**: Modify background colors in CSS variables
- **Breakpoint**: Change `768px` to your preferred mobile breakpoint
- **Grid Ratios**: Adjust `2fr 1fr` in main grid-template-columns
- **Typography**: Replace Arial with your preferred font stack

## License

Free to use and modify.
