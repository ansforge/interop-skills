# Maintenance du skill `fhir-france-implementer`

Contenu à l'usage des **mainteneurs** (revue périodique), volontairement sorti de `SKILL.md` pour ne pas être chargé à chaque question d'un utilisateur.

## Checklist de rafraîchissement

À exécuter lors d'une revue périodique de ce skill — pas à chaque question posée par un utilisateur, ce qui annulerait l'intérêt du skill (répondre vite sans recherche web systématique) :

- [ ] Comparer <https://interop.esante.gouv.fr/ig/fhir/> (ou le flux machine-lisible <https://interop.esante.gouv.fr/ig/fhir/package-feed.xml>) à `references/catalogue-igs.md`
- [ ] Vérifier le dernier tag de `Interop-Sante/hl7.fhir.fr.core`
- [ ] Vérifier si l'EHDS a changé sa position sur la version FHIR à utiliser (R4 actuellement) — c'est le signal qui prime, pas une veille isolée sur une concertation R6 de l'ANS
- [ ] Vérifier le numéro de version NOS
- [ ] Vérifier si un IG FHIR français a depuis été créé pour la "lettre de sortie d'hospitalisation" ou le "compte-rendu d'imagerie médicale" (2 des 6 documents EHDS, pas encore créés à la date de MAJ) — en vérifiant précisément pour le cas d'usage visé (ex. le cas d'usage EHDS), un IG au nom similaire pouvant déjà exister sans couvrir ce périmètre
- [ ] Revisiter la section "Zones d'incertitude" ci-dessous et tenter de lever chaque point
- [ ] Mettre à jour la date en tête de `SKILL.md` une fois la vérification faite, même si rien n'a changé — cela indique à un futur lecteur que le contenu reste fiable

## Zones d'incertitude connues (à vérifier, pas des faits établis)

Cette liste s'adresse à qui met à jour ce skill (revue périodique), pas à chaque utilisation ponctuelle : pour répondre à une question FHIR, tu peux t'appuyer sur le contenu de ce skill tel quel, mais signale ces points précis comme non confirmés si la question les touche directement.

Aucune incertitude factuelle majeure n'est connue à la date de MAJ (les points précédemment ouverts — décision R4/R5, trajectoire du VSM, IG cancérologie, documents EHDS — ont été levés et sourcés). Il reste des TODO de vérification **routinière** (pas des doutes factuels) dans chaque fichier de référence — ex. statut FHIR natif vs CDA de `interop-ig-document-cr-bio` (`catalogue-igs.md`), numéro de version NOS exact (`terminologies.md`) : à recontrôler lors de la revue périodique, voir la checklist ci-dessus. Si tu identifies une vraie incertitude factuelle en répondant à une question, ajoute-la ici plutôt que de la laisser non documentée.

## Comment mettre à jour ce skill

Suis la checklist de rafraîchissement ci-dessus. Même si aucune information n'a changé, mets à jour la date en tête de `SKILL.md` : cela indique à un futur lecteur (humain ou agent) que le contenu a été vérifié récemment et reste fiable tel quel.

