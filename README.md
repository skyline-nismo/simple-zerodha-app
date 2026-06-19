# Zerodha Landing Page Clone

A frontend clone of the [Zerodha](https://zerodha.com) landing page built using HTML and CSS. This project was developed as a hands-on exercise to practice Flexbox-based layouts, responsive design principles, and structured HTML markup.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How to Run Locally](#how-to-run-locally)
- [Screenshots](#screenshots)
- [What I Learned](#what-i-learned)
- [Future Improvements](#future-improvements)
- [Known Issues](#known-issues)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **Flexbox-based Layout**: The entire page structure — including the navbar and hero section — is built using CSS Flexbox, making the layout logic clean and predictable.
- **Clean UI Structure**: The markup mirrors the visual hierarchy of the original Zerodha landing page with a header, hero image, headings, and a call-to-action button.
- **Semantic HTML**: Logical use of HTML elements to ensure the document structure is readable and maintainable.
- **Lightweight**: No JavaScript frameworks or external CSS libraries — just plain HTML and CSS.

---

## Tech Stack

| Technology | Usage                     |
|------------|---------------------------|
| HTML5      | Page structure and markup |
| CSS3       | Styling and layout        |

No build tools, package managers, or external dependencies are required.

---

## Project Structure

```
simple-zerodha-app/
├── index.html          # Main HTML file — entry point of the application
├── style.css           # Stylesheet for layout and visual styling
├── logo.svg            # Zerodha logo (SVG format)
├── line-icon.svg       # Decorative icon asset
├── body-image.png      # Hero section illustration
├── menu-line.png       # Hamburger menu icon
├── .gitignore          # Git ignore rules
└── README.md           # Project documentation (this file)
```

---

## How to Run Locally

This is a static website. No installation or build step is required.

**Option 1: Open directly in a browser**

1. Download or clone this repository:
   ```bash
   git clone https://github.com/your-username/simple-zerodha-app.git
   ```
2. Navigate into the project folder:
   ```bash
   cd simple-zerodha-app
   ```
3. Open `index.html` directly in your browser by double-clicking the file, or drag and drop it into any modern browser window.

**Option 2: Use VS Code with Live Server (Recommended)**

1. Open the project folder in [Visual Studio Code](https://code.visualstudio.com/).
2. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension if you haven't already.
3. Right-click on `index.html` in the Explorer panel and select **"Open with Live Server"**, or click the **"Go Live"** button in the VS Code status bar.
4. The page will open in your default browser at `http://127.0.0.1:5500`.

---

## Screenshots

> Screenshots will be added once the project UI is finalized.

```
[ Hero Section Screenshot Placeholder ]
[ Navbar Screenshot Placeholder ]
```

---

## What I Learned

Working on this project reinforced several core frontend development concepts:

- **Flexbox Layout**: Learned how to use `display: flex`, `justify-content`, and `align-items` to align and distribute elements horizontally and vertically without relying on floats or positioning hacks.
- **Responsive Design Principles**: Understood how to think in terms of flexible, fluid containers rather than fixed pixel-based widths.
- **HTML Document Structure**: Practiced writing well-structured HTML with a clear separation between the navigation area, hero section, and content blocks.
- **CSS Styling Techniques**: Applied inline and external styling to control spacing (padding, margin), colors, borders, font sizes, and border radius for UI components like buttons.
- **Working with Assets**: Learned how to reference local image and SVG assets in HTML using relative paths.

---

## Future Improvements

The following enhancements are planned or recommended for future iterations:

- **Media Queries**: Add breakpoints using `@media` rules to ensure the layout adapts properly across mobile, tablet, and desktop screen sizes.
- **Hamburger Menu**: Implement a functional mobile navigation menu that toggles visibility using JavaScript.
- **External Stylesheet**: Migrate all inline styles from `index.html` into `style.css` for a cleaner separation of concerns.
- **Component-Based Structure**: Refactor the page into logical, reusable sections with clearly scoped class names (e.g., BEM naming convention).
- **Accessibility Improvements**: Add `alt` attributes to all images, improve color contrast ratios, and ensure keyboard navigability throughout the page.
- **SEO Optimization**: Add `<meta>` description tags, Open Graph tags, and proper heading hierarchy.

---

## Known Issues

- **Inline Styles**: A significant portion of the styling is written as inline `style` attributes directly on HTML elements. This reduces maintainability and makes it harder to apply global theme changes. This is a known limitation of the current version and is tracked under Future Improvements.
- **Not Fully Responsive**: The layout may not render optimally on small screen sizes (below 768px) since media queries have not yet been implemented.
- **Missing `alt` Text**: Some images currently lack descriptive `alt` attributes, which affects accessibility and SEO.

---

## Contributing

Contributions are welcome. If you would like to suggest an improvement or report a bug, please follow these steps:

1. Fork this repository.
2. Create a new branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes and commit them:
   ```bash
   git commit -m "Add: brief description of your change"
   ```
4. Push the branch to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
5. Open a Pull Request against the `main` branch of this repository.

Please keep pull requests focused and well-described. For major changes, consider opening an issue first to discuss your proposal.

---

## License

This project is licensed under the [MIT License](LICENSE).

> **Disclaimer**: This project is built for educational purposes only. It is not affiliated with, endorsed by, or connected to Zerodha Broking Ltd. in any way. All brand assets referenced belong to their respective owners.
