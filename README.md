# MatriHealth — Maternal Care System

Web app for MatriHealth climate-conscious pregnancy kits: ANC registration, a pregnancy tracker, postnatal and baby care, kit ordering, weather and pollution alerts, a simulated IVRS, and NGO and ASHA portals.

## Put it on Vercel (no coding needed)

1. Create a free account at github.com and at vercel.com (sign in to Vercel with GitHub).
2. On GitHub, create a new repository called `matrihealth`. Use **Add file → Upload files** and drag in everything from this folder (not `node_modules`).
3. On Vercel, click **Add New → Project**, pick the `matrihealth` repository, and click **Deploy**. Vercel finds the settings by itself from `vercel.json`.
4. After about a minute you get a link like `matrihealth.vercel.app`. Open it on any phone.

Every time you upload changed files to GitHub, Vercel updates the site automatically.

## Run it on your own computer (optional)

Install Node.js 18 or newer, then run:

```
npm install
npm run dev
```

## What's in this version

- **Data:** saved only in each user's browser (localStorage). Next step is a real database (e.g. Supabase) so ASHAs, NGOs and doctors can see the same records.
- **Weather and AQI:** live from Open-Meteo (free, no key). If that can't load, the app shows typical values for the month, labelled "Typical estimate".
- **Payments:** demo only. Razorpay can be connected later.
- **IVRS:** simulated in the app. A provider such as Exotel or Knowlarity can be connected later.
- **Logins:** OTP is simulated (any 4 digits). A real SMS OTP comes with the backend.

## Where to change things

- Kits, prices, contents, myths, vaccine schedules, city season calendars: `src/data.js`
- Pregnancy maths, kit scheduling, alert rules: `src/logic.js`
- Colours and fonts: `src/styles.css`
