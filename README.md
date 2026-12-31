# Veytrix Mini Apps

A growing collection of lightweight browser-based business tools by **Veytrix Solutions**.

> The GitHub repository is currently named `myapp`. The project branding and application workspace are Veytrix Mini Apps. Rename the repository in GitHub Settings → General → Repository name when ready.

## Applications

The first workspace release includes ten tools:

1. Lead Manager — save prospects, stages and follow-up dates.
2. Invoice Generator — prepare invoices and print or save as PDF.
3. Proposal Generator — draft project proposals for clients.
4. Meeting Time Converter — compare Pakistan, UK and US time zones.
5. SEO Checklist — review on-page and technical SEO essentials.
6. UTM Builder — create campaign tracking URLs.
7. CSV Cleaner — remove duplicate and blank rows from CSV text.
8. ROI Calculator — estimate net profit and return on investment.
9. SaaS Pricing Calculator — estimate MRR and annualized revenue.
10. Support Tickets — track customer issues and status.

## Live deployment

The standalone app is in `mini-apps/`. A GitHub Actions workflow at `.github/workflows/pages.yml` publishes that folder to GitHub Pages whenever it changes on `main`.

To activate GitHub Pages, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. The first deployment will then run automatically on the next push, or can be started from the Actions tab.

After a successful deployment, the public site should be available at:

`https://shahid3003.github.io/myapp/`

If you rename the repository to `veytrix-mini-apps`, GitHub Pages will normally use:

`https://shahid3003.github.io/veytrix-mini-apps/`

## Notes

- The mini apps run in the browser and do not require a backend.
- Leads, tickets and checklist progress are saved in the browser's local storage on the current device/browser. They are not synced between devices.
- Invoice and proposal output can be printed or saved as PDF using the browser print dialog.
- The time converter uses the browser's IANA time-zone database, so daylight-saving transitions are reflected.

## Brand

**Veytrix Solutions** — Complete IT Solutions Company.
