## 🤖 Crédits

Code généré avec l'assistance de **Claude-Fable** (Anthropic), modèle d'IA
conversationnelle, à partir d'un cahier des charges pédagogique.

# ☢️ Simulation pédagogique — Hiroshima, 6 août 1945

Simulation 3D interactive et schématique de l'explosion de la bombe atomique
« Little Boy » (~15 kt) au-dessus d'Hiroshima, conçue à des fins **pédagogiques**
(cours d'histoire, physique, éducation à la paix).

![HTML](https://img.shields.io/badge/HTML5-standalone-orange)
![Three.js](https://img.shields.io/badge/Three.js-r128-blue)
![License](https://img.shields.io/badge/licence-MIT-green)

## 🎯 Objectif

Permettre aux élèves de **visualiser les phases physiques** d'une explosion
nucléaire aérienne et d'en comprendre l'échelle et la chronologie :

1. ⚡ Éclair thermique aveuglant (t = 0)
2. 🔥 Boule de feu (plusieurs millions de °C)
3. 💨 Propagation de l'onde de choc qui rase la ville
4. ☁️ Formation et montée du champignon atomique

## ✨ Fonctionnalités

- **Timeline navigable** : avancez ou reculez librement dans le temps (0 → 60 s).
  La simulation est entièrement **déterministe** : chaque instant est une fonction
  pure du temps `t`, ce qui permet de figer et commenter un moment précis en classe.
- **Caméra orbitale libre** : rotation à la souris, zoom à la molette
  (pincement sur mobile) pour observer le champignon sous tous les angles.
- **Vitesse réglable** : ×0,5 / ×1 / ×2 / ×4.
- **Ville détaillée et procédurale** : quadrillage de rues, avenues, rivière avec
  ponts (clin d'œil aux bras de la rivière Ōta), parcs, quartier d'affaires.
- **Physique schématisée mais documentée** : altitude de détonation (~580 m),
  vaporisation au point zéro, effondrement des bâtiments à l'arrivée de l'onde,
  champignon modélisé comme un anneau tourbillonnaire (vortex torique) avec
  refroidissement progressif (orange incandescent → gris-brun).
- **Zéro dépendance locale** : un seul fichier HTML autonome (Three.js chargé via CDN).

## 🚀 Utilisation

Aucune installation requise :

1. Téléchargez `index.html`
2. Ouvrez-le dans un navigateur moderne (Chrome, Firefox, Edge, Safari)

Ou servez-le localement :

```bash
python -m http.server 8000
# puis ouvrir http://localhost:8000
```

## 🎮 Contrôles

| Action | Commande |
|---|---|
| Tourner la caméra | Glisser à la souris / au doigt |
| Zoomer / dézoomer | Molette / pincement |
| Lecture / pause | Bouton ▶ / ⏸ |
| Naviguer dans le temps | Curseur de la timeline |
| Vitesse de lecture | Menu ×0,5 à ×4 |

## ⚠️ Avertissement pédagogique

Cette simulation est **volontairement schématique** : les échelles, durées et
effets sont simplifiés à des fins d'illustration et ne constituent pas un modèle
physique exact. Elle est destinée à un usage éducatif, dans le respect de la
mémoire des victimes d'Hiroshima et de Nagasaki.

## 🛠️ Technologies

- [Three.js r128](https://threejs.org/) — rendu 3D WebGL
- HTML / CSS / JavaScript vanilla — aucun build, aucun framework

## 📄 Licence

MIT — libre d'utilisation, de modification et de partage, notamment en milieu scolaire.
```

N'hésitez pas si vous voulez que j'ajoute une section captures d'écran, une démo GitHub Pages, ou un guide d'exploitation en classe (questions à poser aux élèves, moments clés à mettre en pause).
