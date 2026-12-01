# HKU benchmark and DTU today

Checked 01/12/2026. Figures are as listed that day; re-check before use.

## HKU CEDARS Housing Guides 2026/27

`cedars.hku.hk/hku-housing-guides` frames a static GitHub Pages site (`hku-cedhouse.github.io/hku-housing-guides/`): residence data in one JS data file, page logic in one script. Three guides (university residences, private student living referral scheme, private rental), each with a sticky numbered section menu.

Patterns worth adopting:

1. "Start where you are" quick answers by situation (have an offer / still applying / looking off-campus), each deep-linking to a section.
2. Residence finder over 21 residences with filters (type, gender, level, room type, meal plan) and a detail modal (who lives there, rooms, address, cluster, commute).
3. Map of 9 location clusters with colour-coded commute bands.
4. Side-by-side comparisons (halls vs colleges; living-focused vs community-focused).
5. Admission journey as a branching flow, ending in fallback options.
6. Move-in checklist: 16 items in 4 phases, progress in localStorage ("0 of 16 done").
7. Renting process stepper (7 stages, per-step warnings).
8. Upfront cost estimator from a rent slider (deposit + agency fee + first month + setup).
9. Indicative rent by neighbourhood with commute times.
10. Scam table: pattern → what to do.
11. Site search on "/"; QR codes from the printed booklet become deep links; clear disclaimers.

No videos or virtual tours.

## DTU today

- **dtu.dk:** the English URLs we tried for international and exchange students (`/english/education/international-students`, `/english/education/exchange-students`) did not resolve on 01/12/2026; DTU may use other paths. Housing is a short block in "Living in Denmark" (`/english/education/student-guide/living-in-denmark`): housing is "a challenge" and expensive; links to BDTU and Facebook groups; four lines on scams. No prices, deadlines or timeline. The CPR-needs-an-address rule is in another section. KKIK and PKS are not mentioned.
- **BDTU (Boligfonden DTU, bdtu.dk):** a separate non-profit foundation. Has a student-type chooser (MSc, exchange, BSc General Engineering, thesis, internship, summer school, non-DTU). Exchange: applications open 1 March (fall) / 1 October (spring), allocation from May / November, 4 fixed lease periods, no early termination, not guaranteed. `/accommodations/` has list and map views with "from" prices (about DKK 5,261–6,246/month for student options), but every card links to the same overview URL. FAQ of about 60 questions; says it can't show real-time vacancies or waiting-list positions. Pages need JavaScript to render.

## Gaps Turing Housing fills

Information split across organisations; hard-to-find entry points; no comparison, filters, commute or cost estimate; nothing on the private market around Lyngby or a no-offer fallback; the contract → CPR → MitID → bank chain not connected; inconsistent residence names; no situation-based entry points or checklist.

Not checked yet: DTU's Danish pages, DTU Inside (login), KKIK and PKS sites directly.
