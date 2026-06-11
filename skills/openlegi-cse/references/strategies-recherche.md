# Stratégies de recherche openlegi — détail par outil

À lire quand une recherche échoue ou avant une recherche complexe.

## rechercher_code (codes consolidés)

| Situation | Stratégie |
|---|---|
| Article précis | `champ="NUM_ARTICLE"`, préfixe exact (`L3141-3`, pas `3141-3`) |
| Notion juridique | 2-4 mots-clés, `champ="ALL"` (défaut) |
| Trop de bruit | `type_recherche="EXACTE"` sur l'expression consacrée |
| Zéro résultat | Retirer des mots ; essayer `champ="TABLE"` pour naviguer le plan |
| Explorer une section | `champ="TABLE"` avec l'intitulé de la section |

- `code_name` exact et sensible à la casse : « Code du travail », « Code de la sécurité sociale ». En cas de doute : `lister_codes_juridiques`.
- Renumérotations : un article cité par un salarié peut être abrogé/renuméroté. Si la recherche par numéro échoue, chercher la notion par mots-clés et signaler la possible renumérotation.

## rechercher_conventions_collectives (KALI)

- IDCC exact : `champ="IDCC"`, search = numéro seul (ex. `"1486"`).
- Le fonds contient conventions nationales/régionales et accords **de branche** — jamais les accords d'entreprise.
- `sort` valide : `PERTINENCE`, `MODIFICATION_DATE_DESC`, `SIGNATURE_DATE_DESC`, `SIGNATURE_DATE_ASC`. **`DATE_DESC`/`DATE_ASC` provoquent une erreur sur KALI.**
- `panorama=True` d'abord pour repérer le bon texte (titre, état juridique, convention parente), puis recherche ciblée. Le mode panorama ne donne pas le texte intégral : toute citation issue d'un panorama est par définition tronquée — refaire une recherche ciblée avant de citer.
- **Limite constatée en pratique** : même hors panorama, les résultats KALI fournissent métadonnées + extraits du plan (titres `##`), pas le texte des clauses. Stratégies tentées sans succès : `champ="ARTICLE"` (renvoie d'autres conventions), mots-clés combinés branche+thème (mêmes extraits de plan). Conclusion opérationnelle : appliquer le fallback navigateur décrit dans SKILL.md (Legifrance via le lien KALICONT de la sortie d'outil → site de branche étiqueté non officiel → demander la clause à l'utilisateur).

### Fallback navigateur — notes pratiques

- N'ouvrir que des URL **copiées des sorties d'outils** (KALICONT, article_lc) ou données par l'utilisateur.
- Procédure validée pour extraire une clause de convention sur Legifrance :
  1. Ouvrir le lien KALICONT (`open_url`). La page affiche le sommaire complet (titres et numéros d'articles, ex. « Titre 5 Congés, articles 5.1 à 5.9 ») mais les textes sont repliés.
  2. Récupérer les liens des articles du titre pertinent via `execute_javascript` : `[...document.querySelectorAll('a')].filter(a => /^Article 5\./.test(a.textContent.trim())).map(a => ({t: a.textContent.trim(), h: a.href}))` — les liens sont de la forme `…/conv_coll/id/KALIARTI…`.
  3. Récupérer le texte des articles candidats par `fetch` same-origin dans la page, puis parser. ⚠️ L'outil JavaScript n'attend pas les promesses : lancer l'async en stockant le résultat dans `window.__out`, terminer l'expression par une valeur synchrone (`'launched'`), puis relire `window.__out` dans un second appel.
  4. **Vérifier la version** : la page d'un article KALI contient plusieurs versions ; la première peut être marquée « (non en vigueur) Remplacé ». Ne citer que la version en vigueur, et signaler le statut si un doute subsiste.
  5. Citer avec l'URL exacte de la page et la date de consultation.
- Pannes connues : « Claude in Chrome is not connected » (extension à reconnecter) ; Control Chrome dont `open_url`/`list_tabs` marchent mais `get_page_content`/`execute_javascript` renvoient « Chrome is not running » (sur macOS, activer Affichage → Développeur → Autoriser le JavaScript des événements Apple). Si l'extraction échoue, le dire et passer à l'étape suivante du fallback — ne pas combler avec sa mémoire.
- Les sites de branche (syntec.fr…) publient parfois des versions consolidées commodes mais non opposables : toute citation issue d'un tel site doit être étiquetée « source non officielle » et recoupée avec Legifrance dès que possible.
- Vérifier l'**état juridique** dans les métadonnées (VIGUEUR, VIGUEUR_ETEN, ABROGE…) : un texte non étendu ne s'impose qu'aux adhérents des organisations signataires.

## rechercher_jurisprudence_judiciaire (JURI)

- Peu de mots (2-3) : le défaut `TOUS_LES_MOTS_DANS_UN_CHAMP` fait du ET logique — trop de mots = zéro résultat.
- Droit du travail : filtrer `juridiction_judiciaire=["Cour de cassation"]` (chambre sociale en pratique) ; pour des faits proches d'un cas concret, ouvrir aux `["Juridictions d'appel"]`.
- `publication_bulletin=['T']` : un seul terme de recherche, sinon erreur 500. Retirer le filtre en cas d'erreur.
- Numéro de pourvoi : `champ="NUM_AFFAIRE"`.
- Workflow en deux temps : recherche (souvent `panorama=True`) → `get_decision_judiciaire("JURITEXT...")` pour le texte intégral avant toute citation.

## rechercher_dans_texte_legal (LODA)

- Lois et décrets consolidés. `text_id` au format AAAA-NUMERO (ex. `"78-17"`).
- Article précis d'une loi : `rechercher_dans_texte_legal("7", text_id="78-17", champ="NUM_ARTICLE")`.

## recherche_journal_officiel (JORF)

- Pour les textes très récents (décrets d'application, revalorisations SMIC…).
- `champ` fiables : ALL, TITLE, NOR, NUM, NUM_ARTICLE, ARTICLE, VISA, NOTICE, SIGNATURE. **NOTA, TRAVAUX_PREP, VISA_NOTICE → erreur 500.**
- Filtres utiles : `date_publication=["AAAA-MM-JJ","AAAA-MM-JJ"]`, `text_types=["DECRET"]`, tri `PUBLI_DATE_DESC`.
- Attention : un texte au JORF n'est pas consolidé — vérifier ensuite la version consolidée dans le code ou LODA.

## Lecture des sorties et troncatures

Les sorties suivent le format : header `RÉSULTATS <FONDS> - Page X/Y (N résultat(s) au total)`, résultats avec métadonnées + lien Legifrance, footer de pagination.

Indices de troncature à signaler obligatoirement :
- `Page X/Y` avec Y > X → résultats partiels (proposer la page suivante) ;
- mode panorama → métadonnées sans texte intégral ;
- texte coupé en fin de résultat ou marqueur `[...]` ;
- bascule automatique en panorama (JURI) quand les décisions sont volumineuses.

## Pannes et résultats insatisfaisants

Après 2-3 stratégies infructueuses : le dire à l'utilisateur, ne pas répondre de mémoire. Si l'outil paraît défaillant (erreurs 500 répétées, résultats incohérents), proposer d'envoyer un signalement via `creer_ticket`.
