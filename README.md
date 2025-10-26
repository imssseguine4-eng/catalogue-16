# The Weekly Saver - Static Blog (Minimalist Clean Edition)

This project is a static HTML and CSS blog built for CatalogueThisWeek.com. It is designed to be lightweight, fast, SEO-optimized, and fully responsive, using no JavaScript or external frameworks. This version features a modern and clean "Minimalist Clean" theme.

## Project Overview

The blog serves as a content marketing platform to provide value to users through informative and straightforward tips and strategies for saving at various supermarkets worldwide. With a focus on clean design and a direct tone of voice, it aims to drive traffic to the main `cataloguethisweek.com` site. All content is in English (US).

### Features

- **Pure HTML & CSS:** No JavaScript, ensuring maximum performance and compatibility.
- **Minimalist Clean Theme:** A professional, modern design using a black-and-white color palette with a single blue accent color, and the "Inter" sans-serif font for high readability.
- **Responsive Design:** A mobile-first layout built with CSS Grid and Flexbox, providing a seamless experience on all devices.
- **SEO-Optimized:** Clean, semantic HTML structure with unique meta tags (title, description, keywords) for each page.
- **Consistent UI:** A unified, user-friendly, and easy-to-navigate layout across all pages.

## File Structure

The project follows a simple and intuitive file structure:

```
/
|-- index.html                       # Main homepage
|-- offers.html                      # Offers by country sub-page
|-- about.html                       # "About Us" sub-page
|-- contact.html                     # Contact sub-page
|-- styles.css                       # Single stylesheet for all pages
|-- article-en-us-costco.html        # Example article page
|-- article-en-uk-waitrose.html      # Example article page
|-- article-en-ca-metro.html         # Example article page
|-- article-en-au-foodland.html      # Example article page
|-- article-en-za-checkers.html      # Example article page
|-- article-en-de-edeka.html         # Example article page
|-- README.md                        # This documentation file
```

## How to Add a New Article

1.  **Duplicate an Existing Article File:** Copy and paste an existing article HTML file (e.g., `article-en-us-costco.html`).
2.  **Rename the New File:** Use a URL-friendly and descriptive name (e.g., `article-en-fr-carrefour.html`).
3.  **Update the Content (in English):**
    -   Change the `<title>`, `<meta name="description">`, and `<meta name="keywords">` in the `<head>` section.
    -   Update the `<h1>` title in the `.article-header` section.
    -   Modify the publish date and category link in the `.article-meta` paragraph.
    -   Replace the article body with your new text, using semantic tags like `<h2>`, `<h3>`, `<p>`, `<ul>`, etc.
    -   Update the links in the "Related Articles" widget in the sidebar (`<aside>`).
4.  **Link to the New Article:** On the homepage (`index.html`), add a new article card linking to your new file.

## Customization

### Colors and Fonts

The primary colors, fonts, and other design elements are defined as CSS variables in the `:root` selector at the beginning of `styles.css`. You can easily change the site's look and feel by modifying these variables.

```css
:root {
    --background-color: #ffffff;
    --text-color: #333333;
    --heading-color: #000000;
    --accent-color: #007bff; /* A professional blue */
    --font-family-main: 'Inter', sans-serif;
    /* ... etc. */
}
```

### Content

All content is hard-coded directly into the HTML files. To change the text on any page, simply open the corresponding `.html` file and edit it directly.
