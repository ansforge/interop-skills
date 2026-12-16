# Maintenance of the `fhir-france-implementer-en` skill

Content for **maintainers** (periodic review), deliberately kept out of `SKILL.md` so it is not loaded on every user question.

## Refresh checklist

To run during a periodic review of this skill — not on every user question, which would defeat the purpose of the skill (answering quickly without systematic web research):

- [ ] Compare <https://interop.esante.gouv.fr/ig/fhir/> (or the machine-readable feed <https://interop.esante.gouv.fr/ig/fhir/package-feed.xml>) against `references/catalogue-igs.md`
- [ ] Check the latest tag of `Interop-Sante/hl7.fhir.fr.core`
- [ ] Check whether the EHDS has changed its position on the FHIR version to use (currently R4) — this is the signal that matters, not standalone monitoring of an ANS R6 consultation
- [ ] Check the NOS version number
- [ ] Check whether a French FHIR IG has since been created for the "hospital discharge letter" or "medical imaging report" (2 of the 6 EHDS documents, not yet created as of the last update) — verify precisely for the targeted use case (e.g. the EHDS use case), as a similarly named IG may already exist without covering this particular scope
- [ ] Revisit the "Known areas of uncertainty" section below and try to resolve each point
- [ ] Update the date at the top of `SKILL.md` once the check is done, even if nothing changed — this tells a future reader the content remains reliable

## Known areas of uncertainty (to verify, not established facts)

This list is for whoever updates this skill (periodic review), not for every single use: to answer a FHIR question, you can rely on this skill's content as-is, but flag these specific points as unconfirmed if the question touches them directly.

No major factual uncertainty is known as of the last update (previously open points — the R4/R5 decision, the VSM trajectory, the oncology IG, the EHDS documents — have been resolved and sourced). There remain **routine** verification TODOs (not factual doubts) in each reference file — e.g. native-FHIR-vs-CDA status of `interop-ig-document-cr-bio` (`catalogue-igs.md`), the exact NOS version number (`terminologies.md`): to recheck during the periodic review, see the checklist above. If you identify a genuine factual uncertainty while answering a question, add it here rather than leaving it undocumented.

## How to update this skill

Follow the refresh checklist above. Even if nothing has changed, update the date at the top of `SKILL.md`: this tells a future reader (human or agent) that the content was recently verified and remains reliable as-is.

Remember to mirror any content change in the synchronized French twin, `fhir-france-implementer/SKILL.md` (and conversely, bring over any change made there).

