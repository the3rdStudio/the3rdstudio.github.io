# the3rdStudio homepage

The official, static developer homepage for the3rdStudio. Built without external frameworks, trackers or fonts. Ready for GitHub Pages.

## Publishing

1. Sign into the GitHub account **the3rdStudio** (the owner of the existing privacy-policy repo).
2. Create a **public** repository named exactly `the3rdstudio.github.io`.
3. Upload **the contents of this folder** (not the enclosing folder) into the repository root, including `index.html`, `assets/`, `.nojekyll`, `robots.txt`, `sitemap.xml`, and this README.
4. Open the repository's **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/(root)**, and save.
5. Visit `https://the3rdstudio.github.io/`. The site may take a few minutes to appear.
6. Keep the existing `2048-modern-privacy` repository and its policy live at `https://the3rdstudio.github.io/2048-modern-privacy/`. The homepage links to it.

## AppLovin MAX account setup

- Website URL in the sign-up form (if accepted): `https://the3rdstudio.github.io/`.
- Account → General → Basic Info → Domain: enter `the3rdstudio.github.io` **without** `https://` or a `/path` (verify MAX accepts this GitHub Pages hostname; if not, buy and use a custom domain).
- When the Android app is listed on Google Play, enter exactly the same developer website as the Play listing's **Developer contact website**.
- In the MAX dashboard, visit **Account → General → App-ads.txt Info** and copy the precise, actual seller records generated for your approved publisher account.
- Create `app-ads.txt` in THIS REPOSITORY ROOT, containing **only** authorized seller lines from MAX and any approved mediated networks. Do not copy the example account IDs from AppLovin documentation; they belong to other publishers.
- After publishing, check that `https://the3rdstudio.github.io/app-ads.txt` is reachable without authentication or redirects and returns plain text. Then check validation in MAX.
- Do not publish a fake or placeholder `app-ads.txt`. The absence of this file is intentional until genuine publisher IDs are available.
- This website's existence is **not** evidence that AppLovin will approve a publisher in Iraq or accept the GitHub Pages hostname. AppLovin must confirm both, separately.

## Privacy and public contact

- The existing privacy policy says **no advertising is included in the current app**. Keep that statement accurate until the advertising implementation is finalized, then update the policy *before releasing ads*. AppLovin requires disclosure of relevant advertising data processing and privacy choices.
- The site links to the existing GitHub repository’s public issue tracker for 2048 support and the developer’s real GitHub profile for studio information. Add a proper developer-support email once one has been created, and use the same publisher email where appropriate across MAX and the Google Play listing.
- Do not add live Google Play links or install/download buttons until a genuine listing exists.

## Local preview

Open `index.html` in a browser, or serve the directory with:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Notes

The page is responsive, uses accessible landmark structure, respects reduced-motion preferences, and includes an SVG favicon, robots.txt, and sitemap.xml. No JavaScript framework or hosting costs are required.
