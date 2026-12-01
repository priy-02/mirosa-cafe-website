# Mirosa Café & Kitchen

An independent website concept for a Hyderabad café, with menu browsing, gallery and a reservation enquiry preview. The project is a portfolio demonstration. Photos are illustrative. Business details came from the supplied project and should be confirmed before using this as an official website.

## Links

- Live website: [Open the public demo](https://mirosa-cafe-demo.netlify.app/).
- GitHub repository: [priy-02/mirosa-cafe-website](https://github.com/priy-02/mirosa-cafe-website).

## Run locally

Open `index.html` or run `python -m http.server 8000` from this directory and visit http://localhost:8000. No install, API keys, or build step is required.

## Update the website

- Edit `index.html` for page content, styles, animations, and browser interactions.
- Replace illustrative photos with approved images before launching an official site. Keep descriptive alternative text and optimized sizes.
- Update opening hours, services, menu, contact details, and maps only from confirmed business information.
- The enquiry form creates a draft in the browser. Clipboard access may require HTTPS or localhost. No data is stored, transmitted, or used to book an appointment.
- Test desktop and mobile navigation, keyboard focus, form validation and draft creation, and the maps link before pushing changes.

## Deployment

The live demo is published on Netlify Free using a manual upload. Upload a new ZIP containing `index.html`, `favicon.svg`, and `assets/` to this app to publish changes until Git-based deployment is connected.

Import the repository in Netlify and select `main` as the production branch. The checked-in `netlify.toml` publishes this directory without a build command. For Vercel use the Other framework preset and serve the project root. Once connected, commits pushed to `main` should trigger production deployment. Verify the resulting HTTPS URL in a signed-out browser.

## Photography

Original illustrative Unsplash selections are bundled locally as WebP. The source photo IDs are retained in the filenames for provenance.

## Verification

Local Chromium checks passed at 320, 390, 412, 768 and 1440 pixels wide. Checks covered horizontal overflow, navigation, local image decoding, reduced-motion support, form validation and draft preparation. Mirosa’s menu filters, review carousel and reservation dialog were also exercised. Both directions URLs returned HTTP 200 during checks. Mobile widths were emulated.
