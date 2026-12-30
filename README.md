# Creative Lab Services — Website Prototype

A responsive multi-page website prototype based on the supplied Website Structure & Design Brief.

## Run locally
1. Extract the project folder.
2. Open `index.html` in a modern browser, or use Visual Studio Code Live Server.
3. Navigate using the eight-page menu.

## Included pages
Home, About Us, Our Services, Portfolio, Packages & Pricing, Book Our Services, CreativeMove and Contact Us. A draft Privacy Notice is also included.

## Technology
HTML5, CSS3 and vanilla JavaScript. Google Fonts are loaded remotely (DM Sans and Space Grotesk).

## Before launch — required client inputs
- Official logo and approved brand assets.
- Approved portfolio images/videos and project descriptions.
- Confirmed package prices, inclusions and turnaround times.
- Official business email and WhatsApp number/link.
- Approved founder/team biographies and photographs.
- CreativeMove registration and community links.
- Approved privacy notice and terms/booking conditions.

## Important implementation notes
- Forms are currently front-end demo forms. They validate required fields and display a clear demo-mode message; they do not transmit or store personal information. Connect a secure server-side form handler or approved form service and configure the authorised recipient before launch.
- WhatsApp is a placeholder until the official number is inserted in `script.js`.
- Portfolio panels are visual placeholders and must be replaced with approved work.
- Package descriptions are indicative concepts only; pricing and inclusions require approval.
- This prototype does not include a content-management system, analytics, database, spam protection, hosting, domain or HTTPS configuration.
- The privacy notice is a draft, not legal advice. Have the final wording reviewed and approved before collecting personal information.
- The brief's excluded sections (Rewards Programme, CreativePak and Partnerships) are not included in the navigation.

## Customisation
- Update colours and typography in `styles.css` (`:root` variables).
- Update form recipient and WhatsApp number in `script.js`.
- Replace the text-based CL logo in each page with the official logo when supplied.
