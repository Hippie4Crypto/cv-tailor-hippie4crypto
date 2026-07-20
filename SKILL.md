---
name: cv-tailor
description: Generate an ATS-friendly CV in PDF tailored to a specific job posting. Use when the user pastes a job posting / job description / "propuesta laboral" (text or URL) and wants a CV adapted to that company and role. Researches the company before writing, matches the posting's language and keywords, and outputs a finished PDF.
---

# CV Tailor

Turn a job posting into a tailored, ATS-friendly CV in PDF — adapted to the company,
the role, and the posting's exact vocabulary. Uses the user's real career history as
the single source of truth and researches the company before writing.

## Before first use

This skill ships with **empty** data files — no one's personal information is in this
repo. Before you can generate a CV, fill in your own facts in this skill's directory:

1. **`profile.md`** — your contact info, headline, education, and every role with real
   achievements/metrics. This is the single source of truth; the more specific, the
   better the CV.
2. **`linkedin.md`** (optional) — paste your real LinkedIn experience section verbatim
   for richer wording to draw from. Skip it if you don't want to bother; the skill falls
   back to `profile.md` alone.
3. **`gaps.md`** (optional, grows over time) — recurring skill gaps you don't want the
   CV to fabricate around. Starts empty; fill it in as patterns emerge.
4. **`applications-sent.md`** (optional, grows over time) — log of what you've already
   applied to, so the skill can flag duplicates. Starts empty.
5. **`template.html`** — the CV layout. The placeholders (`{{FULL_NAME}}`, `{{EMAIL}}`,
   `{{PHONE}}`, `{{LOCATION}}`, `{{LINKEDIN}}`, `{{DEGREE}}`, `{{INSTITUTION}}`,
   `{{EDU_DATES}}`) get filled from `profile.md` each time a CV is generated — you
   normally don't need to edit this file directly, just keep its structure for ATS
   safety (single column, standard headings, no tables/icons/graphics).

## Inputs

The user provides a job posting as **pasted text or a URL**. If a URL, fetch it
(WebFetch). If only a company name + role, ask them to paste the posting.

## Source of truth

