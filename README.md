# Latin Americans Westminster website

This is a small static website for Latin Americans Westminster with four pages: Home (`index.html`), About (`about.html`), The Event (`event.html`) and Get Involved (`get-involved.html`). `index.html` is the root landing page. The same pages adapt to screen size: desktop gets a fuller event overview, while mobile keeps the key actions prominent and trims secondary detail. It has no build step, database or analytics; the pages link to one another directly.

## Preview locally

From this directory, run:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Self-host

Copy all four HTML files to the document root of a web server you control (for example, a VPS running Caddy or Nginx), point your domain's DNS `A`/`AAAA` records at that server, and enable HTTPS. Since this is static HTML, no app server is required. Keep a copy of the source so you can update the pages and redeploy them.

Before publishing:

1. Choose and register an available domain.
2. Replace `hello@YOURDOMAIN.co.uk` in `index.html`, `event.html` and `get-involved.html` with an active mailbox on that domain.
3. Confirm event name, organiser identity, venue wording, and what contact or signup details you want to publish.
4. Configure your email provider's DNS records (MX, SPF, DKIM and DMARC) so mail can be delivered and authenticated.
5. When ticket sales are ready, publish the event and ticket types on Eventbrite. Add Eventbrite's embedded checkout widget or live event link to the Event page. Ticket prices and categories remain unannounced; checkout is intentionally disabled until those details are set. Embedded checkout requires the public site to use HTTPS.

The page describes Parliament as a proposed venue and says the event is in development; update that language only once arrangements are confirmed. The footer clarifies that the event is not affiliated with or endorsed by the UK Parliament.
