PROJECT_NAME: kineo-clinique-constantine
REPO_NAME: kineo-clinique-constantine-site
CLIENT_NAME: KINEO - Clinique de Rééducation Fonctionnelle et Balnéothérapie
CLIENT_TYPE: Clinique de rééducation fonctionnelle, kinésithérapie, balnéothérapie et podologie
CLIENT_CITY: Zouaghi, Constantine, Algeria
CLIENT_ADDRESS: 2 Boulevard des Cliniques, Zouaghi, 25000 Constantine, Algérie
CLIENT_URL: https://kineo-dz.com/
CLIENT_EMAIL: info@kineo-dz.com
CLIENT_PHONE: +213 44 984 400 ; +213 552 59 39 42
SOCIAL_URLS: https://www.facebook.com/kineo.dz/ ; https://www.instagram.com/kineo.clinique/
LANGUAGE: French (default) + Arabic (RTL)
MAPS_URL: https://maps.app.goo.gl/ik1tjDaBYs8ohar2A
AGENCY_URL: (not provided)

NOTE: The source brief in this folder is README.md (no separate PROJECT_BRIEF.md existed). This file mirrors the canonical fields extracted from README.md plus public research.

CURRENT_SITE_WEAKNESSES:
- The existing site https://kineo-dz.com/ was unreachable during research (domain returned NXDOMAIN); the only archived snapshot is behind a bot-challenge page, so the current site experience cannot be evaluated live.
- Public listings carry inconsistent opening hours and a long, unstructured service list with no clear category descriptions, no online appointment-request path, and social-only educational content.
- A clean, mobile-first bilingual (French/Arabic) site with a structured service catalogue, responsible medical wording and a simple appointment-request flow gives visitors from Instagram/Facebook a clear next step.

BUSINESS_DETAILS:
- Official description: "Clinique de Rééducation Fonctionnelle et Balnéothérapie" (Facebook logo also reads "Balnéothérapie et Podologie").
- Core services from README: rééducation fonctionnelle, post-opératoire, orthopédique/traumatologique, neurologique (AVC), respiratoire, pédiatrique, périnéale, thérapie manuelle, massage thérapeutique; balnéothérapie, hydrothérapie, hydrojet, hammam, rééducation aquatique; électrothérapie, TECAR, ondes de choc, cryothérapie, pressothérapie, ultrasons, paraffine, mécanothérapie; podologie, pied diabétique, podométrie, acupuncture, consultations spécialisées.
- Services to confirm before publishing as active: aquabike, consultations du sommeil, horaires exacts, équipe médicale.

INTERACTIVE_BOOKING_AND_MEDIA_RULES:
- Build in `public/` only (public/index.html + public/data/content.json), French default with Arabic RTL translation and a visible language switcher.
- Appointment request form in both languages (name, phone, requested service, preferred date, preferred period, optional message) with validation, instant recap and one-click call/email/copy actions; clearly states the clinic must confirm availability and is NOT a confirmed booking.
- Do NOT create public/admin.html.
- Tag every image [REAL] or [GENERIC_STOCK] in CLIENT_RESEARCH.md; stock illustrations must be labelled as illustrations on the site.

OUTREACH_AND_DEPLOYMENT:
- Deploy public strictly to Cloudflare Pages (https://kineo-clinique-constantine.pages.dev - NEVER *.workers.dev).
- Gmail outreach draft via webhook (never auto-send), CSV log, Google Sheets CRM sync and Telegram notification per skills/ship-notify-log.
