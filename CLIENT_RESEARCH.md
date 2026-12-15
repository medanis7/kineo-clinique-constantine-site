# Client Research — KINEO (Clinique de Rééducation Fonctionnelle et Balnéothérapie)

## Identity
- **Business name:** KINEO — Clinique de Rééducation Fonctionnelle et Balnéothérapie (Facebook logo tagline: "Clinique de Rééducation Fonctionnelle, Balnéothérapie et Podologie")
- **Type:** Clinique de rééducation fonctionnelle, kinésithérapie, balnéothérapie / hydrothérapie, physiothérapie, podologie et consultations spécialisées
- **City:** Zouaghi, Constantine (25000), Algérie
- **Address:** 2 Boulevard des Cliniques, Zouaghi, Constantine, Algérie
- **Main phone:** +213 44 984 400 (044 984 400)
- **Additional phone:** +213 552 59 39 42 (0552 59 39 42)
- **Email (from brief):** info@kineo-dz.com
- **Website:** https://kineo-dz.com/
- **Maps reference:** https://maps.app.goo.gl/ik1tjDaBYs8ohar2A
- **Facebook:** https://www.facebook.com/kineo.dz/ (page ID 713425925189546, also `facebook.com/p/KINEO-clinique-de-Rééducation-61578611090796/`)
- **Instagram:** https://www.instagram.com/kineo.clinique/ (bio snippet via search: "CLINIQUE DE RÉDUCATION FONCTIONNELLE BALNÉOTHÉRAPIE ET PODOLOGIE — Boulevard des cliniques, zouaghi Constantine — 044 984 400 — 0552593942/0661172039")
- **Language:** Français (default) + العربية (RTL)

## Source Access Notes (honest crawl log)
- `https://kineo-dz.com/` did not resolve during research (NXDOMAIN confirmed via system DNS and Google DoH; the domain appears offline/lapsed at research time). It is treated as the clinic's existing/reference site, not as proof of absence of a website.
- Wayback Machine holds a single 2024-03-29 HTML capture, but it returns the host's "One moment, please..." bot-challenge page (raw HTML boilerplate stripped, no usable copy). One genuine image from the site (`/wp-content/uploads/2024/02/419086679_..._n.jpg`, capture 2025-02-02) was recovered and is the real clinic façade photo.
- Facebook page HTML returned an error page for logged-out scraping; the official page profile picture was retrieved at 720×720 via the public Graph picture endpoint (`graph.facebook.com/713425925189546/picture`). This is the high-resolution KINEO logo.
- Instagram returned a logged-out 404 shell (no bio/posts extractable directly). Snippets from search results were used only for context, not as a source of invented facts.
- Public directories consulted for context: Yashfine (fiche 1867 — description, services list, 9 watermarked collage images), Gleauty (listing + clinic news posts), Dalil-Atibaa. Watermarked directory collages were **not** used on the site to avoid third-party watermarks and misrepresentation.

## Brand Colors & Typography (from real logo)
- **Aqua / turquoise primary:** #17B4C4 – #38C9D6 (logo water texture, KINEO "eo" infinity wave, dotted wave underline)
- **Deep navy / medical blue:** #0B2C4A – #163B5C (logo wordmark on façade, headings)
- **Dark slate grey:** #4A4F55 (KINEO wordmark on light logo variant)
- **Backgrounds:** white / soft neutral #F4F8FA; light aqua tint #E6F7F9 for highlights
- **Typography:** clean geometric/humanist sans (prototype uses "Plus Jakarta Sans" + system fallback; "Noto Kufi Arabic" for Arabic RTL)

## Services Extracted (README + Yashfine/Gleauty context)
- **Rééducation fonctionnelle:** rééducation fonctionnelle, post-opératoire, orthopédique et traumatologique, neurologique, après AVC, respiratoire, pédiatrique, périnéale, mécanothérapie.
- **Kinésithérapie / thérapies manuelles:** thérapie manuelle, massage thérapeutique, kinésithérapie respiratoire, rééducation périnéale, biofeedback/électrostimulation (directory).
- **Balnéothérapie & hydrothérapie:** balnéothérapie, hydrothérapie, rééducation aquatique, massage à l'eau / hydrojet, hammam, piscine. **Aquabike: disponibilité à confirmer** (non listé comme actif sur le site).
- **Physiothérapie / techniques:** électrothérapie, TECAR, ondes de choc, cryothérapie, pressothérapie, ultrasons, bains de paraffine, mécanothérapie.
- **Podologie:** podologie, pied diabétique, podométrie. (Gleauty news, 26/11/2026: la Pr Salima Sebti, professeure en médecine physique et réadaptation, spécialiste en podologie et pied diabétique, intervient sur le pied diabétique — information non utilisée sur le site sans confirmation.)
- **Consultations spécialisées:** consultations spécialisées, acupuncture. **Consultations du sommeil: disponibilité à confirmer.**
- **Équipe:** noms de praticiens trouvés sur un annuaire tiers uniquement (non confirmés par la clinique) → **aucun nom, titre ou photo d'équipe n'est publié** sur le prototype.

