# Cocconut Flix

Les films d'animation de Tonio Cocco, épisode par épisode : https://tonio-cc19.github.io/Cocconut-Flix/

- `catalogue.json` : les séries et les épisodes
- `video/`, `img/`, `av/` : vidéos, images et avatars
- `config.js`, `cloud.js`, `firestore.rules` : comptes (Firebase, offre gratuite)

© Tonio Cocco, tous droits réservés sur les films, les images et les personnages.

## Où ranger les vidéos

GitHub Pages limite chaque site à environ 1 Go.

- Films et épisodes en qualité d'origine (dossiers HLS) : dépôt `cocconut-videos`, adresse complète dans le champ `hls` du catalogue (`https://tonio-cc19.github.io/cocconut-videos/DOSSIER/index.m3u8`). Quand il sera plein, créer `cocconut-videos-2` : le lecteur l'accepte déjà.
- Ici, dans `video/` : versions légères de secours (champ `video`), bandes-annonces, couvertures animées et sous-titres. Un film déposé ici fonctionne aussi, tant qu'il reste de la place.

Musique de la bande-annonce de « Pim & Bako » : vrais instruments échantillonnés, piano `@audio-samples/piano` (licence MIT) et cordes VSCO 2 Community Edition (CC0).
