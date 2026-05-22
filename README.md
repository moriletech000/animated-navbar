# Animated Bottom Navigation

A modern, animated bottom navigation bar with smooth transitions and interactive effects.

## Features

- Smooth animated bubble that follows the active navigation item
- Color-coded navigation items with unique accent colors
- Ripple effect on click
- Bounce animation when switching tabs
- Responsive design with hover effects
- Clean, minimal interface

## Navigation Items

The navigation bar includes five sections:

1. **Home** - Orange accent
2. **Videos** - Cyan accent
3. **Profile** - Green accent
4. **About** - Purple accent
5. **Contact** - Blue accent

## Technologies Used

- HTML5
- CSS3 (Custom Properties, Animations, Flexbox)
- Vanilla JavaScript

## How to Use

Simply open `index.html` in a web browser. Click on any navigation item to see the animated transition effect.

## Customization

You can customize the navigation by modifying the CSS variables in the `:root` selector:

- `--nav-bg`: Navigation background color
- `--bubble-size`: Size of the animated bubble
- `--icon-size`: Size of navigation icons
- `--transition`: Animation timing function

To change accent colors, modify the `--accent-color` values for each `nav-item[data-index]` selector.

## Browser Compatibility

Works on all modern browsers that support CSS custom properties and ES6 JavaScript.
