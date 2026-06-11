# openlegi-cse — Plugin Claude pour les élus du CSE

Conseil juridique **sourcé** en droit du travail français pour les élus du Comité Social et Économique, construit sur les outils MCP [openlegi](https://www.openlegi.fr) (accès officiel Legifrance).

La mission de la délégation du personnel au CSE est de présenter à l'employeur les réclamations individuelles et collectives des salariés et de faire appliquer les dispositions dont ils bénéficient (art. L2312-5 du Code du travail). Ce plugin outille cette mission : chaque réponse cite les textes **verbatim** avec leur lien Legifrance officiel, sans jamais répondre de mémoire.

## Ce que fait le skill

Déclenché sur toute question de droit du travail ou de droit social (congés, salaire, heures supplémentaires, arrêt maladie, licenciement, télétravail, convention collective, consultation du CSE…), il :

1. établit le socle légal dans le Code du travail (articles L + leurs décrets d'application R/D) ;
2. vérifie la convention collective de branche (fonds KALI), avec un fallback de récupération du texte des clauses directement sur Legifrance quand l'API ne les restitue pas ;
3. mobilise la jurisprudence de la Cour de cassation uniquement quand le texte est ambigu ;
4. répond de façon pédagogique avec une piste d'action CSE concrète (ordre du jour, références à citer à l'employeur).

## Garde-fous (non négociables)

- **Lien officiel systématique** : chaque article cité est accompagné du lien Legifrance `article_lc` retourné par l'outil — jamais d'URL reconstruite de mémoire.
- **Verbatim, pas de paraphrase** : le texte légal est cité entre guillemets à l'identique ; l'explication pédagogique est clairement séparée.
- **Troncatures signalées** : tout texte tronqué par l'API est annoncé comme tel, jamais complété de mémoire.
- Checklist de validation avant citation (renumérotations, faux positifs VIGUEUR, décalage de cache) issue de la [documentation openlegi](https://www.openlegi.fr/llms-full.txt).

## Prérequis

| Élément | Comment l'obtenir |
| --- | --- |
| Compte openlegi avec token actif | [auth.openlegi.fr](https://auth.openlegi.fr/users/dashboard/) |
| Claude Code, Claude Desktop ou Claude Cowork | [claude.com/download](https://claude.com/download) |

Le token est référencé via la variable d'environnement `OPENLEGI_TOKEN` (voir `.mcp.json`). **Ne jamais le coder en dur** : ce dépôt est public.

```bash
export OPENLEGI_TOKEN="votre_token"
```

## Installation

Depuis Claude Code :

```
/plugin marketplace add moust/openlegi-cse
/plugin install openlegi-cse@openlegi-cse
```

Ou en clonant le dépôt et en pointant Claude Code vers le répertoire local.

Sur claude.ai (web), la couche plugin n'existe pas : connectez le MCP openlegi comme connecteur individuel et installez le skill seul (dossier `skills/openlegi-cse/`, packagé en `.skill`).

## Configuration

Complétez `CLAUDE.md` (profil de pratique) avec le contexte de votre entreprise : effectif, IDCC de la convention collective, accords d'entreprise en vigueur. Ce fichier est lu avant chaque exécution et survit aux mises à jour du plugin.

## Exemples d'usage

- « Une salariée n'a pas eu ses jours de fractionnement, on est sous Syntec (IDCC 1486), elle y a droit ? »
- « Un collègue en arrêt maladie depuis 3 semaines ne touche que la sécu, c'est légal ? »
- « La direction veut supprimer le télétravail du jour au lendemain — le CSE doit-il être consulté ? Les salariés peuvent-ils refuser ? »

## Structure

```
openlegi-cse/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── CLAUDE.md                 # profil de pratique (à compléter)
├── .mcp.json                 # connecteur MCP openlegi (token via env)
├── skills/
│   └── openlegi-cse/
│       ├── SKILL.md
│       └── references/
│           ├── strategies-recherche.md   # stratégies par outil, erreurs API connues
│           ├── hierarchie-normes.md      # loi / branche / accord d'entreprise (L2253-1 à -3)
│           └── risques-citation.md       # 6 risques documentés + mitigations
└── README.md
```

## Avertissement

Les réponses produites sont une **information juridique documentée**, pas un avis juridique ni un conseil d'avocat. Pour tout usage à enjeu (contentieux, réclamation formelle), vérifier le texte sur [legifrance.gouv.fr](https://www.legifrance.gouv.fr) via les liens fournis, et consulter l'inspection du travail, un défenseur syndical ou un avocat en droit social. openlegi est une interface d'accès à Legifrance, pas la source officielle.

## Licence

MIT — voir [LICENSE](LICENSE).
