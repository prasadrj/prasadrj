# Deployment and verification

## Open locally

Download the repository ZIP from the green **Code** menu, extract it, and open `index.html` in a modern browser. The portfolio and calculators are static HTML and do not need an API key, build step, or external JavaScript package.

## Publish with GitHub Pages

A repository administrator can open [Settings → Pages](https://github.com/prasadrj/prasadrj/settings/pages), select **Deploy from a branch**, select **main** and **/ (root)**, and save. GitHub may take time to build the site. The expected project-site address, if publishing succeeds, is `https://prasadrj.github.io/prasadrj/`. Use the actual address shown in the Pages settings and verify that it loads before sharing with recruiters.

Official guide: [Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

Publishing has not been verified in this repository. The repository files are available on GitHub even without Pages.

## Calculation checks

The campaign economics model was checked against the following examples before committing:

- ₹10,000 spend, ₹10 CPC, 2% conversion, ₹1,500 order value, 40% contribution margin: 1,000 clicks, 20 expected orders, ₹30,000 revenue, ₹500 CPA, 3× ROAS, ₹600 break-even CPA, ₹2,000 modeled contribution after advertising.
- Zero spend: CPA and ROAS unavailable when their denominators are zero; contribution is zero.
- Zero CPC: rejected as invalid.

These are synthetic calculation cases, not client results. End-to-end browser, screen-reader, and live-site checks remain outstanding.

## Recruiter-ready checklist

- Verify all links and buttons on the published website.
- Check the homepage and tools on mobile and desktop.
- Confirm that case-study claims match the candidate's records.
- Add approved work samples or redacted campaign evidence only after permission.
- Confirm that any external project proposal remains clearly distinguished from actual contributions.
- Do not publish personal phone numbers, bank statements, private client files or salary documents.
