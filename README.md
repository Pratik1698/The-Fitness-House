# The Fitness House – Arag

A fast, responsive static website for **The Fitness House**, a fitness studio and gym located near Vitthal Mandir in **Arag, Maharashtra, India**, coached by **Pravin Umesh Joshi**.

Built with semantic **HTML5**, modular **CSS3**, **Vanilla JavaScript**, and lightweight **Three.js** accents in a black, gold (`#D4A017`), and warm white (`#F3EFE6`) visual identity—with zero framework overhead or build step required.

---

## Live Website

> **Production URL:** `https://the-fitness-house.vercel.app/`

---

## Screenshots

### **Desktop View:**
  ![Desktop View](assets/screenshots/image.png)
  ![Desktop View](assets/screenshots/image-2.png)
  ![Desktop View](assets/screenshots/image-3.png)
### **Mobile View:**
  ![Desktop View](assets/screenshots/image-4.png)
  ![Desktop View](assets/screenshots/image-5.png)

---

## Features

- **Responsive Navigation & Mobile Drawer (`js/navigation.js`)**
  - Fixed header with scroll state, active section tracking, and an accessible Instagram icon link in both desktop and mobile layouts.
  - Mobile drawer (`<= 800px`) with keyboard focus entry, `Escape` key closing, outside-click dismissal, and a keyboard `Skip to main content` link.
- **Hero Section (`#home`)**
  - Full-viewport hero with priority-loaded exterior photography (`fetchpriority="high"`), gradient scrim, WhatsApp trial CTA, membership CTA, and a decorative Three.js black-and-gold Olympic dumbbell (`#heroThreeStage`).
- **About Section (`#about`)**
  - Asymmetrical two-column editorial layout featuring coach photography with subtle scroll parallax (`js/main.js`), the Marathi tagline (`तंदुरुस्त शरीर • मजबूत मन • उत्तम जीवन`), three training pillars (_Strength_, _Discipline_, _Consistency_), and a rotating Three.js gold double-ring emblem (`#aboutThreeStage`).
- **Gallery & Accessible Lightbox (`#gallery`, `js/gallery.js`)**
  - Responsive grid combining 4 curved gold-bordered photo cards (_Pravin Joshi_, _The Entrance_, _Strength Station_, _Fuel & Focus_) with a centered `9:16` portrait gym reel (`assets/videos/gym3.mp4`).
  - Interactive lightbox modal (`role="dialog"`, `aria-modal="true"`) supporting keyboard (`ArrowLeft`, `ArrowRight`, `Escape`), thumbnail buttons, and touch-swipe navigation.
- **Gym Tour Video (`#watch`, `js/video.js`)**
  - Inline tour video (`assets/videos/tour.mp4` with `assets/images/tour-poster.jpg`) featuring center play/pause and mute/unmute audio controls.
- **Training Programs (`#programs`)**
  - Three program cards (_Natural Fat Loss_, _Weight Gain_, _Cardio & Fitness_) with pre-filled WhatsApp enquiry links and subtle desktop pointer-driven 3D perspective tilt.
- **Membership Plans (`#membership`)**
  - Four transparent plan cards (_1 Month_, _3 Months_, _6 Months_, _1 Year_) with direct plan-specific WhatsApp join links and depth-tilt interactions (`data-depth-tilt`).
