================================================================================
                     FLUENT BIT WEBSITE - README
================================================================================

Welcome! This is a professional, modern, responsive multi-page website built 
with HTML, CSS, and JavaScript.

================================================================================
TABLE OF CONTENTS
================================================================================
1. File Structure
2. How to Run the Website Locally
3. Customization Guide
   - Changing Colors
   - Updating Links (Google Form, GitHub, Download)
   - Modifying Keywords and Content
   - Changing Text and Images
4. Technical Details
5. Browser Compatibility
6. Performance Optimization
7. Support & Contact

================================================================================
1. FILE STRUCTURE
================================================================================

FluentBit2/
│
├── index.html          (Home Page - Main landing page)
├── about.html          (About Page - Mission, vision, values)
├── contact.html        (Contact Page - Contact form with Google Form link)
├── download.html       (Download Page - Download information and links)
├── style.css           (All styling and responsive design)
├── script.js           (JavaScript for interactivity and animations)
└── README.txt          (This file - Instructions and documentation)

================================================================================
2. HOW TO RUN THE WEBSITE LOCALLY
================================================================================

OPTION 1: Direct Opening (Simple Method)
-----------------------------------------
1. Navigate to the FluentBit2 folder
2. Double-click on "index.html" to open it in your default web browser
3. Navigate between pages using the menu

OPTION 2: Local Web Server (Recommended for Development)
---------------------------------------------------------
If you have Python installed:

1. Open Command Prompt (Windows) or Terminal (Mac/Linux)
2. Navigate to the website folder:
   cd D:\FluentBit2

3. Start a local server:
   For Python 3.x:
   python -m http.server 8000
   
   For Python 2.x:
   python -m SimpleHTTPServer 8000

4. Open your browser and go to:
   http://localhost:8000

Using Node.js (if you have it installed):
1. Install http-server globally:
   npm install -g http-server

2. Navigate to the folder and run:
   http-server

3. Open the URL shown in the terminal

OPTION 3: Using VS Code Live Server Extension
----------------------------------------------
1. Open the folder in Visual Studio Code
2. Install "Live Server" extension
3. Right-click on index.html and select "Open with Live Server"

================================================================================
3. CUSTOMIZATION GUIDE
================================================================================

A. CHANGING COLORS
-------------------
All colors are defined in the style.css file at the top using CSS variables.

Location: style.css (Lines 6-20)

Current color palette:
    --primary-color: #3D6FF4;    (Main blue color)
    --secondary-color: #FFFFFF;   (White)
    --accent-color: #C4D6EE;      (Light blue)
    --text-color: #000000;        (Black)

To change colors:
1. Open style.css in any text editor
2. Find the :root section at the top
3. Replace the color values with your desired hex codes
4. Save the file - changes will apply site-wide

Example:
    --primary-color: #FF6B6B;    (Change to red)
    --accent-color: #FFE66D;     (Change to yellow)


B. UPDATING LINKS
------------------

GOOGLE FORM LINK (Contact Page):
Location: contact.html (Line 84)

Find this line:
<a href="https://docs.google.com/forms/d/e/1FAIpQLSdrZTiYg31YUit0T8FJr1j0t7BpjdFV-o3LRvPhz3CC9aWj7g/viewform?usp=header"

Replace the URL with your Google Form link.

GITHUB LINK (Navigation):
Location: All HTML files in the navigation section

Find lines containing:
href="https://github.com/kinseydarow/FluentBit"

Replace with your GitHub repository URL.

DOWNLOAD LINK:
Location: download.html (Line 68)

Find:
<a href="https://fluentbit.net/download/"

Replace with your download page URL.

OFFICIAL SITE LINK (Home Page Button):
Location: index.html (Line 47)

Find:
<a href="https://fluentbit.net/" target="_blank" class="btn btn-primary-large">

Replace the href value with your desired URL.


C. MODIFYING KEYWORDS AND CONTENT
----------------------------------

FOCUS KEYWORDS (Home Page):
Current keywords and their linked URLs are in index.html:

1. "Fluent Bit" → https://fluentbit.net/
   Location: Line 76

2. "Fluent Bit chunk size" → https://fluentbit.net/fluent-bit-operations-and-best-practices/
   Location: Line 113

3. "Fluentbit vs Promtail" → https://fluentbit.net/promtail-vs-fluent-bit-which-is-right-for-you/
   Location: Line 140

To change keywords:
1. Open index.html
2. Find the keyword text using Ctrl+F (or Cmd+F on Mac)
3. Replace the text and/or URL as needed
4. Ensure links appear natural within paragraphs

