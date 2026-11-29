# Croatian Report Finisher

Turns raw Croatian inspection-app PDFs in Google Drive into finished, client-ready
moisture/leak-detection reports. **Croatia only** – Australian reports are ignored.

## How reports flow today (found in Drive, Nov 2026)

- The app saves two files per job into the root of David's My Drive:
  - `<adresa>.pdf` – raw report (text + photos)
  - `mia_report_<broj>_<adresa>.zip` – photo bundle
- Finished reports have been saved alongside as
  `<adresa> - Izvještaj o ispitivanju uzroka vlage.pdf`.
- Australian and Croatian reports land in the same place.

## Where inspectors' notes go

**Primary – inside the report itself (recommended).**
Add a final section `BILJEŠKE ZA ZAVRŠETAK – INTERNO` to the HR template in the app
(content: `BILJESKE_PREDLOZAK.md`). The inspector fills it in on site, saves the PDF as usual,
and the notes go to Drive along with the report. Nothing extra to send, nothing to match up,
and no Claude account needed. Claude removes the section from the finished report.

**Backup – for notes added after the PDF is saved.**
Use a shared Drive folder `HR – Bilješke za Claude`. Drop in a Google Doc, voice memo or photo
named with the same address as the report (e.g. `Bobarski Put 1a, Zagreb – bilješke`).
A Google Form linked to that folder/sheet works well on a phone too.

Subcontractors **do not need Claude access**. They write notes into Drive; Claude picks them up.
This avoids paying for extra Claude seats and keeps client files inside your Drive.

## Finishing standard

See `STANDARDS.md`. In short: facts only, wording matched to the evidence, mandatory
qualifiers (licensed-plumber pressure test for pressurised pipes; flood/spray/CCTV testing
where only thermal + moisture readings were done), every photo captioned and marked up,
internal notes stripped, and nothing sent to the client without review.

## Automation (proposed, not yet switched on)

A scheduled cloud task (every few hours) would:

1. Find new Croatian `<adresa>.pdf` + matching `mia_report_*.zip` in Drive with no finished version.
2. Read the in-report notes and any matching file in `HR – Bilješke za Claude`.
3. Rewrite the text per `STANDARDS.md`, mark up and caption the photos, rebuild the PDF.
4. Save `<adresa> - Izvještaj o ispitivanju uzroka vlage.pdf` to `HR – Za pregled` plus a short
   "changes / please check" note.
5. Skip any job with no notes and list it in a daily log instead of guessing.

Reviewer checks → moves the report to the client-ready folder → sends.
