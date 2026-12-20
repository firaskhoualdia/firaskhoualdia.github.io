Inkpad: installable app (test build)

What this is
A standalone copy of Inkpad that does not need Claude. Notes are stored in the browser on the device. Once it has been opened online one time it works fully offline, including importing PDFs.

How to install it on a tablet (Xiaomi, Android, Chrome)
An installable web app has to be served over https. Pick one:
1. Netlify Drop: open app.netlify.com/drop, drag this whole folder onto the page, then open the address it gives you.
2. GitHub Pages: put these files in a repository, turn on Pages in the repository settings, open the Pages address.
3. Cloudflare Pages: create a project and upload this folder.
Then open the address in Chrome on the tablet, tap the three-dot menu, and choose "Install app" (or "Add to Home screen"). It opens in its own window with its own icon.

Trying it on a computer first
Run  python3 -m http.server 8000  inside this folder and open http://localhost:8000 in Chrome. Chrome shows an install icon in the address bar.

Updating
When you replace index.html, also change VERSION in sw.js (for example "inkpad-v2"), otherwise installed copies keep showing the old files.

Your notes
They live in this browser's storage for this address. A different address, or clearing site data, starts empty. Use "Export all notes" in the three-dot menu on the main page to make backups, and "Import notes" to bring them back.
