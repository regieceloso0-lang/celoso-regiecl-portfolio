REGIECEL CELOSO — PORTFOLIO WEBSITE

HOW TO OPEN
1. Extract the ZIP folder.
2. Open index.html in your browser to preview the website.
3. To edit the site, open the folder in Visual Studio Code.

HOW TO ADD YOUR PROFILE PHOTO
1. Put your profile picture inside the assets folder.
2. Rename it to profile.jpg (or use another filename).
3. In index.html, find this line:
   <img src="assets/profile-placeholder.svg" ... />
4. Change the image path to:
   <img src="assets/profile.jpg" alt="Profile photo of Regiecel Celoso" />

HOW TO ADD YOUR LINKS
- Your GitHub username/profile URL was not provided. Replace the GitHub placeholder in index.html with your profile link.
- To make LinkedIn clickable, replace the LinkedIn contact-item with an anchor and your LinkedIn profile URL.

CUSTOMIZE
- Edit index.html for text and sections.
- Edit style.css for colors, layout, and fonts.
- Edit script.js for the mobile navigation behavior.

HOW TO ADD CERTIFICATES (PDF)
1. Open the certificates folder inside the portfolio folder.
2. Copy your certificate PDF into it.
3. Rename it to certificate-1.pdf.
4. Open index.html in VS Code and find the Certificates section.
5. Change "My Certificate" to the actual certificate name.
6. The View PDF button, Download link, and preview will point to that PDF.
7. For more certificates, copy the certificate-card article in index.html, paste it below, and change the title and PDF filename in both href values.
8. Keep the PDF inside the certificates folder so the links work.

The certificate preview is embedded directly on the page. If the PDF preview does not display when opening the site locally, click View PDF; the file will open in your browser.
