# Cocoa Beach Dentistry (Dr. David Che) — Website Redesign Pipeline

## Quick Reference
- Owner: Dr. David Che, D.D.S.
- Contact: spacecoastdentist@gmail.com / (321) 783-7411
- Current Site: https://cocoabeachdentistry.com
- Recommended Price: $900
- Site Score: 2/10
- Tier: SOLID

---

## Implementation Plan

### Design Direction

**Color Palette:**
| Role | Color | Hex |
|---|---|---|
| Primary | Ocean Teal | `#00A89E` |
| Secondary | Deep Navy | `#002147` |
| Accent | Soft Seafoam | `#D6F0EE` |
| Light Base | Clinical White | `#FAFCFC` |
| Text | Slate | `#2D3748` |

Directly extends the existing brand — teal and navy are already in the logo. The seafoam (#D6F0EE) is new: a very light tint of the teal used as card backgrounds and section fills. It keeps the "clean and coastal" feeling without making the site feel like a sterile medical office. The three-wave logo motif is preserved and made larger.

**Typography (Google Fonts):**
- Headlines: **Lora** — a refined serif that communicates professionalism and care; conveys "experienced dentist" rather than "corporate chain"
- Body: **Inter** — extremely readable at small sizes; clinical without being cold; the standard for healthcare UX
- CTA/Labels: **Inter** SemiBold, 14px, slightly tracked

**Mood/Vibe:** Warm professionalism. Not a faceless dental chain — a genuine 22-year relationship-based practice. The coastal setting (Cocoa Beach) is a subtle backdrop, not the main theme (this isn't a surf dentist). Primary emotional drivers: trust, calm, kindness. Secondary hook: Dr. Che is genuinely unique (Simon & Schuster author, 22 years, insurance-free model starting 2026) and that should feel discoverable on the site.

---

### Sitemap

1. **Home** — Trust-first landing page; answers "why this dentist?"; drives appointment booking.
2. **Services** — Master hub for all dental services with brief descriptions and links to sub-sections.
3. **Preventive & General Care** — Cleanings, X-rays, exams, deep scaling; captures routine care patients.
4. **Restorative Dentistry** — Fillings (amalgam-free), crowns, bridges, dentures, extractions; targets patients with immediate dental needs.
5. **Cosmetic Dentistry** — Teeth whitening/bleaching; targets cosmetic-intent searchers.
6. **Dental Implants** — Dedicated page; implants are high-value and high search-volume; deserve their own SEO real estate.
7. **New Patient Info** — Insurance update (CIGNA/GEHA from Jan 2026), what to expect, medical history form link, FAQs.
8. **About Dr. Che** — 22-year story, University of Illinois background, author of Total Law of Attraction, philosophy of care.
9. **Book Appointment** — Actual online booking (Zocdoc embed or direct scheduling widget), plus phone/email as backup.

---

### Page-by-Page Breakdown

#### 1. Home Page

**Section 1 — Hero**
- Layout: Full-width hero, 85vh. Left side: headline on clinical white with teal accent; right side: a warm, professional photo of Dr. Che smiling with a patient (or a professional portrait if patient photos unavailable).
- Headline (Lora Bold, large): "Cocoa Beach's Dentist — 22 Years of Healthy Smiles"
- Sub-headline (Inter, 18px): "Family & Cosmetic Dentistry on the Minutemen Causeway. Accepting New Patients."
- CTA: "Book an Appointment" (teal fill button) — this links to an actual scheduling page, NOT a phone number scroll
- Secondary: "(321) 783-7411" displayed as a tap-to-call link below the button
- Logo (three-wave SVG) top-left; nav transparent → white on scroll
- Mobile: Single column, photo below headline; CTA full-width

**Section 2 — Trust Strip**
- 4 items, teal background, white text
- "22 Years in Practice" | "Amalgam-Free Fillings" | "4.8 Stars on Google" | "Accepting New Patients"
- Mobile: 2×2 grid

**Section 3 — Services Overview**
- Layout: 3-column card grid (2 rows)
- Cards: Cleanings & Prevention | Fillings & Restorations | Crowns & Bridges | Dental Implants | Cosmetic / Whitening | Extractions
- Each card: Teal icon (custom SVG tooth/smile motifs), service name, 1-sentence description, "Learn More" link
- Card background: Seafoam (#D6F0EE), white on hover

**Section 4 — "Why Dr. Che" Feature**
- Layout: 2-column — large portrait photo left, text right (or alternating on mobile)
- Copy: 3 short paragraphs: (1) 22 years on Cocoa Beach, genuinely knows his patients; (2) Amalgam-free fillings since before it was standard; (3) soft reference to his authorship and philosophy of holistic wellbeing
- Pull quote: "Dr. Che is an excellent dentist. His staff is the best." — Google Review

**Section 5 — Insurance Notice (Important)**
- Layout: Soft seafoam band, not alarming in styling — informational, not emergency
- Headline: "Insurance Update for 2026"
- Copy: "Beginning January 2026, our office will accept CIGNA and GEHA dental insurance. For all other insurance plans, we will gladly file your claim and you will be reimbursed directly by mail. Patients with Health First or Flex Spend cards are welcome."
- This section prevents angry patients and saves Dr. Che phone calls — it's an SEO-discoverable FAQ answer

**Section 6 — Testimonials**
- 3 cards in a row (carousel on mobile)
- Featured: "DESERVES MORE THAN 5 STARS!!! Kind, informative & professional." | "Best dentist I've ever had. Always gets me in on time." | "Dr. Che is an excellent dentist. His staff is the best."

**Section 7 — Booking CTA Band**
- Navy background, white text
- Headline: "Ready to Schedule? Book Online 24/7"
- Sub-copy: "No need to wait until we're open — pick your time and we'll confirm by the next business day."
- CTA: "Book My Appointment" button (teal)
- Hours displayed: Mon–Fri 9am–5pm

**Section 8 — Footer**
- 3 columns: Logo/tagline | Services links | Contact/hours
- Address: 495 Minutemen Causeway, Cocoa Beach, FL 32931
- Phone, email, Google Maps link
- Small-caps tagline: "Giving you another good reason to smile"

---

#### 2. Services Page

**Section 1 — Page Hero**
- Narrow teal banner; Lora Bold headline: "Comprehensive Dental Care for the Whole Family"

**Section 2 — Service Category Grid**
- 4 large cards, each linking to a dedicated sub-page or anchor section
- Preventive & General | Restorative | Cosmetic | Implants
- Each: Large icon, name, 2–3 bullet list of what's included, "Learn More" arrow

**Section 3 — Insurance Note**
- Brief reminder inline: "We accept CIGNA and GEHA. All other insurance patients receive direct reimbursement by mail."

---

#### 3. Preventive & General Care Page

**Section 1 — Hero**
- Headline: "Keep Your Smile Healthy — Preventive Dentistry in Cocoa Beach"

**Section 2 — Service Cards**
- Routine Cleanings | Deep Cleaning / Scaling | Dental Exams | Digital X-Rays
- Each: What it is, why it matters, how often recommended, 1-sentence on Dr. Che's approach

**Section 3 — CTA**
- "Schedule Your Next Cleaning" — Book Now button

---

#### 4. Restorative Dentistry Page

**Section 1 — Hero**
- Headline: "Fix, Restore, and Protect — Restorative Dentistry That Lasts"

**Section 2 — Services**
- Tooth-Colored Fillings (Amalgam-Free) | Porcelain Crowns | Permanent Bridges | Extractions | Dentures
- Special callout box for amalgam-free: "We've been mercury-free since day one. Your fillings match your teeth."

**Section 3 — CTA**

---

#### 5. Cosmetic Dentistry Page

**Section 1 — Hero**
- Headline: "Brighter Smiles — Professional Teeth Whitening in Cocoa Beach"

**Section 2 — Whitening Options**
- In-office bleaching vs. take-home trays (if offered); what to expect; results timeframe

**Section 3 — Before/After CTA**
- "See the Difference — Book a Consultation"

---

#### 6. Dental Implants Page

**Section 1 — Hero**
- Headline: "Dental Implants in Cocoa Beach — A Permanent Solution"

**Section 2 — What Are Implants?**
- Plain-language explainer: implant vs. bridge vs. denture; candidacy criteria; process overview (consultation → surgery → crown)

**Section 3 — Why Dr. Che for Implants**
- 22 years of experience; personalized care; not a franchise

**Section 4 — CTA**
- "Schedule an Implant Consultation"

---

#### 7. New Patient Info Page

**Section 1 — Welcome Message**
- Headline: "New to Cocoa Beach Dentistry? Here's What to Expect."
- Warm copy about the first visit: relaxed atmosphere, no judgment, honest recommendations

**Section 2 — Medical History Form**
- Large CTA: "Complete Your Medical History Form Before Your Visit" (link to existing form or PDF)

**Section 3 — Insurance Information**
- Full explanation of the 2026 insurance policy change: CIGNA/GEHA accepted; others reimbursed by mail; Health First/FSA welcome
- FAQ format: "Do you take [insurance]?" → clear answers

**Section 4 — Location & Parking**
- Map embed, parking notes, nearby landmarks (Minutemen Causeway is a recognizable address)

**Section 5 — FAQs**
- "How do I book?" | "Do you take walk-ins?" | "What if I'm nervous about dental work?" | "Do you offer payment plans?"

---

#### 8. About Dr. Che Page

**Section 1 — Doctor Feature**
- Large portrait, Lora Bold name/credential header
- Narrative: University of Illinois at Chicago, College of Dentistry, graduated 2001 → practice founded 2004 on Cocoa Beach → 22 years serving families in Brevard County
- Copy tone: warm, personal, uses "I" voice

**Section 2 — Published Author Feature**
- "Beyond the Chair — Dr. Che's Published Work"
- Cover image of "Total Law of Attraction" (Simon & Schuster)
- 2–3 sentences on the book and what it reveals about his philosophy: belief that overall wellbeing connects to everything, including dental health
- Link to book (Amazon or publisher)

**Section 3 — Philosophy of Care**
- 3 short principles: Honesty about what you need | Comfort as a priority | No upselling for profit's sake

**Section 4 — Staff Section**
- "The People You'll Meet" — cards for front desk staff and hygienists if willing to be featured

---

#### 9. Book Appointment Page

**Section 1 — Header**
- Headline: "Book Your Appointment — Online, 24/7"
- Sub-copy: "Choose a time that works for you. We'll confirm your appointment the next business day."

**Section 2 — Booking Options**
- Primary (large): Embedded Zocdoc widget or Calendly/Acuity scheduler
  - Allows patients to select service type, date/time, provide basic contact info
  - NO credit card collected; NO medical info collected through the widget
- Secondary: "Prefer to call? (321) 783-7411" — Mon–Fri 9am–5pm
- Tertiary: "Email us: spacecoastdentist@gmail.com"

**Section 3 — What to Bring**
- Insurance card (if applicable) | List of current medications | Previous dental records (if new patient)
- Link to medical history form

**Section 4 — Location**
- Map embed: 495 Minutemen Causeway, Cocoa Beach, FL 32931

---

### Component Specifications

**Navigation Bar**
- White background (no transparency trick needed — dental site should feel clean and clinical from the start)
- Teal left border accent on active page link
- Links: Services | About Dr. Che | New Patients | Book Appointment
- "Book Appointment" is a teal pill button, right side
- Mobile: Hamburger → slide-in from right, white background

**Footer**
- Navy (#002147) background, white text
- Tagline in Lora Italic: "Giving you another good reason to smile"
- 3 columns: logo/tagline | Quick links | Contact
- Copyright + license/credential line

**Appointment Form / Booking Widget**
- Embedded scheduling widget fills most of the page; no custom-built form collecting protected health information (PHI) — use an established HIPAA-compliant tool (Zocdoc, NexHealth, or Acuity with HIPAA addon)
- Contact inquiry form (NOT for medical info): Name, Phone, Email, Question — simple 4-field form via Formspree

**CTA Buttons**
- Primary: Teal (#00A89E), white text, 4px radius, Inter SemiBold 15px
- Secondary: Navy (#002147) outline
- Hover: Darken teal 10%, 0.2s ease

**Testimonial Cards**
- White card, seafoam top border (3px)
- Lora Italic 17px for quote
- Inter 13px for reviewer name
- Google Stars icon (orange)

---

### Technical Notes

**Stack:** Static HTML5 + Tailwind CSS v3 + vanilla JS. A dentist office with 9 pages and content that rarely changes is a perfect static site candidate. No WordPress needed, no security vulnerabilities from CMS plugins.

**HIPAA Note:** The booking widget must be a HIPAA-compliant service (Zocdoc, NexHealth, or Acuity's HIPAA tier). The static site itself never collects PHI. The medical history form should be a HIPAA-compliant third-party form (JotForm HIPAA, or existing paper form PDFed and emailed). Make this clear to Dr. Che during onboarding.

**Responsive Breakpoints:**
- 375px: Single column, full-width CTAs, tap-to-call phone links
- 768px: 2-column layouts, side-by-side hero
- 1280px: 3-column grids, full desktop nav

**SEO Basics:**
- Title tags: `[Service] in Cocoa Beach, FL | Cocoa Beach Dentistry — Dr. David Che`
- Target keywords: "dentist Cocoa Beach FL," "dental implants Cocoa Beach," "teeth whitening Cocoa Beach," "family dentist Brevard County"
- Schema: Dentist (LocalBusiness subtype), AggregateRating, OpeningHours
- Meta description for home: "Dr. David Che — 22 years of family & cosmetic dentistry in Cocoa Beach, FL. Cleanings, implants, whitening, and more. Book online today."
- Image alt text: "Dr. Che examining patient at Cocoa Beach Dentistry" etc.

**Performance Targets:**
- LCP < 2.5s
- No third-party scripts blocking initial render (booking widget loads lazily)
- Lighthouse 90+ mobile

---

## Pricing Analysis

### Recommended Price: $900

**Scope Justification:**
9 pages, appointment booking integration, HIPAA-awareness in design decisions, and a clean content migration from a very sparse 2-page current site. This is solidly standard business site territory.

| Item | Detail |
|---|---|
| Pages | 9 pages |
| Booking Integration | Zocdoc or Acuity embed setup |
| Insurance Notice | Dedicated informational section (saves Dr. Che phone calls) |
| HIPAA Considerations | Widget selection and form design guidance |
| Base range | Standard: $900–$1,200 |
| **Recommended** | **$900** (low end — clean 9-page scope, no complex e-commerce or menus) |

**Payment Structure:**
- $450 upfront (50%) before work begins
- $450 on delivery and approval

**Upsells:**
- Monthly Maintenance: $75/mo — content updates, security, uptime monitoring; especially valuable for a solo practitioner with no IT support
- Google Business Profile Optimization: $150 — 4.8 stars/41 reviews is strong but thin; GBP optimization + photo uploads would improve local search ranking significantly
- Domain & Hosting Setup: $100 — move to faster, SSL-secured hosting

**Total with all upsells (Year 1):** $900 + $900 maintenance + $150 GBP + $100 hosting = **$2,050**

---

## Pitch — Email Version

**Subject:** Your "Book Appointment" button doesn't book appointments

Hi Dr. Che,

I was looking at cocoabeachdentistry.com today, and I found something worth flagging: the "Request Appointment" button on your site doesn't actually schedule anything — it just scrolls the page down to your phone number and email. If a patient is trying to book after 5pm, or on a weekend, they have no way to do it. They'll find another dentist who has online booking.

In 2026, most patients — especially the under-50 crowd — expect to be able to book online before they ever pick up the phone. Your 4.8-star Google rating and 22 years of experience are genuinely strong selling points, but the website currently has two pages, some generic surfing stock photos, and a broken booking flow. It's not representing what you've built.

I'm David Gibson, a web designer based in Brevard County (dgib.me). For your practice, I'd build a clean 9-page site with actual online scheduling (Zocdoc or Acuity), a proper services breakdown covering implants, cosmetic whitening, and your amalgam-free approach, and a clear page explaining your new insurance policy for 2026 — which will save you a lot of "do you take my insurance?" phone calls.

The full project is $900 — $450 to start, $450 when it's done. I can also optimize your Google Business Profile for $150 one-time, and offer $75/month maintenance if you want the site to stay current without any effort on your end.

I'd be happy to put together a free homepage mockup so you can see the direction before committing. No pressure. Just reply here or call me at [your number].

David Gibson
dgib.me | [your phone]
Brevard County, FL

---

## Pitch — In-Person Script

**Opening:**
"Hi, I'm David Gibson — I'm a local web designer out of Brevard. Is Dr. Che available for just a couple of minutes? I noticed something on your website I wanted to flag in person."

*(If Dr. Che or office manager is available, continue. A front desk staff member who relays the message is also fine — leave a card and ask for the best time to call.)*

**Bridge to Problem (show on phone):**
"So here's your website on my phone — this is what a patient sees when they're searching for a dentist in Cocoa Beach. They click 'Request Appointment' — and watch what happens. It just scrolls down. It doesn't actually book anything. If someone is looking at this at 8pm on a Sunday and wants to schedule before their Monday morning, they have no way to do that. They're going to find someone else."

*(Scroll down to the rest of the page.)*

"The whole site is really just two pages right now. For 22 years in practice, 4.8 stars, and Dr. Che being a published Simon & Schuster author — this site isn't doing any of that justice."

**Mockup Teaser:**
"I put together a quick idea of what the homepage could look like — clean, modern, with the teal and navy from your existing logo, a real booking widget embedded, and your services laid out clearly. Can I show you?"

*(Show mockup.)*

**Price Drop:**
"The full site is $900 — 9 pages, actual online booking, your 2026 insurance update explained on the site so patients know what to expect, and a proper about page that mentions the book. $450 to start, $450 when it's done."

**Close:**
"I'll do a free homepage mockup so you see exactly what you're getting before any decision. That work?"

---

### Objection Handlers

**"I'm not very tech-savvy — I don't want to manage a website."**
"That's exactly why I offer $75/month maintenance. You'd never touch the site. Any updates — new services, insurance changes, whatever — you email me and I handle it. The booking widget also runs itself; patients book, you get an email notification. There's genuinely nothing for you to manage."

**"I'm changing my insurance situation in January — maybe wait until then?"**
"That's actually a reason to do it now, not later. The new site would explain the insurance change clearly and proactively — it would reduce confused calls, and new patients searching for CIGNA or GEHA dentists in Cocoa Beach would find you instead of going elsewhere. The sooner it's up, the more smoothly the transition goes."

**"My current patients just call me."**
"Your loyal patients will keep calling — that's great. But a new family who just moved to Cocoa Beach is going to Google 'dentist near me' and make a decision in about 30 seconds based on the website they see. You have the reviews and the credentials to win that decision. The website just needs to show it."

---

## Strategic Notes

**Best time to visit:** Arrive at 9:15–9:45am on a Monday or Tuesday, before the morning appointments fill up. Dental offices have a brief window at open before the first patients arrive. Alternatively, call directly and ask for Dr. Che — this is a small solo practice, he likely answers or the front desk can get him.

**Rapport tip:** The Simon & Schuster book ("Total Law of Attraction") is a genuinely interesting differentiator — almost no dentist in Brevard County is also a published author with a major publisher. Reference it. It signals you did real homework and will make Dr. Che feel seen. Ask about the philosophy connection to his dental practice.

**Urgency framing:** The broken booking button is the lead hook — it's something that can be demonstrated live on a phone in 10 seconds. The 2026 insurance change is a secondary urgency: new patients need to be able to find this information online before January or they'll call confused or choose another dentist. Both create natural time pressure without being pushy.

**Sensitive note:** The current site has some odd, unfinished content (incomplete sentences, half-filled service sections). Don't call this out as embarrassing — frame it as "you built this practice on relationships and word of mouth; the website never needed to carry the weight, but that's shifting now." Keeps the tone respectful.