Important: Don't over-stuff keywords. Keep them contextually relevant!


D. CHANGING TEXT AND CONTENT
-----------------------------

SITE NAME:
Find and replace "FluentBit" throughout all HTML files.

HERO SECTION (Home Page):
Location: index.html (Lines 41-50)
- Change title in <h1> tag
- Modify subtitle in <p class="hero-subtitle">
- Update button text and links

ABOUT PAGE CONTENT:
Location: about.html
- Mission: Lines 52-62
- Vision: Lines 63-70
- Values: Lines 92-131

FOOTER TEXT:
Location: All HTML files at the bottom
- Company info: Footer section
- Copyright year: Update in footer-bottom section
- "Designed & Developed by..." text: Line with "Designed & Developed with Excellence"


E. CHANGING NAVIGATION MENU
----------------------------
Location: All HTML files (Lines 25-39 approximately)

To add a new menu item:
1. Copy an existing <li> element
2. Change the href and text
3. Add the same item to all pages for consistency

To remove a menu item:
Simply delete the <li> element from all pages.

================================================================================
4. TECHNICAL DETAILS
================================================================================

TECHNOLOGIES USED:
- HTML5 (Semantic markup)
- CSS3 (Custom properties, Grid, Flexbox)
- Vanilla JavaScript (No framework dependencies)
- Google Fonts (Inter & Poppins)

FEATURES:
✓ Fully responsive design (mobile, tablet, desktop)
✓ Mobile-friendly navigation with hamburger menu
✓ Smooth scroll animations
✓ Intersection Observer for fade-in effects
✓ Optimized performance
✓ SEO-friendly semantic HTML
✓ Cross-browser compatible
✓ Accessible (ARIA labels, semantic markup)

RESPONSIVE BREAKPOINTS:
- Desktop: 1024px and above
- Tablet: 768px - 1023px
- Mobile: Below 768px

FONTS:
- Headings: Poppins (Google Fonts)
- Body text: Inter (Google Fonts)
- Fallback: System fonts

================================================================================
5. BROWSER COMPATIBILITY
================================================================================

✓ Google Chrome (latest)
✓ Mozilla Firefox (latest)
✓ Safari (latest)
✓ Microsoft Edge (latest)
✓ Opera (latest)

Mobile browsers:
✓ iOS Safari
✓ Chrome Mobile
✓ Samsung Internet
✓ Firefox Mobile

Note: Internet Explorer is not supported (uses modern CSS features)

================================================================================
6. PERFORMANCE OPTIMIZATION
================================================================================

The website is optimized for performance:

✓ Minimal external dependencies
✓ Optimized CSS (no unused styles)
✓ Efficient JavaScript (debounced scroll events)
✓ Smooth animations using CSS transforms
✓ Mobile-first responsive design
✓ Fast loading times

To further optimize:
1. Compress images before adding them
2. Minify CSS and JS for production
3. Use a CDN for fonts (already using Google Fonts CDN)
4. Enable gzip compression on your server

================================================================================
7. SUPPORT & CONTACT
================================================================================

If you need help customizing this website:

1. Check this README file first
2. Review the comments in the code files
3. Use browser DevTools to inspect elements
4. Search online for HTML/CSS/JavaScript tutorials

COMMON ISSUES:

Issue: Mobile menu not working
Solution: Make sure script.js is loaded properly at the bottom of HTML files

Issue: Styles not applying
Solution: Clear browser cache (Ctrl+F5 or Cmd+Shift+R)

Issue: Links not working
Solution: Check that all href attributes have correct URLs

Issue: Layout broken on mobile
Solution: Ensure viewport meta tag is present in HTML head section

================================================================================

DEPLOYMENT TO WEB SERVER:
-------------------------
1. Upload all files to your web hosting server via FTP or cPanel
2. Ensure file structure is maintained
3. Set index.html as the default/home page
4. Test all links and forms after deployment

IMPORTANT SECURITY NOTES:
--------------------------
- Never include sensitive information in the code
- Always use HTTPS when deployed live
- Validate all external links regularly
- Keep backups of your website files

================================================================================

This website is built with care and attention to detail. We hope it serves
your needs well!

For questions about Fluent Bit itself, visit: https://fluentbit.net/
For GitHub repository, visit: https://github.com/kinseydarow/FluentBit

Last Updated: 2024
Version: 1.0

================================================================================
                         END OF README
================================================================================
