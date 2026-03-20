# Gantt — Algorithmes d'ordonnancement NSI

Diagrammes de Gantt interactifs pour l'exercice 4 — Terminale NSI.

## Contenu

| Fichier | Algorithme |
|---------|-----------|
| `gantt_fcfs.html` | FCFS — First Come First Served |
| `gantt_sjf.html`  | SJF — Shortest Job First |
| `gantt_srt.html`  | SRT — Shortest Remaining Time |
| `gantt_rr.html`   | RR — Round-Robin (quantum = 2) |
| `gantt_prio.html` | Priorités statiques |
| `index.html`      | Page d'accueil |

## Données de l'exercice

| Processus | Arrivée | Durée | Priorité |
|-----------|---------|-------|----------|
| P1 | 0 | 3 | 3 |
| P2 | 1 | 6 | 2 |
| P3 | 3 | 4 | 0 |
| P4 | 6 | 5 | 1 |
| P5 | 8 | 2 | 4 |

Convention priorités : 0 = priorité la plus haute.

## Déploiement GitHub Pages

1. Créer un repo GitHub (public)
2. Uploader tous les fichiers à la racine
3. Settings → Pages → Source : `main` / `root`
4. URL : `https://<username>.github.io/<repo>/`

## Intégration Capytale (cellule Markdown)

```html
<iframe src="https://<username>.github.io/<repo>/gantt_fcfs.html"
        width="100%" height="220" style="border:none;"></iframe>
```
