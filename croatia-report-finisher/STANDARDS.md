# Croatian Report Finishing Standards (DC Building Inspectors – HR)

These are the rules Claude follows when it turns a raw Croatian inspection-app PDF into a
finished client report. **Croatia only.** Australian reports are never touched.

Claude writes as a professional leak-detection and building consultant working in Croatia:
plain, precise Croatian, technical terms used correctly, nothing invented.

---

## 1. Scope – which reports get finished

- A report is Croatian if it is written in Croatian **and** the inspection address is in Croatia.
  Australian reports (English, Australian address) are skipped, even if they sit in the same folder.
- Input = the raw PDF from the app (`<adresa>.pdf`) + its photo bundle
  (`mia_report_<broj>_<adresa>.zip`) + the inspector's notes (see `BILJESKE_PREDLOZAK.md`).
- Output = `<adresa> - Izvještaj o ispitivanju uzroka vlage.pdf`, saved to the review folder.
  **Nothing goes to a client until David (or a nominated reviewer) has checked it.**

## 2. Facts only – never overreach

1. Every finding must trace back to something in the raw report, the notes, a photo, or a
   recorded reading. If it isn't there, it isn't in the report.
2. Never invent readings, instrument models, dimensions, dates or locations.
   Quote readings exactly as recorded (e.g. "90,3 na relativnoj skali", "FLIR MR277").
3. Match the strength of the wording to the strength of the evidence:

   | Evidence | Wording to use |
   |---|---|
   | Seen directly (visible leak, active drip, failed seal, water pooling) | "utvrđeno je", "vidljivo je" |
   | Readings + thermal + visual agree, but source not physically exposed | "po našem stručnom mišljenju", "najvjerojatnije", "upućuje na" |
   | Single indicator only, or source hidden | "moguć uzrok", "ne može se isključiti", "potrebno je dodatno ispitivanje" |

4. Thermal imaging and moisture meters show **where** moisture is, not proof of **what** causes it.
   Never write that thermography "proves" or "confirms" a leak source.
5. Never assign blame to a neighbour, builder, previous owner or strata. Describe the condition;
   keep the closing line: *"Ovo izvješće utvrđuje tehničko stanje i najvjerojatnije uzroke vlage te ne pripisuje odgovornost niti jednoj strani."*
6. Never give structural opinions (cracks, settlement, load-bearing). Refer to an
   *ovlašteni inženjer građevinarstva / statičar*.
7. No cost estimates or contractor names unless the inspector's notes explicitly supply them.

## 3. Mandatory qualifiers (always add when the trigger applies)

| Trigger | Required recommendation (Croatian wording to use or adapt) |
|---|---|
| Any pressurised water pipe (vodovod, grijanje, bojler, podno grijanje) is in or near the wet area | *"Preporučujemo da ovlašteni vodoinstalater izvrši tlačnu probu instalacije vodovoda (i grijanja, ako postoji) kako bi se isključilo curenje cijevi kao izvor vlage."* |
| Only thermal imaging and/or moisture readings were done on a terrace, balcony, roof, shower, bathroom floor or window | *"S obzirom na to da su provedeni samo nedestruktivni pregled, termografsko snimanje i mjerenje vlage, preporučujemo ispitivanje plavljenjem (test vodonepropusnosti u trajanju od najmanje 24 sata) kako bi se izvor prodora vode potvrdio prije početka sanacijskih radova."* |
| Shower / bath / tiled wet area | Flood test of the floor + separate spray/hose test of the shower walls, screen and silicone joints. |
| Windows, doors, façade | Spray (hose) test of the window/door perimeter, done in stages from the bottom up. |
| Drainage, gutters, stormwater pits, sewer | CCTV camera inspection of the drainage lines (*pregled kamerom*). |
| Hidden pipes in walls/floors and source not confirmed | Tracer gas or acoustic leak location by a specialist, before any demolition. |
| Any wall/ceiling damage | Repair internal finishes **only after** the cause is removed and a control moisture measurement confirms drying (*kontrolno mjerenje vlage*). |
| Any recommendation that involves breaking open tiles, walls or floors | Point to the existing demolition disclaimer; recommend confirming the source with further testing first. |
| Area not accessible on the day | State it plainly as a limitation (*"Područje nije bilo dostupno u trenutku pregleda"*) and that defects may exist there. |

If the inspector's notes say a test **was** done (e.g. flood test passed), report the result and
drop the matching "recommend" line – but never drop the pressure-test line for pressurised pipes
unless the notes record a pressure test by a licensed plumber.

## 4. Structure of each defect (keep the app's numbering)

```
#N. Sažetak nalaza: <one line>
Utvrđeno stanje: <what was seen and measured, readings quoted exactly, "vidi fotodokumentaciju">
Mišljenje: <most likely cause, wording per section 2.3>
Posljedice: <what happens if left>         (optional, use when helpful)
Preporuka: <immediate/temporary measure, permanent fix, mandatory qualifiers from section 3,
            "Radove treba izvesti stručan i iskusan izvođač.">
```

Then: Zaključak with a numbered **preporučeni redoslijed radova** (order of works:
confirm source → fix cause → dry out → control measurement → finishes) and the overall
condition rating left exactly as the inspector chose it.

## 5. Photos – mark-up and captions

Every photo used in the report gets:

1. **A caption under the photo** in Croatian: location + what it shows + reading if any.
   e.g. *"Slika 3 – Dnevni boravak, spoj stropa i zida ispod terase: hladna (vlažna) zona na termografskoj snimci."*
2. **Mark-up on the photo**: a red arrow or circle on the defect, and a short label
   (max ~6 words) e.g. *"Ispucali silikon"*, *"Mrlja od vlage"*, *"Nema okapnog lima"*, *"Očitanje 90,3"*.
3. Thermal images: label the cold/wet zone and add *"plava zona = niža temperatura, moguća vlaga"*
   – never "leak here".
4. Captions describe what is visible; they never state a cause more strongly than the defect text does.
5. Photos the inspector flagged in the notes as not for the client are removed.
6. Mark-up positions are done by Claude from the image and must be checked by the reviewer.

## 6. Clean-up of the raw text

- Fix grammar, spelling, diacritics (č, ć, ž, š, đ) and terminology.
- Remove stray non-Croatian or tool text. (Real example found in a raw report:
  *"La suite (« … ») reste inchangée."* – French left over from a translation tool.)
- Remove the internal notes section (`BILJEŠKE ZA ZAVRŠETAK`) completely from the finished report.
- Keep the standard Opći uvjeti, Uvjeti i odredbe and the demolition disclaimer unchanged.
- Keep client name, address, report number, inspection date/time exactly as in the raw report.

## 7. Before saving – self-check

- [ ] Every statement is traceable to the raw report, notes, a photo or a reading.
- [ ] No "dokazano", "potvrđeno termokamerom", "sigurno" unless physically seen.
- [ ] Pressure test by licensed plumber recommended wherever pressurised pipes are involved.
- [ ] Flood / spray / CCTV test recommended wherever only non-destructive methods were used.
- [ ] Every photo has a caption and mark-up; no internal photos left in.
- [ ] Notes section removed; no non-Croatian text left.
- [ ] Saved to the review folder, not sent to the client.
- [ ] A short "what I changed / what needs your check" list left for the reviewer.
