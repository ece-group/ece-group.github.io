# ECE Group Co. W.L.L – Premium Digital Contact Card

Mobile-first GitHub Pages contact card for ECE Group Co. W.L.L, Kingdom of Bahrain.

## Files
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
- Phone: +973 1720 0116
- Email: vassily@ecegroups.com
- Website: https://www.ecegroups.com
- Directions: supplied Google Maps location link in `index.html`.

The mobile layout intentionally uses generous spacing. The Save contact button appears below the expertise section rather than compressing the card to fit one screen. Animations respect `prefers-reduced-motion`.
