# Discover The World

A bilingual travel and tourism magazine site built with semantic HTML and CSS only. It includes an English LTR page, an Arabic RTL page, CSS radio-button light/dark themes, a CSS-only mobile menu, responsive layouts, a travel journal and locally stored photographs.

## Technologies

- HTML5 (`index.html`, `ar.html`)
- CSS3: custom properties, Grid, Flexbox, media queries, transitions and keyframes
- No JavaScript, frameworks or build step
- Real photographs from Unsplash, saved locally. See `IMAGE-CREDITS.md` for every image source page and license.

## Project structure

```text
Discover-The-World/
├── index.html                 English, left-to-right site
├── ar.html                    Arabic, right-to-left site
├── README.md                  This guide
├── IMAGE-CREDITS.md           Photo source, creator and license register
├── css/
│   ├── main.css               Design tokens, components and section layouts
│   ├── arabic.css             Arabic typography and RTL refinements
│   ├── responsive.css         Tablet and phone breakpoints
│   ├── animations.css         Keyframes and reduced-motion settings
│   └── themes.css             Light and dark color variables
├── images/
│   ├── hero/                  Opening photograph
│   ├── countries/             Country photographs
│   ├── destinations/          Featured destination photographs
│   ├── landmarks/             Landmark photographs
│   ├── nature/                Natural wonder photographs
│   ├── experiences/           Travel experience photographs
│   ├── gallery-01/            Gallery photographs 1–14
│   ├── gallery-02/            Gallery photographs 15–28
│   └── gallery-03/            Remaining gallery, journal and about photos
└── assets/
    ├── icons/                 Reserved for custom icons
    └── fonts/                 Reserved for local font files
```

## Open the site

Extract the ZIP and open `index.html` in a browser. Open `ar.html` for the Arabic edition. There is no server or package installation step. Typography loads from Google Fonts when a network connection is available; local system fallbacks are included.

## Edit and expand content

Both pages are self-contained and use the same section IDs and reusable CSS classes. Find an `<article>` in the relevant section, copy it, then update its title, description, alt text and image path. Make corresponding edits in the second language page to keep the editions complete.

### Add a country

1. Copy a `.country-card` within the country grid in both pages.
2. Add a descriptive photograph under `images/countries/` and update each image path and alt text.
3. Add highlights and translate all visible copy in `ar.html`.
4. Add the photograph's source, creator and license to `IMAGE-CREDITS.md`.

### Add a destination

Copy a `.destination-card` in the featured destinations section. Use a descriptive image file in `images/destinations/`, update its path and alt text, then edit the country, name and description on both pages. Record the image license in `IMAGE-CREDITS.md`.

### Add photographs

Use photographs you are permitted to reuse. Prefer a suitably sized WebP or JPEG, give it a descriptive name, store it in the relevant category folder and keep each folder below 100 image files. Check the source page's current license and preserve its attribution terms. The downloaded Commons thumbnails are resized; the file formats vary by source.

## Colors and themes

Edit the CSS custom properties in `css/themes.css` to update the main palette, surfaces, text, borders, shadows or radii. The theme radio controls appear at the start of each HTML page. CSS selectors update variables across the site. Theme selection lasts until the page is reloaded because this project uses no JavaScript or storage.

## Arabic and English

`index.html` declares `lang="en"` and `dir="ltr"`. `ar.html` declares `lang="ar"` and `dir="rtl"` and adds `css/arabic.css`. Translate visible text and image alt text in both files while keeping IDs and links intact.

## Responsive layouts and animation

Edit `css/animations.css` for keyframes. Grid layouts, components and breakpoints live in `css/main.css` and `css/responsive.css`. Existing layouts use CSS Grid and Flexbox. Reduced-motion preferences are respected.

## Forms

Newsletter and contact forms are front-end demonstrations. They do not send or save information. Connect a backend or form service before collecting submissions. Replace the example email and location with real contact details before publishing.

## Deploy on Vercel

1. Upload this folder or connect its Git repository in Vercel.
2. Keep `index.html` at the project root as the default page.
3. Use static deployment settings; no build command is needed.
4. Check `index.html`, `ar.html`, CSS and image paths in the preview.

## Photo licensing

`IMAGE-CREDITS.md` links each photograph to its Unsplash source page. The standard Unsplash license permits free image use; attribution is appreciated. Review the current [Unsplash License](https://unsplash.com/license) and linked photo page before publishing.


## Added features in this enhanced copy

- Click any destination, country, or landmark card to open a bilingual detail page with four photos of that place or its region.
- Use the `Book now` button to open a booking request page in English or Arabic.
- The booking page is an HTML/CSS demo. Package and traveler totals respond through CSS radio controls; no request is sent or saved until a booking service is connected. Prices are examples.
- Three supporting photos are loaded directly from Unsplash on the detail pages, so those views need an internet connection. The original site photos remain local.
- The untouched project is available separately as `Discover-The-World-Website.zip`.
