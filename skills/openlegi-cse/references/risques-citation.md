# Risques de citation — documentation openlegi (llms-full.txt, mise à jour 30 mars 2026)

Six risques documentés par openlegi sur échantillon de tests, adaptés au contexte CSE. À lire avant de citer un texte dans une réponse à fort enjeu (réclamation formelle, désaccord avec l'employeur).

## 1. Numéro réaffecté après renumérotation

Certaines réformes réaffectent d'anciens numéros à de nouveaux articles ; l'outil retourne l'article **en vigueur** portant ce numéro, qui peut traiter d'un tout autre sujet. Codes concernés : Code du travail (recodification 2008 — les anciens numéros type L122-45 sont remplacés, ex. L122-45 → L1132-1), Code civil (2016, ex. 1382 → 1240), Code de commerce (ordonnances successives).
**Mitigation** : croiser le numéro retourné avec la section parente (chemin complet) et les premiers mots du texte. Si un salarié ou un document cite un ancien numéro, chercher la notion par mots-clés.

## 2. Références internes orphelines

Un article VIGUEUR peut renvoyer vers des articles abrogés (l'outil ne valide pas les renvois). Signal d'alerte : version faible (v1.0/v2.0) + date de vigueur ancienne (< 2010), surtout en partie R./D.
**Mitigation** : vérifier les renvois cités avant de s'appuyer dessus.

## 3. Troncature des textes longs

Signaux : texte finissant par `…`/`...` ; alinéas numérotés dont certains manquent ; article de version élevée (≥ 5.0) ou issu d'une loi de transposition (ex. L1132-1 et ses 25 critères de discrimination — très exposé en contexte CSE).
**Mitigation** : ouvrir le lien Legifrance (fallback navigateur) pour vérifier la complétude ; sinon signaler la troncature, ne jamais compléter.

## 4. Hallucination et paraphrase par le LLM

Le risque principal : compléter silencieusement un texte tronqué, restituer une version périmée, ou reformuler en modifiant la portée (ex. « à titre privé **ou** confidentiel » → « en privé » efface une alternative). Cas à risque élevé : articles renumérotés, réformes récentes, textes tronqués.
**Mitigation** : reproduire uniquement le contenu exact retourné par l'outil, signaler toute troncature sans la corriger. C'est le garde-fou n° 2 du SKILL.md.

## 5. Faux positif du statut VIGUEUR

VIGUEUR confirme seulement l'existence de l'article dans la base consolidée — ni complétude, ni validité des renvois, ni correspondance avec le texte historiquement recherché.
**Mitigation** : condition nécessaire, pas suffisante ; croiser section parente, version, date, absence de troncature.

## 6. Décalage de cache

Une modification législative très récente peut ne pas être reflétée.
**Mitigation** : pour les réformes récentes (ex. congés payés et maladie, loi 2024-364), proposer la vérification directe sur Legifrance.

## Hors périmètre des outils

- Droit européen (RGPD, directives…) : renvoyer vers EUR-Lex.
- Versions historiques / droit transitoire : onglet « Versions » de la fiche article sur Legifrance.
- Accords d'entreprise, contrats de travail, usages : demander les documents à l'utilisateur.
