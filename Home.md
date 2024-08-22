# Theming

General color themes are located in `client/src/assets/styles/themes.css`.

Icon color themes are located in `client/src/components/Form.tsx` and `client/src/components/ProductCard.tsx`, in the `getIconColor` method.

You can copy this template and edit/add the necessary information that fits your needs.

- Replace 'Theme Name' and 'theme-name' with your theme's name.
  - The hyphen is not necessary, but recommended when writing CSS class names with multiple words (alternative to spaces).
  - The period preceding *theme-name* is necessary.
- Replace 'colorHere' with values (supported by CSS) representing your desired color.
```css
/* themes.css */

/**************
 * Theme Name *
 **************/
/* App.tsx */
#app-wrapper.theme-name {
  background-color: colorHere;
}

/* Header.tsx */
#header-container.theme-name {
  border-bottom: 1px solid colorHere;
  color: colorHere;
}

.btn-icon.theme-name {
  color: colorHere;
}

#header-actions-container.theme-name button:hover {
  background-color: colorHere;
}

/* ProductCard.tsx */
#productcard-container.theme-name {
  border: 1px solid colorHere;
  background-color: colorHere;
}

#productcard-name.theme-name {
  color: colorHere;
}

/* IconLabel.tsx */
#iconlabel-container.theme-name span {
  color: colorHere;
}

/* Form.tsx */
#form-container.theme-name {
  background-color: colorHere;
}

#form-heading.theme-name {
  border-bottom: 2px solid colorHere;
  color: colorHere;
}

.form-input.theme-name {
  border: 1px solid colorHere;
  color: colorHere;
  background-color: colorHere;
}

.form-input:focus.theme-name {
  box-shadow: 0 0 0 1pt colorHere;
  background-color: colorHere;
}

.required-notif.theme-name {
  color: colorHere;
  background-color: colorHere;
}

#form-btn-submit.theme-name {
  color: colorHere;
  background-color: colorHere;
}

#form-btn-submit:hover.theme-name {
  background-color: colorHere;
}

#form-btn-submit:active.theme-name {
  background-color: colorHere;
}
```

## Icon Themes

Add a new else-if branch with your theme name as it would appear in CSS (e.g. `theme-name`).

Replace `colorHere` (inside the double-quotes) with a color value for the given icon name.
```js
// Form.tsx and ProductCard.tsx
...
else if (theme === "replace-this-with-your-theme-name") {
  switch(icon) {
    case "faCalendar":         return "colorHere";
    case "faMoneyBill":        return "colorHere";
    case "faBriefcaseMedical": return "colorHere";
    case "faTableCellsLarge":  return "colorHere";
    case "faArrowsRotate":     return "colorHere";
    case "faTrash":            return "colorHere";
    default: return "#000";
  }
}
...
```