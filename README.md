# Saneat Al Patron

A bilingual online platform for a pattern-making studio: courses, a blog, members-only videos, a custom pattern order form, and an admin dashboard to manage all of it.

The storefront and the dashboard are server-rendered PHP on top of MySQL, with an Arabic-first interface and a light RTL layout.

**The code is private.** This repository is the showcase: screenshots of every page and a walkthrough of how the site works. The source lives in a private repository. For access or questions, reach me on [LinkedIn](https://www.linkedin.com/in/yousefrashad06/).

## Home page

![Home page](screenshots/index.jpg)

The home page opens on a full-bleed slider that is editable from the dashboard, then a strip of three feature cards, a three-step "how it works" section, and customer reviews pulled from the database.

## Courses

![Course collection](screenshots/courses.jpg)

The course list is filtered by category, with each card showing its thumbnail, title, price in EGP and USD, and whether it is a members-only course.

![Course details](screenshots/course-details.jpg)

Each course has its own page: description, requirements, price, and an enrol button. The content of both fields is written in the dashboard, in English and Arabic.

## Custom pattern orders

![Custom pattern order form](screenshots/custom-order.jpg)

The custom order page is the largest form on the site. It takes the customer's measurements in two blocks (upper and lower body), pattern preferences, fabric, a reference video, and an optional set of uploaded design files, then saves the order for the studio to work from.

## Blog

![Blog list](screenshots/blog.jpg)

![Blog article](screenshots/blog-detail.jpg)

Articles support a featured image, up to four additional photos, an embedded YouTube video, and rich text with inline images, each field in English and Arabic.

## Videos

![Video library](screenshots/videos.jpg)

The video library marks members-only videos with a lock and a sign-in prompt, and opens the rest in a player page with related videos alongside.

## Account

![Customer profile](screenshots/profile.jpg)

Customers sign up, sign in, and keep their contact details and delivery address on their profile page. Orders and custom pattern requests are attached to the account.

## Contact

![Contact page](screenshots/contact.jpg)

The contact page pairs a form that writes into an inquiries table with a plain map of Egypt. The footer and the contact card carry the studio name and country only, with no street address or phone number.

## About

![About page](screenshots/about.jpg)

## Admin dashboard

![Users dashboard](screenshots/dashboard-users.jpg)

![Courses dashboard](screenshots/dashboard-courses.jpg)

![Custom orders dashboard](screenshots/dashboard-orders.jpg)

The dashboard is Arabic and right-to-left, with a separate screen for each content type: users, courses, blog posts, videos, sliders (English and Arabic), reviews, inquiries, custom pattern orders, and published patterns. Every public page is fed from these screens, so nothing on the storefront is hard-coded.

## How it is built

- **PHP 8**, no framework: plain pages, `mysqli` for most screens and PDO where prepared statements carry the load
- **MySQL / MariaDB** with `utf8mb4`, which the Arabic content needs
- **HTML, CSS, JavaScript**: jQuery, Slick for the slider, Bootstrap's grid, Animate.css for the hero
- **Fonts and icons**: Google Fonts, Font Awesome, Linearicons
- **Auth**: `password_hash()` / `password_verify()`, with a session flag separating customers from the admin dashboard

## Notes

- The database in the screenshots is a local copy. Customer accounts, orders and reviews are invented for the screenshots; the courses, articles, videos and slider images are the studio's own content.
- A few placeholder values inside the real content were tidied for the screenshots, such as a course requirement field that held a string of digits.
- The contact page deliberately shows no street address, phone number or email address that belongs to the studio.
- Customer uploads (profile photos and the PDFs of custom pattern orders) are not part of the published code.
