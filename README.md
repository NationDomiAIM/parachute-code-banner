# Verdansk Parachute Code Banner

Browser tool for the Free Verdansk Parachute banner. Type a redeem code and download a transparent 1098×450 PNG, or paste a list of codes and download them all as a ZIP.

## Use

1. Open the GitHub Pages link for this repo and sign in with the staff login.
2. Type the code in **Redeem code** and click **Download PNG**.
3. For several codes, paste one per line in **Batch** and click **Download all as ZIP**.

The code is drawn where the XXXX placeholder sits in the original PSD, with the same black drop shadow and yellow outer glow.

## Font

The PSD uses HitmarkerText-Bold, which isn't included here because it's a licensed font. The tool uses Barlow Semi Condensed ExtraBold (SIL Open Font License, see `OFL.txt`) and squeezes it to Hitmarker's width. For an exact match, click **Load Hitmarker Text Bold** and pick your font file. It stays in your browser only.

## Files

- `index.html`: the tool
- `banner.enc`: the banner with everything except the code, encrypted. It only opens with the staff login
- `barlow-sc-extrabold.woff2`: built-in font (subset)
- `amplified-logo.png`: Amplified lockup

## Hosting

Settings > Pages > Deploy from a branch > `main` / root.
