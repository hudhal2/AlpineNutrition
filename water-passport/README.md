# Water Passport

Safe water, verified. A class venture prototype for EGR 201 (Princeton University): a donor-facing site that turns a gift into people supplied and liters of verified safe water.

**This is a prototype.** No donations or sign-ups are collected. The sample passport record, lab results, and household prices are illustrative, and the impact figures come from a cost model with stated assumptions (about $15 a year covers one person's running cost after household fees; about $55 connects a new person; 20 liters a day is 7,300 liters a year).

## Run locally

```bash
node serve.mjs
# open http://localhost:3000
```

The page is a single static `index.html` (Tailwind and Google Fonts load from CDNs, so it needs internet). Images are in `images/`.

Share a specific view with query parameters, for example `/?amount=350&mode=keep` (`mode` is `keep` or `connect`).

## Deploy on Vercel

1. Push this folder's contents to a GitHub repository.
2. Go to https://vercel.com/new and import the repository.
3. Framework preset: **Other**. Leave the build command and output directory empty. Root directory: the folder that contains `index.html`.
4. Deploy. Every push to `main` redeploys.

## Photo credits

Photos from Wikimedia Commons, converted to black and white:

- John Nguru Kamau, Kitui County dry riverbed (CC BY-SA 4.0)
- Nzili, "Hand pump borehole Kilifi" (CC BY-SA 4.0)
- Cecil Dzwowa, "School child drinking water" (CC BY-SA 4.0)
- Johnnybam, "Boys at the Water Tank" (CC BY-SA 4.0)
- Queen Asali, "Woman fetching water in cans" (CC BY-SA 4.0)
- SuSanA Secretariat, water kiosk near Nairobi (CC BY 2.0)
- Trócaire, "Kenya 8, Livelihoods 16" (CC BY 2.0)

Licenses: https://creativecommons.org/licenses/by/2.0/ and https://creativecommons.org/licenses/by-sa/4.0/
