NEHA SINGHAL PORTFOLIO: UPLOAD STEPS

1. Unzip. Open your GitHub repo > Add file > Upload files.
2. Drag in EVERYTHING inside the folder (all .html files, style.css, resume.pdf, the images folder, .nojekyll). Commit to main.
3. Settings > Pages > Deploy from a branch > main / (root). The site goes live at https://USERNAME.github.io/REPO/ within a minute or two.

CUSTOM DOMAIN (later)
- Pages > Custom domain: www.nehasinghal.com, tick Enforce HTTPS.
- Namecheap Advanced DNS: A records for @ -> 185.199.108.153 / .109.153 / .110.153 / .111.153, and CNAME www -> USERNAME.github.io
- Until the domain works, the resume PDF's "Portfolio" link will not resolve. Test it before sending the resume out.

EDITING LATER
- Shared look: style.css. Copy/text: each page's .html file.
- Resume: replace resume.pdf (keep the name).
- Headshot: delete the <img> inside <div class="hd"> in index.html to remove it, or replace images/neha.webp.
