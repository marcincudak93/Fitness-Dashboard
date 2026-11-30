# Checklist before making this GitHub repository public

## Required items

- [ ] Export/save the **latest finished Power BI Desktop `.pbix`**, including the replacement for the unlicensed custom chart used in an earlier draft.
- [ ] Copy that **final** `.pbix` into `report/` and name it `Fitness_Dashboard.pbix`.
- [ ] Confirm it opens correctly in Power BI Desktop and that the public Power BI Service link shows the intended version.
- [ ] Paste the **actual** Power BI Publish-to-web URL into `README.md` instead of `YOUR_PUBLIC_POWER_BI_URL_HERE`.
- [ ] Replace the included *development screenshot* with a fresh image from the final published report, if anything has changed.
- [ ] Check all seven report pages and verify that no visual is blurred, missing or marked **UNLICENSED**.
- [ ] Check filters, tooltips, navigation and labels in a private/incognito browser window.
- [ ] **Privacy review:** confirm you intend to publish all data embedded in the PBIX (including full training history, weight/waist measurements, names, notes and any data-source metadata). Remove or anonymize anything that should not be public.
- [ ] Remove any sensitive credentials, private URLs and unnecessary imported personal data from your public copy.
- [ ] Ensure permission to display any third-party imagery/logos used in your report; mention the competition organizer appropriately.

## Optional improvements

- [ ] Add high-quality final screenshots of two or three additional pages to `assets/` and link them from `README.md`.
- [ ] Check whether your dashboard's final navigation labels differ from those documented here and update the README if they do.
- [ ] Add a Power BI Template `.pbit` if you want to share the report structure without distributing embedded datasets.
- [ ] Add a suitable license only if you intend to permit others to reuse particular content.

## Publishing steps

1. Visit https://github.com/new and create a **public** repository named `fitness-dashboard-powerbi`.
2. Set the description listed in `docs/REPOSITORY_DETAILS.md`.
3. **Do not initialize with an extra README** when uploading these already-prepared files (or delete the duplicate after upload).
4. Choose **Add file → Upload files** and upload the folder contents, preserving folder structure (GitHub Desktop or Git can also be used).
5. Commit the files. Open the repository's home page to confirm the README preview, screenshot and links render correctly.
6. Add repository topics from `docs/REPOSITORY_DETAILS.md`, then pin it to your GitHub profile if appropriate.

GitHub's web upload supports files up to 25 MiB each. An earlier uploaded copy of this PBIX was about 6.2 MB, but check the size of your *final* file before using the browser upload.
