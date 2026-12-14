# Cape Shield – Meta Ads Landing Page

A simple landing page for Meta (Facebook/Instagram) campaigns. Its structure is based on the reference page pljcarpentry.us/ss, and its brand, offer, form and copy come from lp.capeshieldroofingandsiding.com.

```
meta/
  index.html       # landing page (HTML + inline CSS/JS, no build step)
  thank-you.html   # confirmation page (for tracking the Lead conversion)
  images/          # optimized images (WebP, no EXIF data)
```

## GoHighLevel integration (tag `lp-prime`)

The form sends the lead straight to the client's GHL through an **Inbound Webhook** (JSON POST from the browser). It does not depend on `ghl.php`, so the page works on any host (GoDaddy included).

1. In GHL: Automation → Workflows → Create Workflow → trigger **Inbound Webhook** → copy the URL.
2. Paste the URL into `FORM_ENDPOINT` at the top of the `<script>` in `meta/index.html` (already set to the live workflow "Contact Created - LP Meta Ads (lp-prime)").
3. In GHL, send a test lead from the LP so the trigger "learns" the fields, then add these actions:
   - **Create/Update Contact**: First Name ← `first_name`, Last Name ← `last_name`, Email ← `email`, Phone ← `phone`.
   - **Add Contact Tag**: `lp-prime`.
   - (optional) Add Note / custom fields with `service`, `timeline`, UTMs.
4. Publish the workflow.

Fields sent: `first_name`, `last_name`, `full_name`, `email`, `phone` (E.164, +1…), `service`, `service_code`, `timeline`, `consent_transactional_sms`, `consent_marketing_sms`, `tags` ("lp-prime"), `source`, `form_location`, `page_url`, `submitted_at`, `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `fbclid`.

## How to publish

Upload the contents of `meta/` to a folder on the hosting (e.g. `public_html/meta/` in the GoDaddy cPanel File Manager) and open `https://<domain>/meta/`.

Example ad URL:
`https://<domain>/meta/?utm_source=meta-ads&utm_medium=conversao&utm_campaign=auto&utm_content=mid-funnel&utm_term=financing`

## Tracking

- GTM `GTM-MGRPVWXB` (the same container as the current LP) on both pages.
- `dataLayer` events: `form_start`, `generate_lead`, `click_to_call`, `cta_click`, `thank_you_view`.
- If the Meta Pixel (`fbq`) is loaded by GTM, the page also fires `Lead` when the form is submitted and `Contact` when the phone number is clicked.
- Suggested Meta conversion: a page view of `/meta/thank-you.html` or the `generate_lead` event.
