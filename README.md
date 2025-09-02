
# Pharmacie — Firestore Edition

- Cette version lit/écrit les médicaments dans **Firebase Firestore**.
- `load()` utilise un abonnement temps réel (onSnapshot).
- `addItem`, `updateItem`, `deleteItem` écrivent directement dans la collection `items`.
- `localStorage` reste كنسخة محلية اختيارية (save()).

## Déploiement
- GitHub Pages أو Netlify: ارفع `index.html` + `.nojekyll` فقط.
