# Copilot Instructions for the Zingen Project

Welcome to the Zingen project! This document provides essential guidelines for AI coding agents to be productive and aligned with the project's structure and conventions.

## Project Overview

Zingen is a front-end project structured around HTML and CSS. The project focuses on creating a modular and maintainable design system. The key directories are:

- `index.html`: The main entry point for the project.
- `assets/icons/`: Contains icon assets used throughout the project.
- `styles/`: Houses all CSS files, organized by functionality.
  - `buttons.css`: Styles for buttons.
  - `global.css`: Global styles applied across the project.
  - `index.css`: Entry point for importing and combining all styles.
  - `social.css`: Styles specific to social media components.
  - `utility.css`: Utility classes for common patterns.

## Key Conventions

1. **CSS Organization**:

   - Each CSS file in `styles/` serves a specific purpose. Avoid mixing unrelated styles.
   - Use `utility.css` for reusable utility classes (e.g., spacing, alignment).

2. **Class Naming**:

   - Follow a BEM-like convention for class names:
     - Block: `.button`
     - Element: `.button__icon`
     - Modifier: `.button--primary`

3. **Icons**:
   - Store all icons in `assets/icons/`.
   - Reference icons using relative paths in the HTML.

## Developer Workflows

- **Adding New Styles**:

  1. Create a new CSS file in `styles/` if the styles belong to a new category.
  2. Import the new file in `index.css` to ensure it is included in the build.

- **Testing Styles**:
  - Open `index.html` in a browser to verify changes visually.

## Examples

### Utility Classes

Utility classes in `utility.css` are designed for quick adjustments. For example:

```css
/* utility.css */
.margin-top-small {
  margin-top: 8px;
}
.text-center {
  text-align: center;
}
```

### Social Media Styles

The `social.css` file contains styles for social media components. Example:

```css
/* social.css */
.social-icon {
  width: 24px;
  height: 24px;
}
```

## Integration Points

- Ensure all new styles are imported in `index.css`.
- Use consistent class naming to maintain readability and reusability.

## Notes for AI Agents

- Focus on modularity: Keep styles scoped to their respective files.
- Avoid inline styles in `index.html` unless absolutely necessary.
- When in doubt, refer to existing patterns in the `styles/` directory.

---

Feel free to update this document as the project evolves! If any section is unclear or incomplete, please provide feedback for improvement.
