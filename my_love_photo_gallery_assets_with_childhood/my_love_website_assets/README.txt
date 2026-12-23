MY LOVE — PHOTO GALLERY ASSETS

This package contains 16 optimized photos from your ZIP. The childhood portrait is included as requested, with a gentle caption celebrating her childhood and the person she is today.

HOW TO ADD THE PHOTOS TO YOUR GITHUB REPOSITORY
1. Extract this ZIP on your computer.
2. Open your GitHub repository:
   https://github.com/ajandyani-ai/MERRY-CHRISTMAS-MY-LOVE
3. Click Add file > Upload files.
4. Upload the entire "images" folder (drag the folder into the upload area if your browser supports folder upload).
   If GitHub does not accept a folder: create an "images" folder first by creating a temporary file named images/.gitkeep and committing it. Then open the images folder and upload all the JPG files into it.
5. Commit the uploaded images.

HOW TO ADD THE GALLERY TO index.html
A. Open index.html and click Edit.
B. In the <style> section, paste the contents of gallery-styles.css just before </style>.
C. Find the end of the "Our Story" section. It ends with </section> immediately before <section id="adore">.
D. Paste the contents of gallery-section.html between those two sections.
E. Commit changes and wait for GitHub Pages to redeploy.

The image paths in the gallery are already matched to the filenames in this package.
If you want the gallery in the top navigation, add this link inside the nav:
<a href="#memories">Our Memories</a>

The package deliberately does not modify your existing index.html, so your live site stays unchanged until you choose to add the gallery.
