# Gestionnaire de temps sur projets

Application de suivi du temps organisee autour de `Client -> Projet -> Tache ->
Sous-tache`.

## Architecture

Deux dossiers, sans monorepo ni couches supplementaires :

- `apps/web` : interface React.
- `apps/api` : API Express, qui accede directement a PostgreSQL avec Prisma.

Chaque application garde son `tsconfig.json`. Les routes et leur logique restent
dans un seul fichier tant qu'elles sont courtes. Pas de package partage, de
controllers, services ou repositories.

## Demarrage

Installer toutes les dependances une seule fois depuis la racine :

```bash
npm install
```

Lancer l'interface et l'API dans deux terminaux :

```bash
npm run dev:web
npm run dev:api
```

Verifier l'interface et l'API :

```bash
npm run build
```

Copier `.env.example` vers `.env` a la racine. Le port de l'API est optionnel
(3000 par defaut); `DATABASE_URL` sera utilise quand les routes Prisma seront
branchees.

## Regles metier

- Une saisie est rattachee a une tache ou une sous-tache, jamais directement a
  un client ou un projet.
- Un seul minuteur actif est autorise par utilisateur.
- Les suppressions qui rendraient la hierarchie incoherente sont refusees.
- Les totaux sont calcules cote API.

Le modele complet est decrit dans [docs/data-model.md](docs/data-model.md).

