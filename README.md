# Expiration Notification LLC — placeholder site

Compliance-minimum static site: home page, Privacy Policy, Terms & Conditions.
Built to give Twilio's A2P 10DLC campaign registration and Stripe underwriting a
live, public URL for the Privacy Policy and Terms pages. No build step — plain
HTML/CSS, deployable as-is via GitHub Pages.

## Deploy to GitHub Pages

I don't have GitHub authenticated in this session, so this last step is on you —
it's about 5 minutes.

1. **Create a new repo** on GitHub (public — GitHub Pages on a private repo
   requires a paid plan). Suggested name: `expiration-notification-site`.
2. **From this `site/` folder**, push it to that repo:
   ```bash
   cd path/to/site
   git init
   git add .
   git commit -m "Initial placeholder site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/expiration-notification-site.git
   git push -u origin main
   ```
3. **Enable Pages**: on GitHub, go to the repo's **Settings → Pages**, set
   "Source" to the `main` branch and `/ (root)` folder, then save.
4. GitHub will publish the site at:
   ```
   https://<your-username>.github.io/expiration-notification-site/
   ```
   so your live Privacy Policy and Terms URLs (for the Twilio campaign
   registration fields and Stripe's business-verification form) will be:
   ```
   https://<your-username>.github.io/expiration-notification-site/privacy.html
   https://<your-username>.github.io/expiration-notification-site/terms.html
   ```
   It typically takes 1–2 minutes after enabling Pages for the URL to go live.

## Swapping in a real domain later

Once the domain is registered, add a `CNAME` file to this folder containing
just the domain (e.g. `expirationnotification.com`), point the domain's DNS at
GitHub Pages (an `A` record set or a `CNAME` record to
`<your-username>.github.io`, per GitHub's custom-domain docs), and set the
custom domain in the same Settings → Pages screen. The `/privacy.html` and
`/terms.html` paths stay the same, so nothing you register with Twilio or
Stripe needs to change — just the hostname.

## Before real launch

The Privacy Policy and Terms content here is a first-pass draft written to
unblock registration, not counsel-reviewed legal copy. Have TCPA/FTC counsel
review both pages — especially the refund/cancellation language in Terms §4,
which is still placeholder pending the final pricing decision — before opening
signups to the public.
