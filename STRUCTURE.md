# Structure retenue — impact-succes-erp-case-study

Ce document explique la structure de dossier finale et **ce qui a changé** par rapport à la
proposition initiale, avec le raisonnement derrière chaque changement.

## Arborescence finale

```
impact-succes-erp-case-study/
│
├── README.md                        ← Le portfolio. Point d'entrée unique, se suffit à lui-même.
│
├── docs/                            ← Annexe technique optionnelle, pour qui veut creuser
│   ├── functional-analysis.md       ← Rôles, entités métier, règles de gestion
│   ├── architecture.md              ← Stack, topologie de déploiement, choix techniques détaillés
│   ├── database-design.md           ← Modèle de données, relations, schéma de validation
│   ├── security-and-access-model.md ← Authentification, isolation multi-tenant, ce qui est protégé
│   ├── challenges-and-decisions.md  ← Les arbitrages difficiles, en détail
│   ├── lessons-learned.md           ← Ce que le projet a changé dans ta façon de concevoir
│   └── roadmap.md                   ← Ce qui reste à faire / prochaines itérations
│
├── diagrams/
│   ├── system-architecture.png      ← Browser → React → REST API → Express → PostgreSQL → Deploy
│   ├── database-schema.png          ← ERD des entités principales
│   ├── deployment.png               ← Topologie de déploiement (frontend / backend / DB)
│   ├── multi-tenant-model.png       ← Comment owner / office / manager / seller s'articulent
│   └── invoice-engine-flow.png      ← Pipeline de génération de facture (le moteur maison)
│
├── screenshots/
│   ├── dashboard.png
│   ├── vente.png
│   ├── stock.png
│   ├── clients.png
│   ├── distributeurs.png
│   ├── facturation.png
│   ├── messagerie.png
│   └── abonnement.png
│
├── videos/
│   └── demo.mp4
│
├── assets/
│   ├── logo.png
│   ├── favicon.png
│   └── banner.png
│
├── LICENSE
└── .gitignore
```

## Ce qui a changé par rapport à la version initiale, et pourquoi

**1. `docs/overview.md` et `docs/business-problem.md` supprimés.**
Dans la proposition initiale, ces fichiers auraient fait doublon avec le README : le README
*est* déjà l'overview et le business problem, en mieux écrit, avec le contexte. Un recruteur qui
clique sur `docs/overview.md` après avoir lu le README ne doit jamais retomber sur le même texte.
Règle simple : **le README raconte l'histoire complète, `docs/` creuse un point précis pour qui
en a envie.** Rien dans `docs/` ne doit être un pré-requis pour comprendre le projet.

**2. `technical-stack.md` fusionné dans `architecture.md`.**
La stack technique séparée de l'architecture n'a pas de sens : la stack *est* une conséquence de
tes choix d'architecture (pourquoi Postgres et pas Mongo, pourquoi un moteur de rendu maison et
pas une lib tierce). Les séparer aurait forcé une répétition.

**3. Ajout de `security-and-access-model.md`.**
Absent de la proposition initiale, mais indispensable ici : ce projet a un vrai modèle
multi-tenant (owner → offices → managers → sellers) et une authentification JWT par cookie
httpOnly. C'est exactement le genre de détail qui distingue un projet "j'ai suivi un tuto" d'un
projet "j'ai pensé la sécurité dès le départ". Ça mérite sa propre page, pas une sous-section
noyée ailleurs.

**4. `invoice-engine-flow.png` ajouté aux diagrammes.**
Ton moteur de génération de documents (mise en page, rendu HTML puis PDF, calcul de métriques de
texte) est un morceau d'ingénierie en soi — pas une simple lib `pdfkit` appelée telle quelle.
Ça mérite un schéma dédié en plus du schéma d'architecture générale.

**5. `LICENSE` : à adapter — ce n'est pas une licence de code.**
Comme il n'y a aucun code dans ce dépôt, une licence type MIT (pensée pour du code
redistribuable) n'a pas de sens. Le fichier `LICENSE` fourni ici est une notice de propriété
intellectuelle simple pour le contenu écrit et visuel (texte, schémas, captures) : "tous droits
réservés, consultation libre, réutilisation non autorisée". Change-la si tu préfères une licence
Creative Commons (ex. CC BY-NC-ND, qui autorise la lecture/partage mais interdit la modification
et l'usage commercial).

**6. `.gitignore` minimal.**
Comme il n'y a pas de code source, il ne sert qu'à ignorer les fichiers système
(`.DS_Store`, exports temporaires de captures, etc.) — pas de `node_modules` à exclure ici.

## Le principe qui sous-tend toute cette structure

Chaque futur dépôt de ton organisation GitHub (`karzai-erp-case-study`, `delsa`,
`ai-dev-environment`...) peut suivre exactement ce même squelette. C'est ce qui fait qu'un
recruteur qui visite ton profil ne voit pas une collection de projets, mais **une méthode
répétée** : problème métier → analyse → architecture → décisions → compromis → résultats →
enseignements. Le README raconte cette histoire à chaque fois ; `docs/` est l'annexe pour qui
veut vérifier que tu sais aussi en parler avec précision technique.
