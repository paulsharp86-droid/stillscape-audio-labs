# Stillscape Audio Labs — static website

This folder contains a GitHub Pages-ready marketing and support website. No build tools, server-side app, external fonts, analytics scripts, app source, sample recordings, signing keys, or APKs are included.

## Preview
Extract the ZIP and open `index.html` in your browser. All local paths are relative; the site also works at a GitHub Pages project URL.

## Before going live
- Confirm the privacy policy matches the actual final app bundle and your support-email handling. Confirm the terms accurately identify the publisher and meet requirements in your intended markets. They are review drafts, not legal advice; seek legal review as appropriate. Remove the visible pre-release draft notices from `privacy.html` and `terms.html` and supply an effective date only once approved.
- Verify the sample and library credit files match the final Android release.
- Once STILL has a Play listing, replace the two “Coming soon to Google Play” labels in `index.html` with links to its verified public store URL.
- Include a privacy-policy link or policy text inside the Android app and provide the public URL in Play Console. Provide the terms URL separately as required.
- Keep the original private STILL application repositories separate and private.

## Publish using GitHub Pages
1. In GitHub, create a **new public repository** such as `stillscape-audio-labs`. Do not use either of the existing application repositories.
2. Extract this ZIP. Upload **every extracted file directly** (no subfolders are needed), so `index.html`, `style.css`, the other HTML pages, `still-icon.png`, and all the credit and licence text files are in the repository root. Commit the changes to the main branch. The optional empty `.nojekyll` file prevents Jekyll transformations.
3. Open repository **Settings → Pages**. Set source to Deploy from a branch, choose `main` and `/(root)`, then Save.
4. Open the URL GitHub displays once the site is published. Check the home page, support, credits, privacy and terms pages on mobile.
5. The final legal URLs will be the public Pages base URL followed by `privacy.html` and `terms.html`.

Support email: stillscapeaudiolabs@gmail.com

Official policy reference: https://support.google.com/googleplay/android-developer/answer/10144311
Consumer guarantees reference: https://www.accc.gov.au/consumers/buying-products-and-services/consumer-rights-and-guarantees
