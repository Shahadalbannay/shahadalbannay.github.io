YOUR PORTFOLIO WEBSITE
======================

Files
-----
index.html   all your content (text, projects, certifications)
style.css    colors, fonts, layout
images/      put dashboard screenshots here (create the folder)

To preview it: double-click index.html. It opens in your browser.

HOW TO EDIT
-----------
1. Open index.html in any text editor (VS Code, Notepad).
2. Change the text between the tags. For example:
     <h3>Customer Churn Prediction</h3>   <- change the words in the middle
3. Search for "EDIT" and "YOUR-" to find the contact links to replace
   (email, LinkedIn, GitHub).
4. To add a project, copy one whole <article class="card"> ... </article>
   block and paste it right after another one. Change the words.
5. To add a screenshot to a project:
     - save the image in an "images" folder next to index.html
     - add this line as the first line inside that project's <article>:
       <img src="images/dashboard.png" alt="Short description of the dashboard">
6. To add a project link, remove the <!-- and --> around the
   <a class="card-link"> line and put your real link in it.
7. To change colors, edit the lines at the top of style.css
   (the part under "EDIT YOUR COLORS HERE").

PUBLISHING IT FREE (GitHub Pages)
---------------------------------
1. On GitHub, create a new repository named: yourusername.github.io
   (use your exact GitHub username).
2. Upload index.html, style.css and your images folder to it.
3. Wait a minute, then open https://yourusername.github.io
   That link is your portfolio. Put it on LinkedIn and your CV.

Other free options: Netlify Drop (drag the folder onto app.netlify.com/drop)
or Cloudflare Pages.
