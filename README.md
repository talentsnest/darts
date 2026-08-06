# Darts 🎯

Marqueur de fléchettes dans un seul fichier HTML. Aucune dépendance, aucun
build : `index.html` se suffit à lui-même.

**Jouer :** https://talentsnest.github.io/darts/

## Modes

- **Darts X** — jeu par phases. Départ à 40, neuf phases à valider (15–20,
  doubles, triples, bulls). Trois fléchettes ratées et le score est divisé par deux.
- **301** — décompte classique depuis 301.
- **Cricket** — fermer 20–15 et le bull, puis marquer dessus. Standard ou
  cut-throat (les points vont aux adversaires, le plus bas gagne).

## Saisie vocale

Annoncer `score X` pendant son tour. La reconnaissance vocale passe par la
Web Speech API : elle exige **HTTPS** et fonctionne sur Chrome (Android et
desktop). En `file://` ou sur un navigateur non supporté, le jeu reste
entièrement jouable à la main — seule la voix est indisponible.

## Sauvegarde

La partie en cours est écrite dans le `localStorage` à chaque lancer : un
rechargement ou une fermeture d'onglet ne la perd pas, et l'écran d'accueil
propose « ▶ REPRENDRE ». La sauvegarde est locale à l'appareil et au navigateur.
