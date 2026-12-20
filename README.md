# Saneat Al Patron

A bilingual online platform for a pattern-making studio: courses, a blog, members-only videos, a custom pattern order form, and an admin dashboard to manage all of it.

The storefront and the dashboard are server-rendered PHP on top of MySQL, with an Arabic-first interface and a light RTL layout.

**The code is private.** This repository is the showcase: screenshots of every page and a walkthrough of how the site works. The source lives in a private repository. For access or questions, reach me on [LinkedIn](https://www.linkedin.com/in/yousefrashad06/).

## Home page

![Home page](screenshots/index.jpg)

The home page opens on a full-bleed slider that is editable from the dashboard, then a strip of three feature cards, a three-step "how it works" section, and customer reviews pulled from the database.

## Courses

![Course collection](screenshots/courses.jpg)

The course list is filtered by category, with each card showing its thumbnail, title and price. Each course stores two prices, one in Egyptian pounds and one in US dollars, and the page shows the one that matches the visitor.

![Course details, Egyptian visitor](screenshots/course-details.jpg)

*The same course page for an Egyptian visitor: 4,850 EGP, PayMob enabled, PayPal greyed out.*

![Course details, visitor outside Egypt](screenshots/course-details-usd.jpg)

*For a visitor outside Egypt: $120, PayPal enabled, PayMob greyed out.*

Each course has its own page: description, requirements, price, and an enrol button. The content of both fields is written in the dashboard, in English and Arabic.

### Price and payment by location

Both captures above are the same page and the same course; only the visitor's country differs.

On the first visit the site resolves the visitor's country from their IP address (checkip.dyndns.com, then ipinfo.io), keeps it in the session, and compares it to `EG`:

- **Egypt:** the EGP price, PayMob enabled, PayPal greyed out
- **Everywhere else:** the USD price, PayPal enabled, PayMob greyed out

Both prices are entered per course in the dashboard. The country can be changed by hand on the customer's profile page.

## Custom pattern orders

![Custom pattern order form](screenshots/custom-order.jpg)

The custom order page is the largest form on the site. It takes the customer's measurements in two blocks (upper and lower body), pattern preferences, fabric, a reference video, and an optional set of uploaded design files, then saves the order for the studio to work from.

## Blog

![Blog list](screenshots/blog.jpg)

![Blog article](screenshots/blog-detail.jpg)

Articles support a featured image, up to four additional photos, an embedded YouTube video, and rich text with inline images, each field in English and Arabic.

## Videos

![Video library](screenshots/videos.jpg)

The video library groups videos by category and opens each one in a player page with related videos alongside. A video can be marked members-only, which shows a lock and a sign-in prompt to signed-out visitors instead of the thumbnail.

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

The dashboard is Arabic and right-to-left, with a separate screen for each content type: users, courses, blog posts, videos, sliders (English and Arabic), reviews, inquiries, custom pattern orders, and published patterns. Most of the storefront is fed from these screens: courses, blog posts, videos, sliders, reviews and the custom order settings, including the measurement guide video. A few display strings are still written into the templates, such as the instructor name on a course card.

## How it is built

- **PHP 8**, no framework: plain pages, `mysqli` for most screens and PDO where prepared statements carry the load
- **MySQL / MariaDB** with `utf8mb4`, which the Arabic content needs
- **HTML, CSS, JavaScript**: jQuery, Slick for the slider, Bootstrap's grid, Animate.css for the hero
- **Fonts and icons**: Google Fonts, Font Awesome, Linearicons
- **Auth**: `password_hash()` / `password_verify()`, with a session flag separating customers from the admin dashboard
- **Location pricing**: visitor country resolved from the IP address on the first visit and kept in the session, which decides the currency and the payment button

## Notes

- The database in the screenshots is a local copy. Customer accounts, orders and reviews are invented.
- The slider images, the categories, the studio's photos and the page layouts are the studio's own. The course text, the blog article and the video descriptions are samples written for this showcase: they are written in the studio's voice and cover pattern making, but they are not the studio's own words. The videos they link to are real, public YouTube videos by other people, credited by title in the dashboard.
- A few placeholder values inside the real content were tidied for the screenshots, such as a course requirement field that held a string of digits.
- The IP lookup token is read from the environment (`IPINFO_TOKEN`) rather than being written into the code.
- The contact page deliberately shows no street address, phone number or email address that belongs to the studio.
- Customer uploads (profile photos and the PDFs of custom pattern orders) are not part of the published code.
