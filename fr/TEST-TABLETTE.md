# Tester sur une vraie tablette pendant le test fermé Google Play

Pour passer l'exigence de Google Play, un compte personnel récent doit réunir **12 testeurs inscrits pendant 14 jours d'affilée**. Tester sur 12 téléphones permet de répondre à la règle, mais si tous les testeurs utilisent des smartphones proches, toute une catégorie de bugs passe entre les mailles : **l'affichage sur grand écran et tablette**.

Inclure au moins une vraie tablette Android dans votre test permet de détecter avant la mise en production les défauts d'orientation, de mise en page et de qualité grand écran signalés par Google Play.

## Pourquoi 12 téléphones ne suffisent pas toujours

Google Play évalue la qualité des applications sur **grands écrans** (tablettes et pliables). Une appli qui plante à la rotation, étire une interface téléphone sur 10 pouces ou coupe ses boutons risque des avertissements dans la Play Console et des mauvais avis dès le lancement.

Sur une vraie tablette, plusieurs défauts invisibles sur smartphone apparaissent immédiatement :

- **Rotation cassée ou portrait forcé** : perte de saisie dans un formulaire, écran qui se recharge ou plantage en mode paysage.
- **Mise en page étirée** : boutons démesurés, images déformées ou lignes de texte illisibles sur toute la largeur.
- **Modales et claviers coupés** : fenêtres à hauteur fixe dont le bouton de validation disparaît dès que le clavier s'ouvre.
- **Navigation déséquilibrée** : barre inférieure mal alignée ou éléments cliquables trop espacés.
- **Hypothèses matérielles téléphone** : plantage sur une tablette Wi-Fi sans carte SIM ou sans flash arrière.

## Checklist rapide sur tablette

Vérifiez ces points sur au moins une tablette Android physique pendant vos 14 jours de test fermé :

- [ ] Ouvrir l'appli en **portrait et en paysage**, et tourner l'écran au milieu d'un parcours (connexion, inscription, formulaire).
- [ ] Ouvrir le clavier sur chaque champ texte et vérifier que le bouton d'envoi reste accessible.
- [ ] Contrôler toutes les fenêtres pop-up et feuilles basses pour vérifier qu'aucun bouton n'est masqué.
- [ ] Vérifier que les cartes, listes et images gardent de bonnes proportions.
- [ ] Tester les permissions et fonctions matérielles (caméra, fichiers, notifications) sur tablette Wi-Fi.
- [ ] Consulter Android vitals et le rapport de pré-lancement de la Play Console pour repérer les alertes grand écran.

## Bien choisir son parc d'appareils de test

Plutôt que 12 appareils identiques, variez le parc pendant les 14 jours :

| Critère | Intérêt concret |
|---|---|
| **Plusieurs marques** (Samsung, Xiaomi, Pixel, OnePlus...) | Les surcouches (One UI, HyperOS/MIUI) gèrent différemment les permissions et l'arrière-plan |
| **Plusieurs versions d'Android** | Permet de tester les permissions récentes (Android 13+) et l'affichage bord à bord (Android 15+) |
| **Téléphones d'entrée et milieu de gamme** | Révèle les lenteurs de démarrage, les ANR et les manques de mémoire invisibles sur un téléphone haut de gamme |
| **Au moins 1 vraie tablette** | Repère les bugs paysage, rotation et grand écran avant l'ouverture publique |

## Pour aller plus loin

- [Tester une application Android sur tablette pour Google Play](https://playtesterhub.com/fr/tester-application-android-tablette-google-play)
- [Quels appareils Android choisir pour tester son application](https://playtesterhub.com/fr/quels-appareils-android-tester-application)
- Documentation officielle : [Qualité des applications sur grand écran (Android)](https://developer.android.com/docs/quality-guidelines/large-screen-app-quality?hl=fr)

---

Retour au [guide en français](README.md) · English version: [TABLET-TESTING.md](../TABLET-TESTING.md)
