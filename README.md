# ECE Group Co. W.L.L — Digital Contact Card

Mobile-first digital contact card for ECE Group Co. W.L.L, Kingdom of Bahrain.

## Files
- `index.html` — standalone contact card. The company logo is embedded in the HTML and is also included as `logo.png`.
- `logo.png` — original supplied ECE Group penguin mark.
- `ece-group.vcf` — downloadable contact card.

## Contact details
- Address: Building 52, Road 385, Block 304, Manama, Kingdom of Bahrain, P.O. Box 20178
- Phone: +973 1720 0116
- Email: vassily@ecegroups.com
- Website: https://www.ecegroups.com
- Directions: https://maps.app.goo.gl/SKcr9UXyzkj2tDJk9?g_st=ac

## Latest design refinements
- The original penguin mark is rendered in white on the navy hero to integrate with the background; the underlying PNG remains unchanged.
- The four quick links use smaller, more proportionate circular buttons.
- The save action reads `Save contact` and has no download icon.
- Fax is omitted.

## Publish with GitHub Pages
1. Upload `index.html`, `logo.png`, and `ece-group.vcf` to the repository root.
2. In GitHub, open **Settings → Pages**.
3. Select the desired branch and `/ (root)` folder, then save.
4. Open the generated Pages URL on a phone and test Call, Email, Website, Directions, and Save contact.


## Logo reveal animation
The penguin logo uses a one-time, sub-second reveal when the card loads, with a subtle ring accent. The decorative hero rings remain static, and the reveal is disabled for visitors who prefer reduced motion. No animation library or external script is required.
