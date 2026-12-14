# Firebase Test Lab vs test fermé Google Play (12 testeurs, 14 jours)

**Réponse courte : non.** Lancer des tests sur Firebase Test Lab **ne compte pas** pour la règle Google Play des **12 testeurs inscrits pendant 14 jours d'affilée**.

La confusion est fréquente parce que les deux outils viennent de Google et exécutent l'appli sur des appareils Android. Ils répondent pourtant à deux besoins différents.

## Comparatif rapide

| Critère | Firebase Test Lab | Test fermé Google Play |
|---|---|---|
| **Compte pour la règle des 12 testeurs / 14 jours ?** | **Non** | **Oui** (obligatoire pour les comptes personnels créés après le 13/11/2023) |
| **Qui utilise l'appli ?** | Un robot automatisé (Robo) ou vos scripts de test | De vrais testeurs avec compte Google inscrits via le lien du canal fermé |
| **Durée** | Quelques minutes par exécution | 14 jours continus d'inscription active |
| **Ce que ça détecte le mieux** | Plantages au démarrage, régressions UI automatisées en CI | Vrais parcours utilisateurs, écrans confus, bugs après mise à jour, retours concrets pour le formulaire Play Console |
| **Aide à remplir le formulaire d'accès production ?** | Indirectement seulement (crashs) | Directement : Google demande quels retours humains vous avez reçus et ce que vous avez corrigé |

## Pourquoi Firebase Test Lab ne remplace pas les 12 testeurs

Pour débloquer le bouton **Demander l'accès à la production**, la Play Console vérifie :

1. Qu'au moins **12 vrais comptes Google** se sont inscrits au **canal de test fermé** via le lien d'inscription.
2. Qu'ils sont restés inscrits **14 jours d'affilée**.
3. Qu'il y a eu un véritable engagement et des retours exploitables décrits dans le formulaire final.

Firebase Test Lab utilise des appareils éphémères dans le cloud sans inscription durable au canal fermé : le compteur de testeurs dans la Play Console reste à **0**.

## Comment combiner les deux efficacement

1. **Avant l'envoi sur le canal fermé** : utilisez Firebase Test Lab (ou le rapport de pré-lancement Play Console) pour éliminer les plantages immédiats au démarrage.
2. **Pendant les 14 jours de test fermé** : faites tester l'appli par au moins 12 vrais testeurs sur des appareils variés (et si possible une vraie tablette), corrigez leurs retours et publiez au moins une mise à jour.
3. **Avant de demander la production** : vérifiez Android vitals et rédigez des réponses précises et chiffrées (voir [ACCES-PRODUCTION.md](ACCES-PRODUCTION.md)).

## Pour aller plus loin

- [Firebase Test Lab vs Google Play closed testing (guide complet en anglais)](https://playtesterhub.com/en/guides/firebase-test-lab-vs-closed-testing)
- [Guide des 12 testeurs Google Play](https://playtesterhub.com/fr/guide-12-testeurs-google-play)
- [Test fermé 14 jours Google Play : règles et refus](https://playtesterhub.com/fr/test-ferme-14-jours-google-play)
- Documentation officielle : [Exigences de test Play Console](https://support.google.com/googleplay/android-developer/answer/14151465?hl=fr)

---

Retour au [guide en français](README.md) · English version: [FIREBASE-TEST-LAB-VS-CLOSED-TESTING.md](../FIREBASE-TEST-LAB-VS-CLOSED-TESTING.md)
