# Modele de donnees

## Hierarchie

```text
Client
  1-N Projet
    1-N Tache
      1-N Sous-tache
```

## Entites principales

### Client

- `id`
- `name`
- `createdAt`
- `updatedAt`

### Project

- `id`
- `clientId`
- `name`
- `createdAt`
- `updatedAt`

### Task

- `id`
- `projectId`
- `name`
- `createdAt`
- `updatedAt`

### Subtask

- `id`
- `taskId`
- `name`
- `createdAt`
- `updatedAt`

### TimeEntry

Une entree represente une duree saisie ou produite par le minuteur.

- `id`
- `taskId`
- `subtaskId`, facultatif
- `startedAt`
- `endedAt`
- `durationSeconds`
- `createdAt`
- `updatedAt`

Une entree est consideree valide si elle appartient soit a une tache, soit a une
sous-tache. Elle ne doit jamais etre directement rattachee a un client ou a un projet.

### Timer

- `id`
- `userId`, si plusieurs utilisateurs sont prevus
- `taskId`
- `subtaskId`, facultatif
- `status` : `running`, `paused`
- `startedAt`
- `pausedAt`, facultatif
- `accumulatedSeconds`
- `createdAt`
- `updatedAt`

Un seul minuteur peut etre `running` ou `paused` pour un utilisateur.

## Contraintes metier

- Suppression d'un client : refusee si des projets existent.
- Suppression d'un projet : refusee si des taches existent.
- Suppression d'une tache : refusee si des sous-taches ou entrees existent.
- Suppression d'une sous-tache : refusee si des entrees existent.
- Tout changement de parent concerne egalement les entrees deja rattachees.
- Les durees sont stockees en secondes pour eviter les problemes d'arrondi.
- Les totaux sont regroupes par jour, tache, sous-tache, projet ou client.

