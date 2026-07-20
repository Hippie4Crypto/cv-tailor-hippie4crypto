# cv-tailor

A [Claude Code](https://claude.com/claude-code) skill that turns a job posting into a
tailored, ATS-friendly CV in PDF — matched to the company, the role, and the posting's
exact vocabulary.

Given a job posting (pasted text or a URL), the skill:
1. Parses the posting for role title, language, hard requirements, and ATS keywords.
2. Quickly researches the company.
3. Scores your real fit against the posting (with a "deal-breaker veto" for hard
   requirements you don't meet — no grade inflation).
4. Writes a senior-framed, ATS-optimized CV from your real facts (no fabrication, ever).
5. Renders it to PDF and verifies the layout and ATS-parseability.
6. Logs the application so it can spot duplicate/reposted listings later.

## Setup

This skill ships with **empty** data files — there is nothing of mine in here. Before
using it:

1. Copy this folder into your Claude Code skills directory (e.g. `~/.claude/skills/`).
2. Fill in `profile.md` with your real contact info, education, and work history —
   this is the single source of truth the skill will never contradict.
3. Optionally fill in `linkedin.md` (richer wording), `gaps.md` (skill gaps to be
   honest about), and `applications-sent.md` (dedup log) — all three start empty and
   grow naturally as you use the skill.
4. Make sure [weasyprint](https://weasyprint.org/) is installed for PDF rendering
   (`pip install weasyprint` or `brew install weasyprint`).

Then just paste a job posting into Claude Code and ask for a tailored CV.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill definition — full process Claude follows. |
| `profile.md` | Your source-of-truth career facts. **Fill this in.** |
| `linkedin.md` | Optional richer wording reference. |
| `gaps.md` | Optional running list of your honest skill gaps. |
| `applications-sent.md` | Log of CVs generated / applications sent, for dedup. |
| `template.html` | The CV's HTML/CSS layout, built for ATS parsing. |

## Notes

- Everything the skill writes comes from what you put in `profile.md`. It will refuse
  to invent employers, metrics, or dates — if a posting wants something you don't have,
  it tells you instead of making it up.
- The skill is designed to keep your CV senior-framed and free of filler, and to keep
  the PDF's bullet markers ATS-parseable (a common weasyprint pitfall).

## License

MIT — use it, fork it, adapt it.
