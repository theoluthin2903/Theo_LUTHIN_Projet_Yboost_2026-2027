# Architecture simple

```text
Navigateur (React/Vite)
        | HTTP JSON
        v
API (Express + Prisma)
        |
        v
PostgreSQL
```

Le depot contient deux dossiers, mais une seule installation des dependances
a la racine. L'interface est un seul point d'entree React (`apps/web/src/App.tsx`).
L'API regroupe serveur, routes et logique dans
`apps/api/src/server.ts`; les acces a la base passent directement par Prisma.

Il n'y a pas de package partage, de couches controller/service/repository, ni
de state management supplementaire. Chaque application a un seul `tsconfig.json`.

Prisma est la source de verite du schema et des migrations. Les regles metier
restent cote API : rattachement des temps, minuteur unique, suppression
coherente de la hierarchie et calcul des totaux.

## Structure minimale

```text
package.json
.env
apps/
  api/
    tsconfig.json
    src/server.ts
    src/prisma/schema.prisma
  web/
    tsconfig.json
    src/App.tsx
    src/main.tsx
    src/styles.css
```

L'API expose actuellement `GET /api/health`. Les routes du gestionnaire seront
ajoutees au meme serveur au fur et a mesure de l'implementation. Les commandes
de lancement sont `npm run dev:web` et `npm run dev:api`.
