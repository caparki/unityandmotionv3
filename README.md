# Unity & Motion Cloudflare Pages V6

This version is tightened to be closer to the live site, with a proper drop-in logo image slot.

## Main logo
Put your site logo here:

- `assets/images/logo.png`

If `logo.png` is missing, the site shows a simple placeholder box.

## Main page images
Put these into `assets/images/`:

- `home-hero.jpg`
- `showreel.jpg`
- `work-1.jpg`
- `work-2.jpg`
- `clients-hero.jpg`

## Optional client logos
If you want to replace the text placeholders on the Clients page with actual logo files later, create this folder:

- `assets/images/client-logos/`

Then add PNG files with these exact names:

- `slazenger.png`
- `stella-artois.png`
- `tefal.png`
- `amazon-advertising.png`
- `wimbledon.png`
- `kpmg.png`
- `watches-of-switzerland.png`
- `english-heritage.png`
- `harrods.png`
- `rosewood-london.png`
- `chanel.png`
- `shaftesbury-plc.png`
- `innovate-uk.png`
- `reebok.png`
- `heathrow.png`
- `vsu.png`
- `tesco.png`
- `rbs.png`
- `41-digital.png`
- `ukri.png`
- `airbus.png`
- `oneweb.png`
- `ses.png`
- `thales.png`

If any client logo file is missing, the site automatically falls back to text for that brand.

## Deploy
Upload to GitHub, then connect the repo to Cloudflare Pages with:
- Framework preset: None
- Build command: blank
- Output directory: /

## V7 changes
- Replaced the Work page showreel image with the provided Vimeo embed
- Removed Instagram from the header
- Tightened the header/nav spacing to be closer to the live site

## V8 desktop layout update
- Home page now matches the desktop screenshot much more closely
- Logo moved to the top-left with navigation on the top-right
- Mission section rebuilt as a two-column layout
- Main image moved below the mission block, matching the screenshot order
- Showreel embed retained on the Work page