# Skeleton Toy Apps

Create small HTML toy apps using the [Skeleton CSS framework](http://getskeleton.com/). Each app gets linked in the main `index.html` for navigation.

## Quick Start

1. **Create app**: `mkdir apps/my-app` then add `apps/my-app/index.html`
2. **Use frameworks**: Include Skeleton CSS and shared styles:
   ```html
   <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/skeleton/2.0.4/skeleton.min.css">
   <link rel="stylesheet" href="../../shared/styles.css">
   ```
3. **Add to index**: Add `<li><a href="apps/my-app/index.html">my-app</a></li>` to main index.html

## Directory Structure
```
root/
├─ apps/
│  └─ my-app/
│     └─ index.html
├─ shared/
│  └─ styles.css
├─ index.html
└─ CLAUDE.md
```

## Shared Styling

Use the shared stylesheet (`shared/styles.css`) for consistent styling across all apps:

**Included in shared styles:**
- Base typography and colors
- Panel styling (`.panel` class for containers)
- Form controls (`.control-group`, `.value-display`)
- Results sections (`.results`, `.result-row`)
- Chart containers (`.chart-container`, `.chart-title`)
- Accessibility helpers (`.sr-only`, `.skip-link`)
- Responsive mobile adaptations

**App-specific styles only:**
- Unique layouts or components
- App-specific animations or interactions
- Custom grid systems (like index.html app grid)

## Accessibility

Follow [European Accessibility Act (EAA)](https://ec.europa.eu/social/main.jsp?catId=1202) guidelines to ensure apps are usable by everyone:

- Use semantic HTML elements
- Provide sufficient color contrast (minimum 4.5:1 for normal text)
- Include proper ARIA labels where needed
- Ensure keyboard navigation works
- Use clear, readable fonts and appropriate sizing

## JavaScript Style

Follow [Standard JavaScript](https://raw.githubusercontent.com/standard/standard/refs/heads/master/RULES.md) style, and generally use modern JS without semicolons:

```javascript
const updateValues = () => {
  const ampPower = parseFloat(slider.value)
  const result = calculate(ampPower)

  element.textContent = `Result: ${result}`
  updateChart(result)
}

// Event listeners
slider.addEventListener('input', updateValues)
updateValues()
```

## Testing & Screenshots

**Always test apps on both desktop and mobile before considering them complete.** Use Playwright to capture screenshots and verify readability:

```bash
# Install
npm install -D @playwright/test && npx playwright install

# Desktop screenshot (test readability on large screens)
npx playwright screenshot --full-page file://$(pwd)/apps/my-app/index.html my-app-desktop.png

# Mobile screenshot (test readability on small screens - critical!)
npx playwright screenshot --device="iPhone 13" --full-page file://$(pwd)/apps/my-app/index.html my-app-mobile.png
```

**Requirements:**
- Text must be clearly readable on both desktop and mobile
- Mobile text should be large enough for easy reading on small screens
- Test with iPhone 13 viewport (390x844) as minimum mobile target

