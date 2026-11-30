# Cape Shield – Meta Ads Landing Page

A simple landing page for Meta (Facebook/Instagram) campaigns. Its structure is based on the reference page pljcarpentry.us/ss, and its brand, offer, form and copy come from lp.capeshieldroofingandsiding.com.

```
meta/
  index.html       # landing page (HTML + inline CSS/JS, no build step)
  thank-you.html   # confirmation page (for tracking the Lead conversion)
  images/          # optimized images (WebP, no EXIF data)
```

## How to publish

Upload the `meta/` folder to the root of the client's LP **on the same domain**, so the page lives at
`https://lp.capeshieldroofingandsiding.com/meta/`.

The form posts to `/ghl.php`, the same backend the current LP already uses to send leads to GoHighLevel. That is why the page has to stay on the same domain. To use a different endpoint, edit `FORM_ENDPOINT` at the top of the `<script>` in `index.html`.

Example URL for an ad:
`https://lp.capeshieldroofingandsiding.com/meta/?utm_source=meta-ads&utm_medium=conversao&utm_campaign=auto&utm_content=mid-funnel&utm_term=financing`

## Form fields sent to `ghl.php`

`name`, `phone`, `email`, `service`, `timeline`, `consentTransactional`, `consentMarketing` (the same names as the current LP), plus:
`lead_source` ("Meta Ads LP"), `form_location` (hero/footer), `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `fbclid`, `page_url`.

## Tracking

- GTM `GTM-MGRPVWXB` (the same container as the current LP) on both pages.
- `dataLayer` events: `form_start`, `generate_lead`, `click_to_call`, `cta_click`, `thank_you_view`.
- If the Meta Pixel (`fbq`) is loaded by GTM, the page also fires `Lead` when the form is submitted and `Contact` when the phone number is clicked.
- Suggested Meta conversion: a page view of `/meta/thank-you.html` or the `generate_lead` event.
