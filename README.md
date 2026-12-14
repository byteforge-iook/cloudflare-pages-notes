# Cloudflare Pages notes

Deployment notes for static sites on Cloudflare Pages.

## Redirects

`public/_redirects` handles simple rules:

```
/old-page /new-page 301
/go/example https://example.com 302
```

Notes:
- 302 for outbound affiliate-style links you may change later
- 301 only when the move is permanent
- Redirect rules are evaluated top to bottom, first match wins

## Custom domain + email

- Pages custom domain needs the zone on Cloudflare DNS
- Email Routing can forward `contact@yourdomain` to a personal inbox
  without running a mail server. Remember the MX records it adds.

## Caching

HTML is revalidated, hashed assets are cached hard. If a deploy looks stale,
check whether you're looking at a cached HTML shell before blaming the build.