## Opening Hours
- Public directories disagree: Yashfine lists "Samedi – Jeudi 08:30 – 19:00, Vendredi fermé"; a Facebook post snippet (avr. 2025) mentions "ouverte du samedi au jeudi, de 8h30 à 17h".
- **Non confirmé → le site n'affiche aucun horaire définitif** et invite à confirmer auprès de l'accueil par téléphone.

## Social & WhatsApp Contacts
facebook_url: https://www.facebook.com/kineo.dz/
instagram_url: https://www.instagram.com/kineo.clinique/
linkedin_url:
phone_whatsapp:

> WhatsApp: aucun lien `wa.me` / `api.whatsapp.com` ni numéro WhatsApp officiel n'est publié sur les sources accessibles → champ laissé vide (non inventé). WhatsApp n'est donc pas présenté comme canal officiel sur le site.

## Current Site Weaknesses / Opportunities (observed)
- Existing domain unreachable at research time (site vitrine hors ligne ou instable) alors que la clinique communique activement sur Facebook/Instagram.
- Longue liste d'actes sans explication ni catégories compréhensibles pour un patient arrivant des réseaux sociaux.
- Aucun parcours de demande de rendez-vous en ligne (téléphone uniquement).
- Horaires incohérents selon les annuaires, aucune FAQ patient structurée.
- Logo officiel disponible, photos de façade réelles récupérables ; visuels intérieurs propres non disponibles publiquement → illustrations clairement étiquetées.

## Asset Table
| File | Tag | Description | Source URL |
|------|-----|-------------|------------|
| public/images/client/logo.jpg | [REAL] | Official KINEO logo, 720×720, aqua water texture ("Clinique de Rééducation Fonctionnelle, Balnéothérapie et Podologie") | https://graph.facebook.com/713425925189546/picture?type=large |
| public/images/client/profile.jpg | [REAL] | Original logo file supplied in the project folder (200×200) | Provided in workspace `public/images/client/profile.jpg` |
| public/images/client/clinic-exterior.jpg | [REAL] | Real clinic façade at Zouaghi with KINEO sign and French/Arabic signage, 1368×1440 | https://kineo-dz.com/wp-content/uploads/2024/02/419086679_10233480995149944_6958233133195160113_n.jpg (via https://web.archive.org/web/20250202104837id_/) |
| public/images/stock/stock-rehab-gym.jpg | [GENERIC_STOCK] | Illustration — bright rehabilitation/gym equipment room (not the clinic) | https://images.unsplash.com/photo-1540497077202-7c8a3999166f |
| public/images/stock/stock-massage.jpg | [GENERIC_STOCK] | Illustration — therapeutic massage hands on back (not the clinic) | https://images.unsplash.com/photo-1519823551278-64ac92734fb1 |
| public/images/stock/stock-neuro-rehab.jpg | [GENERIC_STOCK] | Illustration — brain anatomy model (not the clinic) | https://images.unsplash.com/photo-1559757148-5c350d0d3c56 |
| public/images/stock/stock-orthopedic-rehab.jpg | [GENERIC_STOCK] | Illustration — practitioner fitting a wrist brace (not the clinic) | https://images.unsplash.com/photo-1597764690523-15bea4c581c9 |
| public/images/stock/stock-balneotherapy-pool.jpg | [GENERIC_STOCK] | Illustration — pool at sunset, balneotherapy mood (not the clinic) | https://images.unsplash.com/photo-1572331165267-854da2b10ccc |
| public/images/stock/stock-manual-therapy.jpg | [GENERIC_STOCK] | Illustration — manual therapy on neck/shoulder (not the clinic) | https://images.unsplash.com/photo-1519824145371-296894a0daa9 |
| public/images/stock/stock-hammam.jpg | [GENERIC_STOCK] | Illustration — wood-panelled sauna/hammam-style cabin (not the clinic) | https://images.unsplash.com/photo-1583416750470-965b2707b355 |

**Media honesty summary:** The logo and the clinic façade photo are genuine KINEO assets. All interior, pool, hammam, treatment and equipment visuals are generic Unsplash illustrations, explicitly labelled "Illustration" on the site and in the outreach email, and should be replaced by the clinic's own newer photos. No stock image is presented as depicting the real clinic; no team or patient photo is used.

## Extraction Summary (copy tone)
Reassuring, clear, medically responsible French. Position KINEO as a single destination in Zouaghi, Constantine for functional rehabilitation, physiotherapy and balneotherapy. Avoid cure promises; explain that techniques are chosen after assessment and are not suitable for everyone. Appointment requests are requests pending clinic confirmation; no online payment, no patient records.
