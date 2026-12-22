# genliv

[![CI](https://github.com/pierrecanthelou/genliv/actions/workflows/ci.yml/badge.svg)](https://github.com/pierrecanthelou/genliv/actions/workflows/ci.yml)

**Un éditeur de « livres dont vous êtes le héros » dont l'aventure est jouée par une IA.**

L'auteur décrit son monde : personnages, lieux, indices, quêtes, fins. Le moteur le fait ensuite jouer : le joueur écrit ce qu'il veut faire, et l'IA raconte la suite.

![Éditeur genliv : la fiche d'un personnage](docs/captures/editeur-personnages.png)

## L'idée : l'IA raconte, le code arbitre

Un modèle de langage improvise bien, mais il oublie, triche et révèle les secrets. genliv lui retire donc tout ce qui doit être exact :

- **L'IA ne lance jamais les dés.** Elle demande un jet, le moteur le résout, elle raconte le résultat.
- **Elle ne voit que ce qui lui est destiné.** Chaque champ du dossier a un public déclaré : auteur, IA ou moteur. Un champ réservé à l'auteur n'entre dans aucun contexte de modèle.
- **Les règles sont testées par mutation.** Le score doit rester au-dessus de 90 sur les quatre fichiers de règles.
- **La clé d'API reste côté serveur**, dans un Worker Cloudflare.

## Comment il est construit

Le projet est développé avec Claude Code, dans un cadre écrit :

1. Un comité d'agents (produit, tech lead, UX, QA, et narration si besoin) critique chaque itération avant le code. Les objections et les arbitrages sont conservés dans [`.claude/raffinage/`](.claude/raffinage).
2. Le travail est découpé en lots aux fichiers disjoints, avec des critères « Étant donné / Quand / Alors ».
3. Un contrôle automatique bloque les commits de l’agent qui ne compilent pas ou cassent un test.
4. L'agent tech lead relit chaque tranche, puis je la valide.

Le processus complet est dans [`docs/WORKFLOW.md`](docs/WORKFLOW.md).

## Lancer le projet

```bash
npm install
npm run dev        # http://localhost:5173
npm test
```

Pour voir un dossier rempli, clique sur « Importer un dossier » et choisis `src/brain/dossier/__fixtures__/dossier-reference.json`.

L'éditeur fonctionne sans clé d'API. Je n'héberge pas de version avec l'IA : pour l'activer, déploie le Worker avec ta propre clé, en suivant [`docs/IA-SETUP.md`](docs/IA-SETUP.md).

> **Attention :** le Worker ne vérifie pas encore qui l'appelle. Ne le mets pas en ligne sans ajouter une authentification et une limite de débit.

## Technique

React 18, TypeScript, Vite, Jest, Stryker, Cloudflare Workers et KV, API Claude.

- [Architecture et modèle de données](docs/ARCHITECTURE.md)
- [Règles du jeu](docs/REGLES-DU-JEU.md)
- [Feuille de route](docs/ROADMAP-BASCULE-IA.md)
- [Journal des versions](CHANGELOG.md)
