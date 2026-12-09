PARIX | TECHNOLOGY & INNOVATION STUDIO
PRESENTATION WEBSITE — STATIC HTML / CSS / JAVASCRIPT

WHAT IS INCLUDED
- A standalone static presentation website using HTML, CSS and vanilla JavaScript.
- PARIX public-site sections: Home, About, Expertise, Work, Innovation, Academy and Contact.
- A new Showcase section with 50 individual storefront concepts across 10 categories.
- Individual storefront previews displayed inside the PARIX presentation website.
- Search and category filters for the 50 demo websites.
- Desktop and mobile preview controls.
- Full-screen presentation control where supported by the browser.
- Client Preview personalisation: shop name, tagline, description, accent colour, optional logo upload and sample product names.
- Product detail previews for sample products.
- PARIX logo and existing PayrollPro / CineBook project screenshots from the supplied public-site project.

STARTING THE WEBSITE
1. Extract the ZIP file to a normal folder on your Windows computer.
2. Double-click START-PARIX.bat.
3. The website opens in your default browser.
4. Select Showcase in the top navigation.
5. Open a business concept to present it.

ALTERNATIVE LOCAL SERVER
If your browser restricts local file access, open PowerShell in this folder and run:
  py -m http.server 5500
Then visit:
  http://localhost:5500

TECHNOLOGY
- HTML5
- CSS3
- Vanilla JavaScript
- No npm install, Node.js, framework, database, backend or login required.

IMPORTANT PRESENTATION NOTES
- This is a standalone presentation website. It does not connect to or overwrite the existing PARIX public website or admin management portal.
- The storefronts are visual concepts for client discussions. Store names, products, descriptions and prices are illustrative.
- Product details can be viewed, but there is no cart, checkout, order submission, payment, customer login or live inventory.
- The Client Preview personalisation is temporary and runs in the current browser page. It does not update a real client website or an admin system.
- The public-site contact form prepares a WhatsApp message for the visitor to review and send. It does not store form submissions.
- The configured WhatsApp destination is the temporary business number previously used in the PARIX website source: +91 88706 71631. Confirm that it is still correct before publishing.
- Storefront photography uses remote Unsplash image URLs and therefore needs an internet connection. The rest of the site and its local PARIX assets are included in this folder.

FOLDER STRUCTURE
index.html
START-PARIX.bat
README.txt
css/parix.css
css/showcase.css
js/app.js
assets/brand/
assets/projects/

This package is designed for local client presentations and as a separate prototype for later integration into the maintained public and admin website projects.
