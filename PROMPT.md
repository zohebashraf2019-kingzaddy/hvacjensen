# Website Prompt — Reno HVAC Comfort Advisor (Lead-Gen Landing Page)

Build a single-page, mobile-first lead-generation website for an **independent HVAC Comfort Advisor in Reno/Sparks, Nevada**. The page represents the **advisor personally** (his name + the title "Comfort Advisor"), **not** the installing company. **Do not mention any HVAC company name, logo, or brand anywhere** on the site, in metadata, or in image alt text. The goal is one thing: **capture homeowners who need to replace their furnace, AC, or whole system — especially those whose system just went down — and get their name + phone number.**

---

## 1. Business snapshot
- **Who:** Jensen — Comfort Advisor, Reno / Sparks / Northern Nevada (placeholder name; easy to change in one config block)
- **Audience:** Homeowners researching replacement, and homeowners with **no heat or no AC right now**
- **Services:**
  1. Full system replacement (furnace + AC together)
  2. Furnace replacement
  3. AC replacement
  4. Ductwork — design, replacement, sealing, installation
  5. Water quality — softeners, filtration, reverse osmosis
- **Selling points:** Financing available (low monthly payment options, on approved credit), competitive pricing vs. the Reno market, free in-home assessment, fast scheduling for no-heat / no-AC situations, one person to deal with from quote to install
- **Primary CTA:** "Get My Free Replacement Quote" (form)
- **Secondary CTA:** Call / Text the advisor directly (tap-to-call, tap-to-text)

## 2. Look & feel
- **Mood:** Trustworthy, calm, local, fast. A real person, not a call center.
- **Palette (heat vs. cool):**
  - Deep navy `#0E1A2B` (base/backgrounds)
  - Ember orange `#FF6A2B` (heating, primary buttons, urgency)
  - Ice blue `#5CC8FF` (cooling accents)
  - Warm cream `#F6F2EA` (light sections)
  - Slate text `#1C2733`, muted `#6B7785`
- **Type:** "Bricolage Grotesque" (bold headlines), "Inter" (body)
- **Signature visual:** an animated thermostat dial in the hero — the arc sweeps from ice blue to ember orange, with a toggle that flips between "Heat" and "Cool" modes.
- Rounded cards (16–20px radius), soft shadows, generous whitespace, subtle scroll-reveal animations. No stock "HVAC guy thumbs-up" clichés.

## 3. Page structure (top to bottom)
1. **Urgency bar (sticky, top):** "No heat or no AC? Text me now — same-week replacements available" + tap-to-text button.
2. **Header:** Advisor name + "Comfort Advisor · Reno, NV", nav links (Services, Financing, How it works, FAQ), "Call" button.
3. **Hero:**
   - Headline: "Furnace or AC giving out? Get a straight answer and a new system — fast."
   - Sub: "I'm Jensen, a Reno comfort advisor. I'll come out, size the right system for your home, show you honest pricing and financing options, and get you installed quickly."
   - Bullets: Free in-home quote · Financing available · Competitive Reno pricing · Fast install for no-heat/no-AC
   - Right side: **Quick Quote form card** (multi-step) + the thermostat dial visual.
4. **"Is your system down right now?" emergency strip:** two big buttons — "My heat is out" / "My AC is out" — each pre-selects urgency in the form and scrolls to it.
5. **Services grid (5 cards):** Full System, Furnace, AC, Ductwork, Water Quality — icon, 1–2 lines, "Get a quote" link.
6. **Signs it's time to replace:** age 15+ years, rising bills, repeated repairs, uneven rooms, strange noises/smells, R-22 refrigerant.
7. **Financing section:** "Comfort now, pay over time." Example language: low monthly payment options, quick approval, on approved credit. No specific APR or rate claims unless provided.
8. **Why work with a Comfort Advisor:** one point of contact, right-sized system (not upsold), clear written quote, competitive pricing, local Reno knowledge (high-desert winters/summers).
9. **How it works (3 steps):** Tell me about your home → Free in-home assessment & options → Install & enjoy.
10. **FAQ (accordion):** How fast can you install? Do you offer financing? Repair or replace? What size system do I need? Do you handle ductwork? What about water quality?
11. **Final CTA band:** "Let's get your home comfortable again." Form button + call/text.
12. **Footer:** Advisor name, service area (Reno, Sparks, Sun Valley, Spanish Springs, Carson City, Fernley), phone, email, and a compliance line: "Independent comfort advisor. Installation performed by a licensed Nevada contractor. NV License #______." Privacy note on the form.
13. **Mobile sticky bottom bar:** "Call" | "Text" | "Free Quote".

## 4. Lead form (the most important part)
- Multi-step, 3 short steps with a progress bar:
  1. What do you need? (Full system / Furnace / AC / Ductwork / Water quality / Not sure)
  2. How urgent? (System is down now / Within 2 weeks / Just researching) + Home size (approx sq ft) + ZIP
  3. Name, phone, email (optional), best time to call, consent checkbox
- Submits to a form service (Web3Forms/Formspree) via a single config value; falls back to opening an email to the advisor if no key is set.
- Success state: "Got it, {name}! I'll reach out shortly. If your system is down, text me now at {phone}."
- Track a `lead_submit` event hook for later Google Ads / Meta pixel.

## 5. SEO & tech
- Static HTML/CSS/JS, one `index.html`, deploys to Vercel with zero config.
- Title: "Furnace & AC Replacement in Reno, NV | Free Quote & Financing — Jensen, Comfort Advisor"
- Meta description, Open Graph tags, LocalBusiness-style JSON-LD without any company brand.
- Keywords: furnace replacement Reno, AC replacement Reno, HVAC replacement Sparks, new furnace financing Reno, no heat Reno.
- Accessible: semantic HTML, labels, focus states, 4.5:1 contrast, reduced-motion support.

## 6. Rules
- No company name or logo anywhere.
- No invented reviews, ratings, or certifications. Leave testimonial slots out until real ones exist.
- No specific prices, APRs, or "$0 down" claims unless the advisor supplies them.
- All contact info and the advisor's name live in one `CONFIG` object at the top of the script.
