# Kashif Ali — Portfolio

Single-page portfolio: `index.html` with inline CSS and JS, and no build step. Upload the whole folder to your host (Vercel, Netlify, GitHub Pages or cPanel).

## Folder structure

```
index.html
assets/
  cv/Kashif-Ali-CV.pdf              your CV (replace this file to update it)
  img/og-image.jpg                  social sharing preview (1200x630)
  img/profile/                      your photo (optimised WebP + JPG)
  img/projects/
    bright-hope-cargo/              7 screenshots (customer details and phone numbers blurred)
    virtual-try-space/              6 screenshots (01-app-showcase is the card cover)
    lahore-home-tuition-hub/        3 screenshots
    stylevault/                     3 screenshots
    imageshrink/                    2 screenshots
    image-compression-tool/         2 screenshots of compressimage.online
```

## Adding project screenshots

- Size: about **1600 px wide** (any height). Card covers are cropped to 16:10 from the top left. Take a browser screenshot at 1440 px wide and crop to 900 px tall.
- Names: `01-dashboard`, `02-bookings`, `03-tracking` and so on, in display order.
- Save **both** `.webp` and `.jpg` for each screenshot, each under about 150 KB. You can use compressimage.online for this.
- Then open `index.html`, find `const PROJECTS = [`, and fill that project's `screenshots` list:

```js
screenshots: [
  { src: 'assets/img/projects/stylevault/04-cart', w: 1600, h: 750, alt: 'StyleVault cart page' }
]
```

Leave out the file extension; `w` and `h` are the image's pixel size. The first screenshot becomes the card image, and each project's gallery shows every screenshot in its list.

Suggested screenshots:
- **Bright Hope Cargo**: public home page, booking form, tracking page, admin dashboard, bookings table
- **Lahore Home Tuition Hub**: home page, tutor listing, tutor profile, inquiry form
- **Virtual Try Space**: upload screen, garment selection, try-on result

## Other edits
- `live` / `github` per project: fill in a URL to show the button, or leave it `""` to hide it.
- `tech` for Virtual Try Space is empty, so its Technologies box stays hidden until you list the real stack.
- In the Experience section, the internship entry has no dates or company name yet. Add them, or remove that entry.
- Canonical and sharing URLs point to https://kashifaliportfolio.vercel.app/. Update them in `<head>` if the domain changes.
