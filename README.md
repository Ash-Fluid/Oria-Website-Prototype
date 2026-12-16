# Oria website prototype

Static prototype of a simplified fluidmedical.com: twelve pages, no build step.

| Page | File |
|---|---|
| Home | `index.html` |
| Oria (product) | `oria.html` |
| Women's health | `womens-health.html` |
| Research & Development | `clinical.html` |
| FAQ | `faq.html` |
| About | `about.html` |
| Perspectives (under About) | `perspectives.html` |
| Contact | `contact.html` |
| Privacy notice | `privacy.html` |
| Essay: Chris Geisler on patient-owned data | `patient-owned-data-and-womens-health.html` |
| Essay: Femtech opened the door | `femtech-opened-the-door.html` |
| Essay: The biological intelligence era | `the-biological-intelligence-era.html` |

`security.html` only forwards to the privacy notice. The Security page has been taken down.

Images are in `assets/`. The test-card image is also embedded in the HTML.

## Publish with GitHub Pages

1. Create a repository and upload everything in this folder.
2. In the repository, open Settings → Pages.
3. Under "Build and deployment", choose "Deploy from a branch", select `main` and `/ (root)`, then save.
4. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.

## Notes

- Light and dark styles: the toggle is in the home page nav and the choice is remembered on the other pages.
- This is a prototype. The waitlist form is not connected to anything.
- Pages carry a `noindex` tag so search engines do not list them.
- Results shown on the pages are sample data.
- The app demo and the test walkthrough are not linked while they are being reviewed.
- Fonts load from Google Fonts.
