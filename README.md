# M&M Gaming

Le site des vidéos de jeu de Maël et Marin (La Compagnie M&M). Saison 1 : LEGO Fortnite.

En ligne : https://mmgaming.vercel.app

Site statique (HTML/CSS/JS), sans build. Chaque push sur `main` met le site à jour sur Vercel.

## Pages

- `#` : accueil, liste des épisodes
- `#ep-001` : la page d'un épisode (vidéo, description, chapitres cliquables)
- `#journal` : le journal du monde

## Ajouter un épisode

Dans `data/episodes.json`, une entrée par épisode :

```json
{
  "numero": 1,
  "jeu": "LEGO Fortnite",
  "titre": "Le titre qui raconte",
  "date": "2026-12-20",
  "joueurs": ["Maël", "Marin"],
  "duree": "18 min",
  "video": "videos/001.mp4",
  "miniature": "images/001.jpg",
  "accroche": "Une ou deux phrases.",
  "description": "Le texte de l'épisode.",
  "chapitres": [{ "temps": "00:00", "titre": "Intro" }],
  "publie": true
}
```

## Journal du monde

Dans `data/journal-lego-fortnite.json` : l'état actuel du monde en haut (`etat`, `objectifs`), puis une entrée par épisode dans `entrees` :

```json
{
  "numero": 1,
  "date": "2026-12-20",
  "resume": "2-3 phrases.",
  "constructions": [],
  "lieux": [],
  "objets": [],
  "prochaine_fois": []
}
```

## Vidéos

Vercel limite la taille des fichiers déployés : pour des vidéos lourdes, mieux vaut les héberger ailleurs (Supabase Storage par exemple) et mettre le lien dans `video`.