- **Visit, Contact, Google Reviews & Map (`#visit`)**
  - Two-column contact and location layout with clickable phone (`tel:+917385846525`), WhatsApp CTA, opening hours card (_When We're Open_), Google Maps embed, and _Get Directions_ link.
  - Compact **Google Customer Reviews** card (`5.0` stars · `23 Google reviews` static reference) linking directly to the Google Business Profile listing.
- **Footer (`footer.site-footer`)**
  - Three-column dark footer with brand identity, quick section anchor links, contact details, hours summary, and gym/coach Instagram links.
- **Performance, Accessibility & SEO**
  - Lazy-loaded Three.js (`three@0.170.0` ESM) using a single shared offscreen `WebGLRenderer`, DPR capping (`<= 1.5` desktop, `<= 1.25` tablet/mobile), `IntersectionObserver` & `visibilitychange` pausing, `webglcontextlost` handling, and static SVG fallbacks for `prefers-reduced-motion: reduce`.
  - `<main>` landmark, sequential `H1 → H2 → H3` headings, descriptive `alt` and intrinsic `width`/`height` image attributes, `loading="lazy"` on below-the-fold images, Open Graph & Twitter Card metadata, and valid `ExerciseGym` JSON-LD structured data.

---

## How This Website Helps the Business

This website is designed to support both the gym's local presence and the decision-making process of prospective members.

### Benefits for the Gym Owner / Business

- **Stronger Online Presence:** Establishes a professional digital identity for The Fitness House in Arag, making the gym easier to discover and recognize.
- **More Membership Enquiries:** Direct WhatsApp enquiry and membership buttons make it easier for interested visitors to contact the gym.
- **Transparent Membership Information:** Clearly displays all four membership plans and their prices, helping potential members make informed decisions.
- **Builds Trust and Credibility:** Real gym photographs, coach information, training programs, Google ratings, and customer reviews help visitors understand the gym before visiting.
- **Better Business Visibility:** Google Maps integration, directions, and business information help potential customers locate the gym.
- **Promotes Training Services:** Dedicated program sections showcase Natural Fat Loss, Weight Gain, and Cardio & Fitness offerings.
- **Social Media Connectivity:** Instagram links connect website visitors to the gym's social media presence.
- **Reduced Repeated Enquiries:** Visitors can independently check opening hours, available programs, membership prices, and location.

### Benefits for Gym Visitors / Potential Members

- **Easy Gym Discovery:** Find essential information about the gym in one place.
- **Compare Membership Plans:** Understand pricing and membership durations before contacting the gym.
- **Know the Training Options:** Explore available fitness programs and decide which may suit their goals.
- **See the Actual Gym:** View real photographs and the gym tour video before visiting.
- **Convenient Communication:** Contact the gym directly through WhatsApp or phone.
- **Easy Navigation:** Find the gym using Google Maps and directions.
- **Check Reviews:** Access the Google Business Profile to read customer reviews and assess the gym's reputation.

### Overall Business Value

Acting as a digital front door for The Fitness House, the website improves how the gym is presented online, makes essential information easy to access, supports direct customer enquiries via WhatsApp and phone, and helps convert interested visitors into potential gym members.

---

## Technologies Used

| Technology                         | Purpose                                                                                                        |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **HTML5**                          | Semantic structure, landmarks, metadata, and `ExerciseGym` JSON-LD                                             |
| **CSS3**                           | Custom properties, Grid/Flexbox layouts, responsive breakpoints, transitions, and `prefers-reduced-motion`     |
| **Vanilla JavaScript**             | Modular deferred scripts for navigation, lightbox gallery, video controls, scroll reveals, and 3D interactions |
| **Three.js (`0.170.0` ESM)**       | Procedural 3D metallic dumbbell and gold ring emblems loaded lazily via jsDelivr CDN                           |
| **Google Fonts**                   | `Anton`, `Work Sans`, and `Noto Sans Devanagari`                                                               |
| **Google Maps & Business Profile** | Embedded location map (`cid=2127690014552829258`), directions link, and Google Reviews link                    |

---

## Project Structure

```text
.
├── index.html
├── README.md
├── css/
│   ├── style.css
│   ├── responsive.css
│   └── animations.css
├── js/
│   ├── navigation.js
│   ├── video.js
│   ├── gallery.js
│   ├── main.js
│   └── three-effects.js
└── assets/
    ├── gallery/
    │   ├── gym1.jpeg
    │   ├── gym4.jpeg
    │   └── gym5.jpeg
    ├── images/
    │   ├── Banner.jpeg
    │   ├── about-coach.jpg
    │   ├── exterior.jpeg
    │   ├── logo-nav.jpg
    │   ├── logo.jpeg
    │   ├── membership-bg.jpg
    │   └── tour-poster.jpg
    └── videos/
        ├── gym3.mp4
        └── tour.mp4
```

---

## Run Locally

No package installation or build step is required. Using a local HTTP server is recommended so the browser loads the Three.js ES module cleanly.

### Option 1: Python HTTP Server

```bash
python -m http.server 8765 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8765/index.html` in your browser.

### Option 2: VS Code Live Server

1. Open this folder in VS Code.
2. Right-click `index.html` and select **Open with Live Server**.

---

## Business Information

### Location & Contact

- **Gym Name:** The Fitness House, Arag
- **Owner & Coach:** Pravin Umesh Joshi
- **Address:** Near Vitthal Mandir, Arag, Maharashtra, India
- **Phone / WhatsApp:** `+91 7385846525` (`7385846525`)
- **Google Maps:** [View on Google Maps](https://maps.app.goo.gl/o2iU2D45Ah2hgfmp8) · [Google Business Profile](https://www.google.com/maps?cid=2127690014552829258)

### Opening Hours

| Day / Batch           | Schedule                          |
| --------------------- | --------------------------------- |
| **Monday – Saturday** | `5:30–9 AM` & `5–9 PM`            |
| **Women's Batch**     | `8–9 AM` (Dedicated morning slot) |
| **Sunday**            | Closed (Rest day)                 |

### Membership Plans

| Plan         | Price               | Notes                       |
| ------------ | ------------------- | --------------------------- |
| **1 Month**  | ₹700 `/ month`      | Perfect for getting started |
| **3 Months** | ₹2,000 `/ 3 months` | ₹667 per month              |
| **6 Months** | ₹4,000 `/ 6 months` | ₹667 per month              |
| **1 Year**   | ₹8,000 `/ year`     | ₹667 per month · Save ₹400  |

### Social Media

- **Instagram (Gym Page):** [@the_fitness_house_arag_2.0](https://www.instagram.com/the_fitness_house_arag_2.0/)
- **Instagram (Coach):** [@pravin_joshi_officials](https://www.instagram.com/pravin_joshi_officials)

---

## Deployment

This is a static site ready for **Vercel** deployment directly from GitHub:

1. Push the repository to GitHub.
2. Import the repository in **Vercel** (`Framework Preset: Other`, no build command required, output directory `.`).
3. Once connected, pushes to the `main` branch trigger automatic production deployments on Vercel.

---

## Future Improvements

_(Suggested enhancements — not currently implemented)_

- Add `<link rel="canonical">`, `og:url`, `robots.txt`, and `sitemap.xml` once the final production domain is confirmed.
- Add desktop and mobile UI screenshots to the Screenshots section above.
- Optionally self-host the Three.js module locally if full offline rendering without jsDelivr CDN access is desired.

---

## License

No license has currently been specified for this project.