Read `profile.md` (in this skill's directory) for the user's real career facts,
metrics, education, and contact info. **Never fabricate** employers, metrics, dates, or
achievements not in that file. If the posting wants something not in the profile, flag
it to the user instead of inventing it.

Also read, in the same directory:
- **`gaps.md`** — the user's recurring, field-relevant skill gaps. When a posting
  requires one of these, do NOT fabricate it: flag it honestly and position around it,
  and reflect it in the requirement-match gap analysis. Lean on the listed strengths.
- **`applications-sent.md`** — a log of companies/roles already applied to or CV'd.
  **Before tailoring a new CV, check it** — if the same company + role already appears
  (reposts are common, especially from staffing agencies), tell the user it's a likely
  duplicate instead of redoing it. After generating a CV or submitting an application,
  **append a new row** with date, company, role, language, comp, source, and status.

## Fit scoring and the deal-breaker veto

Before writing a CV, score the posting's fit against `profile.md` and `gaps.md` as a
compact table (requirement | ✅/⚠️/❌), then an overall X/10. Give this verdict FIRST,
before generating anything — most users value bluntness over encouragement here; ask if
unsure.

**Deal-breaker veto:** a requirement the posting marks as hard/non-negotiable
(explicit words like "Excluyente", "Required", "must-have", or a flatly stated minimum
like "completed Bachelor's degree") kills the score almost regardless of how well the
rest matches, unless `profile.md` genuinely covers it. Don't average it away — three
strong ✅s next to one violated hard requirement is still a low score, not a 6/10. Score
it low and say plainly which requirement is the blocker. A requirement phrased as
"preferred" / "nice to have" / "a plus" is soft and can be outweighed by strong matches
elsewhere — don't treat it as a veto.

Default threshold: build the CV only around 7/10 or higher, unless the user says
otherwise (e.g. they're prioritizing income and want weaker fits built anyway — follow
their call).

## Process

### 1. Parse the posting
Extract and note:
- **Role title** (exact wording — use it in the CV subtitle and profile).
- **Language** of the posting (es/en) — the CV MUST be in the same language. Detect it
  from the posting text itself; do NOT default to any one language. State the detected
  language before writing and confirm if ambiguous.
- **Hard requirements** (years, skills, tools, domain).
- **Keywords / phrases** the ATS likely screens for — capture exact terms. These go
  verbatim into the CV.
- **Soft signals** (culture, values, what they emphasize).

### 2. Research the company
Before writing, run light research (WebSearch / WebFetch) to understand:
- What the company actually does, its size/stage, sector, and tone.
- If the posting is from a recruiter ("nuestro cliente"), note that the real employer
  may be unnamed — research what you can from clues.
- Anything that lets you tailor the profile/angle credibly.
Keep it to 1-3 quick searches. Summarize 2-4 findings you'll use for tailoring. Do not
fabricate company facts; if research is thin, say so and proceed on the posting alone.

### 3. Map experience to the posting
- Choose which of the user's achievements to surface and which to downplay.
- **Reframe in the posting's vocabulary** — same facts, their language. Avoid niche
  jargon a general audience won't know.
- Reorder bullets so the most relevant achievement leads each role.
- Drop or soften jargon that doesn't help this audience (e.g. industry-specific slang
  the target employer wouldn't recognize).
- **Notable-backer / brand-name mentions** (a well-known investor, client, or
  partner name from `profile.md`): only surface it when it's a credibility signal for
  THIS employer — e.g. a startup pitching to another startup. For a traditional/
  corporate or unrelated-sector employer it means little (or reads as niche), so drop it
  and describe the company by its plain model instead (e.g. "B2B SaaS startup"). Same
  logic for other company descriptors — lead with the model the employer relates to
  (B2B/B2C, sector) rather than niche-specific framing.
- Pick the skills line from the profile's skills pool using the posting's exact terms.

### 4. Write the CV
Fill `template.html` (in this skill's directory). Rules:
- Same language as the posting.
- Tailored subtitle (role-aligned) and a 4-5 line profile rewritten toward the posting.
- Bullets: achievement-first, metric when one exists, active verbs, **no em dashes**.
  Quantification formula for each bullet: **[strong verb] + [what you owned] +
  [quantified result] + [how/context]** (e.g. "Designed and scaled the affiliate systems
  that drove 15x ROI and $4B+ in referred volume, partnering with industry leaders").
  A bullet without a number should at least name concrete scope/outcome, never just an
  activity.
- Section headings in the posting's language (e.g. ES: Perfil, Aptitudes, Experiencia
  Profesional, Educación, Idiomas).
- **Languages:** never list the CV's own language as "native" — it's obvious and wastes
  a line (a Spanish CV does NOT list "Español (nativo)"; an English CV does not list
  "English (native)" unless that's actually a differentiator). List only the *other*
  language(s) with the proficiency level. If that leaves the Idiomas section with a
  single item, **fold it into the Aptitudes/Skills line** (e.g. end with "· Inglés
  (avanzado)") and drop the standalone Idiomas heading rather than spend a whole section
  on one line.
- ATS-safe: single column, standard headings, no tables/columns/icons/graphics.
- One page if it fits cleanly; two max. Prefer trimming filler words and folding
  single-item sections over shrinking the font to fit.
- Real facts only.

### 4b. Seniority positioning (ALWAYS — this is core, not optional)
The CV must read as a **senior / leadership** professional, never as a junior executor
(adjust this section down for genuinely junior/entry-level profiles, but default to
senior framing whenever the real facts support it). Same facts, senior framing. Apply
throughout:

- **Lead with ownership and strategy, not tasks.** Every bullet should start from
  "I owned / I led / I defined / I directed the strategy", not "I helped with / I
  assisted / I supported / I participated in".
- **Strong senior verbs (ES):** Lideré, Definí, Dirigí, Diseñé la estrategia, Encabecé,
  Fui responsable de, Construí y escalé, Establecí, Tomé decisiones sobre, Reporté a
  Dirección / nivel C. **Avoid junior verbs:** ayudé, asistí, colaboré en tareas,
  participé, apoyé, contribuí a (unless leading something).
- **Frame scope as end-to-end and cross-functional leadership:** owned the full funnel,
  led across teams, managed stakeholders at C-level, set the strategy and the KPIs (not
  just executed someone else's).
- **Surface business impact and decision-making**, not activity. Numbers +
  "decidí / prioricé / optimicé en base a datos" signal seniority.
- **Subtitle and Perfil** must signal level: use Lead / Head / Manager / Strategist
  framing aligned to the posting, and language like "lideré la estrategia",
  "responsable de", "reporté a la Dirección".
- **Coordination ≠ subordination.** Reframe "coordiné con X" as leading/aligning
  cross-functional efforts, not taking orders.
- Never use diminishing qualifiers ("ayudé un poco", "tareas de apoyo", "asistente de").
- Keep it credible: senior framing of REAL achievements only. Do not invent a team,
  a title, or scope that did not exist. Seniority is in the framing and verbs, not in
  fabricated facts.

**Anti-pattern to avoid (this is what makes a CV read junior):** flat, task-list
bullets that open with a weak verb and just describe an activity. Every such bullet
must be rewritten to open with strategy/ownership + business outcome + scope.

- Weak openers to avoid as the FIRST word of a bullet: Gestioné, Coordiné, Acompañé,
  Colaboré, Participé, Ayudé, Moderé, Apoyé, Trabajé en (ES) / Managed, Helped,
  Supported, Assisted, Coordinated, Participated, Worked on (EN). They describe motion,
  not leadership or impact.
- **Lukewarm verbs that sound timid — avoid even though they seem senior:** "Influí en"
  (reads as "I had some influence", not ownership), "Contribuí a", "Aporté a", "Apoyé la
  estrategia". Replace with a verb that asserts you drove the outcome: "Impulsé",
  "Orienté", "Moldeé", "Definí" (when true). E.g. NOT "Influí en el roadmap de Producto"
  → "Impulsé el roadmap de Producto traduciendo insights de usuarios en decisiones de
  negocio".
- Strong openers to lead with: Definí, Lideré, Dirigí, Diseñé, Construí, Escalé,
  Encabecé, Impulsé, Fui responsable de (ES) / Owned, Led, Defined, Drove, Built,
  Scaled, Directed, Spearheaded (EN).
- Each bullet should answer "what did I own and what business result did it produce?",
  not "what task did I do". Name the scope (end-to-end, the brand, the strategy, a
  named client/market) and the outcome/metric.

Before/after pattern (apply this transformation everywhere):
- Flat: "Gestioné y moderé comunidades internacionales, soporte y onboarding."
  Senior: "Lideré la comunidad y las comunicaciones internacionales, escalando el
  engagement y la educación de producto."
- Flat: "Colaboré con Producto en mejoras de UX."
  Senior: "Impulsé el roadmap de Producto traduciendo insights de usuarios en
  decisiones de negocio."
- Flat: "Acompañé lanzamientos, campañas y colaboraciones."
  Senior: "Dirigí lanzamientos, campañas y colaboraciones, posicionando la marca en
  mercados internacionales."

The Profile/summary follows the same rule: open with scope and level ("Líder de... con
5+ años escalando... de punta a punta"), include reporting level (C-level) and the
strongest 3-4 proof points, and close with the standout differentiator.

### 4c. ATS optimization (maximize parse + match — ALWAYS apply)
No CV "scores 100/100" universally: every ATS scores against the specific posting's
keywords. The goal is twofold — make the CV 100% machine-parseable, and maximize keyword
match for THIS posting. Apply all of the following:

- **Mirror the posting's exact hard skills and tools, verbatim, in the Skills/Aptitudes
  section.** If the posting says "Google Analytics 4 (GA4)", "Meta Ads", "demanda",
  write those exact strings (only for skills the user actually has — never fabricate).
  Use the posting's wording, not a synonym, so the ATS string-matches.
- **Pair acronyms with their spelled-out form** so the ATS matches either: "CRM
  (Customer Relationship Management)", "GTM (Go-to-Market)", "CRO (optimización de
  conversión)", "SEO (posicionamiento en buscadores)". Do this on first use in the
  Skills line or Profile.
- **Echo the exact job title** from the posting in the subtitle and/or Profile (e.g. if
  the posting says "Customer Success Manager", that exact phrase should appear), since
  many ATS weight title match heavily.
- **Contact info as plain selectable text in the body**, never inside a PDF
  header/footer region, never as an icon or image. Include, each clearly readable: full
  name, email, phone, city/country, LinkedIn URL (spelled out, e.g.
  linkedin.com/in/your-handle). The template already does this — keep it.
- **Keep section headings standard and literal** (Experiencia Profesional / Work
  Experience, Educación / Education, Aptitudes / Skills, Idiomas / Languages, Perfil /
  Profile). Do not invent creative headings ("My Journey") — ATS look for the standard
  ones.
- **Dates in a consistent, parseable format** on every role (e.g. "Ago. 2025 –
  Actualidad" / "Aug 2025 – Present"). Same format across all entries.
- **No characters that can break parsing inside bullets**: use real `<ul><li>` bullets
  (the template does). The middot "·" separator in the Skills line is fine; do NOT use
  arrows (→) or emojis anywhere in the CV body.
- **Keep the bullet marker inline (`list-style-position: inside` in the template).** Do
  NOT revert the `<ul>`/`<li>` CSS to a default outside marker: weasyprint emits an
  outside "•" as a separate positioned text object, so ATS parsers read every bullet
  glyph detached from its text (markers cluster together, out of order). The template's
  `inside` + hanging-indent rule renders "• text" as one inline run that extracts
  correctly. Verify this in step 6.
- **.docx fallback:** PDF with selectable text works for modern ATS (Greenhouse, Lever,
  most Workday). But some strict/legacy ATS (Taleo, some Workday/SmartRecruiters
  configs) parse .docx more reliably. If the user asks, or the application portal looks
  legacy, offer a .docx version. To produce one from the same HTML:
  `pandoc <filled.html> -o "<output-dir>/CV-<Name>-<Company>.docx"` (requires pandoc).
  Verify the .docx still reads as single-column plain text.

### 4d. Tightness & non-redundancy (ALWAYS — every word earns its place)
Be exacting about this: assertive phrasing, zero filler, zero repetition. A CV that
says the same thing twice or pads with decoration reads weaker, not fuller. Apply
before declaring the CV done — re-read each section as if hunting for things to cut.

- **No two bullets in the same role may cover the same theme.** Each bullet = a distinct
  angle (e.g. acquisition/growth metric ≠ engagement/retention ≠ launches/partnerships).
  If two bullets restate the same achievement, MERGE them into one stronger bullet or
  cut the weaker one. When two bullets describe one workstream, fold the cycle into the
  main bullet instead of listing it separately.
- **Cut filler words and decorative phrases.** They add length, not credibility. Kill
  ornamental phrases like "de punta a punta" / "end-to-end" (only keep when it genuinely
  defines scope), "alta autonomía" padding, "exitosamente", "de manera efectiva", and any
  adjective that doesn't change the meaning. Tighten before shrinking the font.
- **Prefer the tight term over the long one** when both are clear: "ROI" not "retorno
  sobre la inversión", "workflows con IA" not "soluciones con IA". (This is in slight
  tension with the ATS acronym-pairing rule in 4c — pair the acronym with its full form
  only for terms an ATS might not recognize; universally known ones like ROI/CRM/UX/GTM
  can stand alone.)
- **No redundant Skills items.** Drop items already implied by a broader one or by each
  other. One term per concept. Don't list the CV's own language (see Languages rule in
  step 4).
- **Don't list the company's home country twice.** If the role meta line shows the
  location, don't also put the country in the company descriptor.
- **Company descriptor = the model the employer relates to.** Lead with B2B/B2C + sector,
  not internal jargon or investor names (see the brand-name rule in step 3).
- After applying all cuts, re-read once more: if a phrase could be deleted without
  losing meaning or impact, delete it.

### 5. Render the PDF
Write the filled HTML to a scratch/temp location, then render with weasyprint:
```
weasyprint <filled.html> "<output-dir>/CV-<YourName>-<Company-or-Role>.pdf"
```
weasyprint produces selectable text (ATS-readable) — install it if missing
(`pip install weasyprint` or `brew install weasyprint`). Name the output file after the
company or role so multiple tailored CVs don't overwrite each other. Ask the user where
they want the PDF saved (e.g. their Desktop) if it's not obvious.

### 6. Verify and report
- Generate a preview to confirm layout, e.g.:
  `qlmanage -t -s 1100 -o <scratch-dir> "<pdf>"` (macOS) then view the PNG, or open the
  PDF directly.
- Confirm: one/two pages, text not clipped, accents render, key posting keywords present.
- ATS check: exact job title echoed, posting's hard skills/tools mirrored verbatim in
  Skills, acronyms paired with full form, standard headings, consistent date format, no
  emojis/arrows in the CV body, contact as plain text.
- **Bullet parse check:** extract the PDF text the way an ATS does and confirm bullets
  read inline ("• Definí…"), not as a detached cluster of "•" markers. Quick check:
  `python3 -c "from pdfminer.high_level import extract_text as e; print(e('<pdf>'))"`
  (requires pdfminer.six). If markers come out detached, the `list-style-position:
  inside` rule was lost — restore it in template.html.
- Report the saved path and a short list of the tailoring decisions you made (which
  achievements you surfaced, what vocabulary you matched, what you downplayed).
- **Requirement-match summary (show this to the user).** Give a compact gap analysis
  mapping each of the posting's hard requirements (from step 1) to the user's evidence,
  marking each ✅ covered (with the proof) or ⚠️ gap. Then two short lists: **keywords now
  present** in the CV vs. **keywords not included** (and why — e.g. truthfully doesn't
  apply). This makes the tailoring transparent and surfaces real gaps to address rather
  than hiding them — it complements, never overrides, the honesty guardrails below.
- Offer to (a) tweak the CV, (b) write a tailored cover letter / application message.

## Honesty guardrails
- No invented metrics, employers, or dates.
- If a part-time/contract role is listed, don't present it as full-time.
- If the user clearly lacks a hard requirement, say so plainly and suggest how to
  position around it — don't paper over it with fabrication.
