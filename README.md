# Data Rex

Data Rex is a DPDP compliance console for Indian companies, with a privacy firewall for AI tools. It masks personal data and checks the purpose of every AI request.

This repository holds the demo website. It is one HTML file, `index.html`, served by GitHub Pages.

## What is live
When the page is opened from GitHub Pages, these parts use the real Supabase backend in Mumbai:
- sign-up and sign-in
- authenticator two-factor authentication
- workspace roles
- AI policy
- AI connections
- Secure AI chat through the `ai-gateway` function
- AI audit log

Other screens show sample data.

The Supabase key in the page is the publishable key. It is safe to publish: row-level security in the database controls what each signed-in user can see.

The same file still runs as the claude.ai demo, using sample sign-in.

Live site: https://rajesh-productpro.github.io/data-rex/
