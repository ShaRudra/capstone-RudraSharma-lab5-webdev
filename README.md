# SkillNest — Online Learning Platform

**Course:** Web Development I  
**Assignment:** Lab Assignment 5 — Capstone: Responsive Website Project  
**Theme:** Online Learning Platform

## Project overview

SkillNest is a responsive, single-page online learning platform interface built with HTML5 and CSS3. It presents learning categories and featured courses, and includes learner reviews, pricing plans, and a contact form. The design uses a blue and violet colour palette, custom SVG illustrations, patterned section backgrounds, and responsive card layouts.

## Project structure

```text
SkillNest/
├── index.html
├── style.css
├── README.md
├── images/
│   ├── business.svg
│   ├── course-analytics.svg
│   ├── course-python.svg
│   ├── course-web.svg
│   ├── design.svg
│   ├── development.svg
│   ├── hero-learning.svg
│   ├── languages.svg
│   ├── learning-pattern.svg
│   ├── music.svg
│   └── science.svg
└── screenshots/
    ├── website_computer_view.png
    └── website_mobile_view.png
```

## Sections and features

1. **Header and navigation** — SkillNest branding, internal navigation links, and a sign-up call to action. A skip-to-main-content link is provided for keyboard and assistive-technology users.
2. **Hero banner** — Main heading, supporting description, course search field, and “Find Courses” call to action. The hero uses a custom SVG learning illustration as its background.
3. **Popular categories** — Six linked category cards: Development, Design, Business, Languages, Science, and Music. Each card uses a local SVG illustration.
4. **Featured courses** — Three course cards with course artwork, course details, instructor information, ratings, and pricing.
5. **Course filters** — Level, price, and certificate controls. These are front-end demonstration controls; no course database or server-side filtering is connected.
6. **Learner reviews** — Testimonial cards presented on a patterned section background.
7. **Pricing** — Subscription plan cards for the available plan options.
8. **Contact** — A contact form with labeled fields and required-field guidance.
9. **Footer** — Supporting navigation and contact/social information.

## HTML and CSS techniques

- Semantic HTML elements are used to organize the page, including `header`, `nav`, `main`, `section`, `article`, `aside`, `form`, and `footer`.
- Flexbox is used for alignment and horizontal/vertical component layouts, including navigation and other grouped interface elements.
- CSS Grid is used for the category, course, review, and pricing card layouts.
- CSS custom properties in `:root` define reusable design values such as colours, spacing, and other styling settings.
- Relative and responsive sizing units are used, including `rem`, percentages, and `clamp()`.
- Hover states, transitions, shadows, gradients, and a keyframe animation provide visual feedback and polish.
- A reduced-motion media query respects users who prefer less animation.
- Images are stored locally in the `images/` directory and referenced using relative paths. Informative course images include descriptive alternative text; decorative category illustrations use empty alt text.

## Responsive breakpoints

| Breakpoint | Purpose |
|---|---|
| `1024px` and below | Adjusts wider desktop layouts for smaller screens. |
| `768px` and below | Adapts navigation and content grids for tablet and smaller screens. |
| `480px` and below | Further adjusts spacing, typography, and layouts for small phones. |

A `prefers-reduced-motion` rule is also included for users who request reduced motion.

## How to run the project

1. Download or clone the project folder.
2. Keep `index.html`, `style.css`, and the `images/` directory together.
3. Open `index.html` in a modern web browser.

No build tools or local server are required for the static page. An internet connection may be required for any externally hosted font resources referenced by the page.

## Project limitations

This is a static front-end assignment. The search field, account call to action, contact form, and filter controls demonstrate the interface; they are not connected to authentication, a course service, payment processing, or server-side form submission.

## Assignment deliverables

The project is organized around the required `index.html`, `style.css`, `images/`, and `README.md` files. Desktop and mobile screenshots are included in `screenshots/`. If the site is published using GitHub Pages, its URL can be added here:

**GitHub Pages:** _Add the published URL here after deployment._
