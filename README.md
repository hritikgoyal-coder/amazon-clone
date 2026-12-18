# Amazon Homepage Clone

A front-end clone of the Amazon homepage, created using **HTML5 and CSS3**. This project recreates the main layout of an e-commerce homepage, including the navigation bars, search area, promotional banner, shopping category cards, and footer.

## Preview

Add a screenshot of your project to the repository and name it `screenshot.png`. Then this section will display it:

![Amazon Homepage Clone](screenshot.png)

## Features

- Amazon-style top navigation bar
- Delivery location section
- Search bar with category selector
- Sign-in, returns, orders, and cart sections
- Secondary navigation panel
- Hero banner with a promotional message
- Eight shopping category cards:
  - Clothes
  - Health & Personal Care
  - Furniture
  - Electronics
  - Beauty Picks
  - Pet Care
  - New Arrivals in Toys
  - Fashion Trends
- Multi-column footer with informational links
- Hover border effects on navigation items

## Technologies Used

- **HTML5** — page structure and content
- **CSS3** — styling, layout, Flexbox, backgrounds, and hover effects
- **Font Awesome** — icons used in the navigation (when its stylesheet is included)

## Project Structure

Keep the HTML, CSS, and image files together in the same project folder:

```text
amazon-homepage-clone/
│
├── amazoon.html
├── amazoon.css
├── amazon_logo.png
├── hero_image.jpg
├── box1_image.jpg
├── box2_image.jpg
├── box3_image.webp
├── box4_image.webp
├── box5_image.webp
├── box6_image.webp
├── box7_image.webp
└── box8_image.jpg
```

> **Important:** The HTML currently refers to `box3_image.jpg`, `box4_image.jpg`, `box5_image.jpg`, `box6_image.jpg`, and `box7_image.jpg`, while the uploaded versions of those images are `.webp` files. Either rename/convert those files to match the HTML paths, or update the corresponding image paths in `amazoon.html`. The CSS also refers to `hero_image.jpg`; add that image to the folder or change the CSS path to an image you have.

## How to Run

1. Download or clone this repository.
2. Make sure the image filenames and extensions match the paths used in the HTML and CSS.
3. Open `amazoon.html` in your browser.

You can also open the project folder in Visual Studio Code and use the **Live Server** extension to preview the page.

## GitHub Setup

```bash
git init
git add .
git commit -m "Add Amazon homepage clone"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with your GitHub username and repository name.

## Learning Outcomes

This project provides practice with:

- Writing semantic HTML structure
- Connecting external CSS files
- Using CSS Flexbox
- Styling navigation bars and search layouts
- Working with background images
- Creating reusable CSS classes
- Adding hover effects
- Organizing assets for a front-end project

## Disclaimer

This is an educational front-end practice project inspired by Amazon's homepage. It is not an official Amazon website and is not affiliated with or endorsed by Amazon.
