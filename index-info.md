# Information about `index.html`

## Summary
- **Title:** `Real Estate` (from `<title>`).
- **Purpose:** Landing/home page for a real-estate / housing template showcasing homes, pricing, deals, testimonials, contact, and newsletter signup.
- **Audience:** Prospective home buyers and site visitors looking for properties, pricing info, and contact.

## Metadata found
- **Charset:** `utf-8`.
- **Viewport:** present (`width=device-width, initial-scale=1, shrink-to-fit=no`).
- **Meta keywords/description/author:** empty (tags present but blank).

## Assets & Technologies
- **CSS:** `css/bootstrap.css`, Google Fonts (`Poppins`, `Raleway`), `css/style.css`, `css/responsive.css`.
- **JS:** `js/jquery-3.4.1.min.js`, `js/bootstrap.js`, `js/custom.js`.
- **Images (examples used):** `images/logo.png`, `images/square.png`, `images/about-img.jpg`, `images/s-1.jpg` ... `images/s-6.jpg`, `images/d-1.jpg`, `images/d-2.jpg`, `images/u-1.png` ... `images/u-4.png`, `images/client.jpg`, `images/location.png`, `images/phone.png`, `images/mail.png`, `images/fb.png`, `images/twitter.png`, `images/linkedin.png`, `images/youtube.png`.
- **Other embeds:** Google Maps iframe with an API key visible in the URL.

## Page structure / main sections
- Header / navigation with mobile overlay menu.
- Hero slider with headline and CTA.
- Search form section (category + location inputs).
- About section.
- Our Homes / Sales grid showcasing property images.
- Pricing section (Basic / Standard / Premium plans).
- Deal / promo section.
- "Why Choose Us" metrics.
- Testimonials carousel.
- Contact section with map + contact form.
- Info/footer with contact details, useful links, newsletter, and social icons.

## Accessibility & Security observations
- **Missing `lang` attribute** on `<html>` — add `lang="en"` (or appropriate locale) for screen readers and SEO.
- Many `img` tags have empty `alt` attributes — add descriptive `alt` text for accessibility and SEO.
- Some interactive elements (menu button, links) lack ARIA labels — consider `aria-label` on buttons and meaningful link text.
- Contact and newsletter forms have empty `action` attributes — add proper server endpoints or `mailto:`/JS handling as needed.
- **Exposed Google Maps API key** in iframe URL: key appears directly in markup. This is a security risk — restrict the key by HTTP referrer or remove it and use a server-side proxy or environment-protected key.

## SEO & Meta suggestions
- Add a descriptive meta description (150–160 chars) summarizing the page.
- Improve `<title>` to include brand or location, e.g., "Real Estate — Find Your Dream Home in Cebu".
- Add canonical link, Open Graph (`og:`) tags, and Twitter Card metadata for better sharing.
- Include structured data (JSON-LD) for `Organization` and `LocalBusiness` or `RealEstateAgent` as appropriate.

## Suggested `<head>` snippet
Paste into the `<head>` (customize the values):

```html
<meta name="description" content="Find your dream home in Cebu — modern designs, competitive pricing, and trusted service. Contact us for listings and quotes." />
<link rel="canonical" href="https://example.com/" />
<meta property="og:title" content="Real Estate — Find Your Dream Home in Cebu" />
<meta property="og:description" content="Find your dream home in Cebu — modern designs, competitive pricing, and trusted service." />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://example.com/" />
<meta property="og:image" content="https://example.com/images/og-image.jpg" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="Real Estate — Find Your Dream Home in Cebu" />
<meta name="twitter:description" content="Find your dream home in Cebu — modern designs, competitive pricing, and trusted service." />
```

## JSON-LD example (Organization)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Your Company Name",
  "url": "https://example.com",
  "logo": "https://example.com/images/logo.png",
  "contactPoint": [{
    "@type": "ContactPoint",
    "telephone": "+09518230183",
    "contactType": "customer service"
  }]
}
</script>
```

## Quick recommended fixes (priority order)
- Add `lang` attribute to the `<html>` tag.
- Fill the `<meta name="description">` with a concise unique description.
- Replace the exposed Google Maps API key; restrict or remove it.
- Add descriptive `alt` attributes to images.
- Add `rel="noopener noreferrer"` to external links that open in new tabs (if used).
- Provide `action` targets for forms or implement JavaScript handlers.

## Files created
- `index-info.md` (this file) saved at project root.

---
If you want, I can:
- Insert the suggested meta tags directly into `index.html` (create a backup first).
- Add `lang` and some basic accessibility fixes automatically.
- Generate an `og-image` placeholder and update the head with exact URLs.

Which of the above would you like me to do next?