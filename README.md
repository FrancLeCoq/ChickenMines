# 🦊 Chicken Mines — Le Coq Francis

**Démineur** aux couleurs de **Le Coq Francis** : les mines sont des **renards** 🦊 cachés
autour du poulailler. Jouable dans le navigateur et lançable comme **Mini App Telegram**.

- 🌐 **En ligne :** https://franclecoq.github.io/ChickenMines/
- 🤖 **Telegram :** https://t.me/FrancisLeCoqBot/ChickenMine

> ℹ️ Le nom court du mini app Telegram est `ChickenMine` (sans `s`), alors que le repo — et
> donc l'URL GitHub Pages — est `ChickenMines`. C'est normal : l'URL configurée dans BotFather
> doit pointer vers `https://franclecoq.github.io/ChickenMines/`, avec le `s`.

---

## 🎮 Le jeu en bref

Chaque case cache soit un **renard**, soit un chiffre : le nombre de renards tapis dans les
**8 cases voisines**. À toi de déduire où ils dorment sans jamais en réveiller un.

- **Tape** une case pour l'ouvrir.
- **Appui long** (ou clic droit, ou l'interrupteur **Ouvrir / 🚩 Drapeau**) pour planter un drapeau.
- **Tape un chiffre déjà ouvert** dont tous les renards sont balisés pour ouvrir d'un coup
  les cases restantes autour (*chording*).
- La **première case ouverte est toujours sûre**, ses voisines aussi — les renards ne sont placés qu'après.
- **Jamais de hasard** : chaque grille peut être résolue par la seule logique (voir *Technique*).
- Le **chrono** démarre au premier coup et se met en pause si l'appli passe en arrière-plan.

## 🐓 Francis joue avec toi

Francis vit sur la palissade, au-dessus du plateau. Il court vers la colonne que tu touches, picore
quand tu ouvres une case, saute de joie quand une grande zone se dégage, transpire devant un 4 ou plus,
lance lui-même les drapeaux, s'occupe quand tu réfléchis et finit par s'endormir. Un renard réveillé
bondit de sa case et le poursuit hors de l'écran ; une victoire se fête par un grand cocorico.

Chaque monde a son décor, sa lumière et son ambiance : prairie de jour, poulailler au matin doré,
ferme au coucher du soleil, tempête, et la nuit du Roi.

Tous les renards balisés et toutes les cases sûres ouvertes → **poulailler sauvé**.
Un seul renard réveillé → partie terminée.

## 🗺️ Niveaux

12 niveaux répartis en 5 mondes, du poulailler tranquille à la nuit des renards.
**Prairie et Poulailler (niveaux 1 à 6) sont ouverts à tout le monde ; La Ferme, Chaos et
Légende (niveaux 7 à 12) sont réservés aux détenteurs de $FRANC ou ⭐.**

| Monde | Niveaux | Grille | Renards | Accès |
|-------|---------|:------:|:-------:|-------|
| 🌿 Prairie | 1 – 3 | 8×8 → 8×10 | 8 → 12 | Tous |
| 🏚 Poulailler | 4 – 6 | 9×11 → 10×12 | 15 → 21 | Tous |
| 🌾 La Ferme | 7 – 8 | 10×13 → 10×14 | 24 → 27 | 🔒 Holders / ⭐ |
| 🌪 Chaos | 9 – 10 | 11×14 → 11×15 | 30 → 34 | 🔒 Holders / ⭐ |
| 👑 Légende | 11 – 12 | 12×16 | 41 → 46 | 🔒 Holders / ⭐ |

## 🏅 Records

Chaque niveau garde **deux records indépendants**, affichés sur sa carte dans la liste :

- 🎖️ **Meilleur score** — à la victoire : `renards × 20` points, plus un **bonus de vitesse**
  qui peut doubler la mise si tu termines bien en dessous du temps de référence (8 s par
  renard). La somme des meilleurs scores forme le **score total**, qui débloque les bonus.
- 🎖️ **Meilleur temps** — le chrono de ta meilleure partie gagnée sur ce niveau.

Dès qu'un record tombe — le score, le temps, ou les deux — un grand **BRAVO** animé traverse
l'écran avec confettis avant l'écran de victoire, et précise lequel des deux tu viens de battre.

## 🎁 Bonus

Débloqués par le score total cumulé, un usage par partie :

| Bonus | Débloqué à | Effet |
|-------|:----------:|-------|
| 🔎 **Flair** | 300 pts | Ouvre une case sûre au hasard |
| 🐔 **Balise** | 700 pts | Plante un drapeau sur un vrai renard |
| 🛡 **Bouclier** | 1200 pts | Le prochain renard ouvert est pardonné (il est balisé au lieu de te faire perdre) |

L'interrupteur **Ouvrir / Drapeau** est toujours disponible : il n'est pas un bonus, juste un confort
pour baliser au doigt sans appui long. Toucher un bonus verrouillé explique ce qu'il fait et à combien
de points il se débloque.

---

## 🌍 Langues

Français 🇫🇷 / Anglais 🇬🇧 — bascule via les drapeaux, préférence mémorisée (partagée avec
les autres jeux Francis).

---

## 🔧 Technique

Un seul fichier `index.html` : aucune dépendance, aucun build. Quatre calques canvas : décor peint
(redessiné seulement si la taille ou l'écran change), ambiance, plateau (redessiné seulement s'il
change) et effets.

- **Francis et les renards** sont des marionnettes : `assets/sprites.webp` contient leurs pièces
  détachées (4 têtes pour 4 humeurs, corps, aile, queue, pattes), que `drawCoq` et `drawFox` font
  tourner autour de leurs articulations. Les pièces de Francis viennent des visuels de **Chicken Blast**,
  celles du renard du **Tamagotchi**. `roi.webp` sert aux niveaux verrouillés.
- **Grilles sans hasard** : au premier coup, un solveur (`makeSolver`) joue la grille à blanc avec la seule
  logique. S'il se bloque, `generate` déplace un renard de la zone ambiguë et recommence. Sans cela,
  14 % des grilles du niveau 1 et 96 % de celles du niveau 12 obligeaient à deviner.
- **Thèmes** : tout ce qui distingue un monde (ciel, herbe, terre, chiffres, bois) est dans `THEMES`.
- Le réglage système « réduire les animations » est respecté.

Le déblocage holder réutilise le même backend que les autres jeux Francis (`/check-franc` sur
Supabase) et le même écran de connexion wallet — un wallet connecté sur un jeu débloque tous
les autres.

---

## LICENCE
© 2026 [$FRANC by FRANCIS LE COQ]. Tous droits réservés. Ce jeu et son code source sont une création originale dans le cadre du projet $FRANC. Le code est fourni à titre de consultation. Toute reproduction, redistribution, modification ou réutilisation, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite. $FRANC / Le Coq Francis et leurs visuels sont des marques du projet.


© 2026 [$FRANC by FRANCIS LE COQ]. All rights reserved.
This game and its source code are proprietary works created for the $FRANC project.
The source code is made available for inspection purposes only. No part of this game, its source code, assets, or related materials may be copied, reproduced, distributed, modified, published, or otherwise reused without the prior written consent of the copyright holder.
$FRANC, Francis Le Coq, and all related names, logos, characters, and visual identities are trademarks and intellectual property of the project.

🐓 *Cocorico !*
