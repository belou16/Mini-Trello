# Trellium — Mini Trello

Application web de gestion de tâches inspirée de Trello, construite avec **Alpine.js** et du **CSS pur** (aucun framework CSS).

## Fonctionnalités

- **3 colonnes** : À traiter → En cours → Traitée
- **Drag & Drop** pour réorganiser et déplacer les tâches entre colonnes
- **Ajout / Modification / Suppression** de tâches via modals
- **Recherche** en temps réel par titre ou description
- **Persistance** des données dans le `localStorage` (Alpine Persist)
- **Responsive** : desktop, tablette et mobile
- **Tutoriel intégré** au premier lancement

## Stack technique

| Élément | Technologie |
|---------|-------------|
| Framework JS | [Alpine.js 3](https://alpinejs.dev/) + Alpine Persist |
| Styles | CSS pur (imports modulaires) |
| Stockage | localStorage (navigateur) |
| Build | Aucun — ouvrir `index.html` directement |

## Structure du projet

```
├── index.html          # Page principale
├── app.js              # Store Alpine.js (logique métier)
├── app.css             # Point d'entrée CSS (imports)
├── css/
│   ├── pageDefault.css       # Reset & styles globaux
│   ├── Header.css            # En-tête
│   ├── Main.css              # Layout principal
│   ├── TodoDoingDone.css     # Colonnes des listes
│   ├── Tache.css             # Cartes de tâches
│   ├── RechercheColonne.css  # Barre de recherche
│   ├── Modal.css             # Modals (ajout/édition)
│   ├── ModalTuto.css         # Modal tutoriel
│   ├── CloakJS.css           # x-cloak Alpine
│   └── Responsive/
│       ├── Tablette.css      # ≤ 1024px
│       ├── PetiteTablette.css # ≤ 850px
│       └── Mobile.css        # ≤ 480px
├── picture/
│   └── Logo_Trellium.png
└── README.md
```

## Lancement

Ouvrir `index.html` dans un navigateur — aucune installation requise.

## Auteurs

**Armando DAPA** & **Titouan Conquéré de Monbrison**

---

© 2025 Trellium — Tous droits réservés.