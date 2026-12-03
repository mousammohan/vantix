# Vantix agency portfolio

A dependency-free, responsive multi-page portfolio. The Vantix logo supplied with the brief is used with its original navy/electric-blue identity. Project descriptions are based on the previously discussed projects; artwork is explicitly illustrative, not actual client screenshots. Confirm project attribution and tech stacks before public launch.

## Run locally

Requires Node.js 20 or later. From this directory:

```sh
npm start
```

Open http://localhost:3000. No dependency installation is required. To run the endpoint tests: `npm test`.

## Configure before publishing

- Edit `public/site-config.json` with your real email, WhatsApp number (country code, digits only), social URLs, and live project URLs. Empty values are intentionally hidden. No fake testimonials, live links or contact details are shown.
- Replace illustrative project previews with genuine, authorized screenshots in the homepage and case-study HTML files. Update descriptions/technology labels as needed. Replace the sample testimonial section with approved client feedback.
- Budget ranges are provisional INR options, not Vantix price commitments. Edit the form and its server allowlist together.
- Inquiries are validated and stored privately in `data/inquiries.jsonl` (or `$DATA_DIR/inquiries.jsonl`). The endpoint does not send emails, and there is no admin dashboard. Set up an email/CRM notification integration before launch if required. Restrict file access to authorized staff and set retention/deletion policies. The application does not expose this directory publicly. The simple rate limit is per connecting IP, per process; adapt it to your host's trusted proxy and production traffic.
- The form includes a basic purpose notice, not a full privacy policy. Add your actual business privacy notice and relevant legal details before going live. Add canonical and social sharing URLs once your domain is known.

## Deploy (Node host, e.g. Railway)

Upload the folder contents to a GitHub repo. Create a Node service from the repo, start command `npm start`. Set `DATA_DIR` to a mounted persistent directory (e.g. `/data`) and mount a volume there. The server reads `PORT` automatically. Do not rely on ephemeral files for customer inquiries. Configure a custom domain and HTTPS via your host. Static hosts can serve `public/`, but the form requires a backend endpoint; a static-only deployment cannot store inquiries.

## Project structure

- `public/index.html`: home page
- `public/work/`: three independent case-study pages
- `public/styles.css`: shared design system and responsive styles
- `public/app.js`: menus, scroll reveals, contact/link config, inquiry submission
- `server.js`: static server and private inquiry endpoint
- `test/server.test.js`: API/static checks
