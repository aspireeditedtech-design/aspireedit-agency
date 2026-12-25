# Aspire Edit Agency Website

Public website codebase for **Aspire Edit and Marketing**, a video editing
agency and training studio in Jharia, Dhanbad (opening 10 January 2027).

Maintained by Md Irfan Raza ([@edit_aspire](https://www.instagram.com/edit_aspire)).

Static website. No build step, no npm. Works on GitHub Pages as is.
A free starting template for video editing students and small local
businesses building their first website.

## Deploy on GitHub Pages
1. Unzip this file.
2. Create a GitHub repository (or open your existing one).
3. Upload **everything inside this folder** to the repository root: `index.html`, `favicon.png`, `.nojekyll`, `README.md` and the whole `media` folder. Don't upload the zip itself, and don't put an extra folder around `index.html`.
   - Easiest way: on the repository page click **Add file → Upload files**, then drag in the contents of the folder. (`.nojekyll` is hidden on Mac; press Cmd+Shift+. in Finder to see it.)
4. Go to **Settings → Pages**, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
5. Wait 1–2 minutes. Your site will be at `https://<your-username>.github.io/<repo-name>/`.

## Custom domain (optional)
To use your own domain, add a file named `CNAME` containing just the domain (for example `aspire.example.com`), then set the domain in **Settings → Pages** and point your DNS to GitHub.

## Where to change things
- Text, prices, FAQ, clients and video list: all in `index.html`.
- Sample prices are in the `price` list near the bottom of `index.html` — set your real prices before going live.
- Videos: `media/full` (full videos with sound), `media/prev` (silent hover previews), `media/img` (posters).
- Podcast: `media/podcast` (highlight with sound, hover preview, thumbnail).
- Client logos: `media/logos`. Your logo: `media/brand/logo-white.png`.

## Notes
- The contact form opens WhatsApp with the message filled in; it doesn't need a server.
- The largest file is about 12 MB, well under GitHub's 100 MB per-file limit.

## Contributing
Students are welcome to open issues and pull requests. Please keep changes
small, describe what you changed, and test on mobile widths before submitting.

## License
MIT — see [LICENSE](LICENSE).
