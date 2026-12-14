HABITAT NOVA — VERCEL STATIC DEPLOYMENT FIX

WHAT WAS WRONG
The original index.html did not reference style.css. Google Fonts were linked, but the local site stylesheet was not, so the browser rendered unstyled HTML.

WHAT WAS FIXED
- Added: <link rel="stylesheet" href="./style.css"> in the document head.
- Kept the original CSS file unchanged in content and styling.
- Preserved embedded logo and founder portrait images, remote Unsplash image URLs, Google Fonts, layout, colors, and responsive media queries.
- Removed obsolete CodePen-only comments from the source files.
- Added a minimal vercel.json enabling clean URLs. This is optional and does not alter CSS/image paths.

FILES
- index.html
- style.css
- vercel.json

VERCEL SETTINGS
For this plain HTML/CSS site, set:
- Framework Preset: Other
- Root Directory: the folder containing index.html
- Build Command: leave empty / override disabled
- Output Directory: .
- Install Command: leave empty

IMPORTANT FOLDER LAYOUT
The files must be deployed together in the same directory:
  index.html
  style.css
  vercel.json

Do not put style.css in a separate folder unless you also change the href path.
If the GitHub repository has a nested folder (for example /website), set Vercel's Root Directory to that folder.

DEPLOY
1. Replace the website files in the GitHub repository with these files.
2. Commit and push.
3. In Vercel, confirm Root Directory and Output Directory as above.
4. Redeploy the latest commit.
5. Open the deployed URL and hard-refresh (Ctrl+Shift+R).
6. In browser DevTools > Network, filter "CSS" and verify that /style.css returns HTTP 200 with Content-Type text/css.

NO CODEPEN RUNTIME DEPENDENCIES
The source has no CodePen embed/runtime scripts, no external JavaScript bundles, and no @import CSS dependency. The fonts are served from Google Fonts; image backgrounds/content use the existing Unsplash URLs and the logo/founder images are embedded in the HTML.
