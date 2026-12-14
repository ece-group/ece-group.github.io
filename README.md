# ECE Group Co. W.L.L – Premium Digital Contact Card

Mobile-first GitHub Pages contact card for ECE Group Co. W.L.L, Kingdom of Bahrain.

## Files
- `og-image.png` – 1200×630 preview image shown when the link is shared (WhatsApp, iMessage, LinkedIn).
- `index.html` – responsive contact card, animated hero logo reveal, contact links, expertise section and Save contact action.
- `logo.png` – original ECE Group penguin logo asset (also embedded in the HTML so the page logo does not depend on a separate image request).
- `ece-group.vcf` – vCard contact file downloaded by the Save contact button.

## Publish on GitHub Pages
1. Upload all files to the root of the `ece-group/ece-group.github.io` repository.
2. Commit to the `main` branch.
3. In Settings → Pages, select Deploy from a branch, `main`, and `/(root)`.
4. The site is published at https://ece-group.github.io/.

## Contact details
- Address: Building 52, Road 385, Block 304, Manama, Kingdom of Bahrain; P.O. Box 20178.
- Phone: +973 3991 1287 (Call and WhatsApp)
- Email: vassily@ecegroups.com
- Website: https://www.ecegroups.com
- Directions: supplied Google Maps location link in `index.html`.

The mobile layout intentionally uses generous spacing. The Save contact button appears below the expertise section rather than compressing the card to fit one screen. Animations respect `prefers-reduced-motion`.

## Logo intro animation
The hero logo is now inline vector (SVG) so it stays sharp on every screen. On open: the ring draws clockwise with a leading spark, the penguin then walks out of the distance (size and height follow real perspective, 8 waddle steps that slow to a stop), and lands with ice ripples, a soft glow and a ring pulse. The text and action buttons then fade in. Tap or click the logo to replay. Timings are in the `T` object at the bottom of `index.html`. With reduced-motion enabled the finished logo shows immediately.

## Latest update
Single phone number +973 3991 1287 is used for Call, WhatsApp, the phone row and the contact file. Save contact and Share now sit at the top; the contact file includes the name field, company flag and logo photo. Text is 11px or larger, spacing follows a 4/8/12/16/24/32/48 scale, and the card is capped at 520px wide on desktop. After the logo animation every detail fades in one after another.
- Social links: LinkedIn (company/ece-groups) and Instagram (@ece.groups) sit below the expertise box and are also saved in the contact file.
- Faster reveal: details start fading in 0.5s after opening (40ms apart, 0.5s each) and are all visible by about 1.5s, while the penguin is still walking.
