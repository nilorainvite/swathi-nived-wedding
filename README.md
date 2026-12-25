# Swathi Krishna & Nived V. — Wedding Invitation

A responsive, cinematic wedding invitation built with React, Vite and Framer Motion. The design uses a burgundy, antique-gold and warm-ivory palette.

> The included couple photographs are AI-generated illustrative placeholders. They are not photographs of the real couple. Replace them with approved original photos before publicly sharing the invitation.

## Wedding details
- Bride: Swathi Krishna
- Groom: Nived V.
- Wedding: Sunday, 24 January 2027, 10:30–11:30 AM IST
- Venue: Devapadam Auditorium, Sreekrishnapuram, Palakkad, Kerala
- Pre-wedding event: Saturday, 23 January 2027, Galio Celebration, Panikkode

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Replace the AI placeholder photos
Replace the files in `public/images/` while keeping the same filenames:
- `hero-couple.jpg` — opening and hero portrait
- `our-story.jpg` — Our Story section
- `wedding-portrait.jpg` — gallery / formal portrait
- `gallery-candid.jpg` — gallery / candid portrait

Alternatively, update the paths in `src/config/weddingImages.js`. The rest of the site will automatically use the new images.

## Configure WhatsApp wishes
Edit `src/config/weddingDetails.js` and set `whatsappNumber` to the recipient's country-code + phone number, digits only (example format: `919876543210`). The form opens WhatsApp with the guest's name and message. No guest data is stored by this static site.

## Configure background music
Add a properly licensed audio file at `public/audio/wedding-instrumental.mp3`, then set `musicPath: '/audio/wedding-instrumental.mp3'` in `src/config/weddingDetails.js`. Browsers require a user click before audio playback.

## Deploy to Vercel
1. Push this project to a GitHub repository.
2. In Vercel, choose **New Project** and import the repository.
3. Vercel should detect Vite automatically. Use build command `npm run build` and output directory `dist`.
4. Deploy. Subsequent pushes to the production branch will trigger production deployments; other branches can create previews.

No environment variables are required for the current static site.
