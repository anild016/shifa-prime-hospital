# Shifa Prime Hospital — static website starter

Responsive static HTML/CSS/JavaScript website starter.

## Included pages
- Homepage
- Obstetrics & Gynecology speciality page
- Paediatrics speciality page
- Doctor directory and Dr. T. Raghu Thejaswi profile
- Health articles index and three sample articles
- Demo appointment enquiry form

## Deploy to GitHub Pages
1. Create a public repository named `shifa-prime-hospital` under GitHub account `anild016`.
2. Upload the contents of this folder to the repository root (`index.html` must be at the root).
3. In Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Expected URL: `https://anild016.github.io/shifa-prime-hospital/`.
5. Test all pages and submit `/sitemap.xml` in Google Search Console.

## Before public launch
- Confirm the hospital authorises use of its name, logo, address, phone number and doctor details.
- Verify services, doctor credentials, registration details, timings and emergency arrangements with the hospital.
- Replace sample copy with hospital-approved medical content reviewed by qualified clinicians.
- Add the correct GA4 Measurement ID and GTM Container ID. No tracking IDs have been invented or added.
- Connect the enquiry form to a secure form backend/CRM. The current demo uses `mailto:` and does not securely collect or store submissions. GitHub Pages cannot run server-side form processing by itself.
- Add an appropriate privacy notice and consent management where applicable before collecting personal or health information.
- Validate structured data. Schema markup does not guarantee a Google rich result.

## Analytics
Add the GTM container snippets to every page after creating the container. Configure GA4 through GTM and test `page_view`, `appointment_cta_click` and `phone_click` in Preview/DebugView. Never send patient symptoms or health details to analytics.

## Brand direction
Plum `#754477`, soft rose `#f7e9f0`, muted teal `#dff1ee`, warm ivory `#fbf8fb`. The editable SVG logo uses a heart and medical cross.
