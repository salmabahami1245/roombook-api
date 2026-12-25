# RoomBook · GitHub Actions
Version accélérée du TP. Les étapes CI sont regroupées dès le premier push. Conserver les captures des exécutions réelles.

1. Publier ce dossier avec VS Code sur GitHub sous roombook-api. Le TP prévoit un dépôt public. Vérifier le droit de publier les sources avant de choisir cette visibilité.
2. Dans Actions → Bonjour → Run workflow, choisir main. Le déclenchement manuel est conservé comme en fin d’exercice 2.
3. Ouvrir CI RoomBook et consulter la commande Maven et le cache dans les journaux.
4. Pour reproduire aussi l’échec sur main avant protection, dans src/main/java/ma/insea/roombook/Reservation.java remplacer debut.isBefore(autre.fin) par !debut.isAfter(autre.fin). Valider, observer le test des créneaux consécutifs dans Summary et les rapports, puis rétablir la condition initiale et valider. Deux créneaux qui se touchent ne se chevauchent pas.
5. Après une exécution verte, dans Settings → Rules → Rulesets créer une règle active sur main exigeant une PR et le contrôle Build (ubuntu-latest, Java 17). Pour travailler seule, laisser zéro approbation de PR. Refaire le changement de l’étape 4 sur une branche bug-test et ouvrir une PR. Capturer le blocage, corriger sur cette même branche puis fusionner après succès.
6. Vérifier les quatre combinaisons Windows/Linux et Java 17/21. Chaque rapport porte un nom distinct.
7. Télécharger app et couverture depuis le résumé. Après extraction, lancer java -jar roombook-api-1.0.0-SNAPSHOT.jar depuis le dossier du JAR. Ouvrir index.html du rapport JaCoCo.
8. Settings → Environments → recette → Required reviewers. Ajouter son compte et autoriser sa propre approbation pour le TP solo. Dans Settings → Secrets and variables → Actions → Variables ajouter RECETTE_ACTIVE avec la valeur true. Relancer CI RoomBook via Run workflow sur main et approuver dans Review deployments. La recette simule le déploiement en lançant le JAR. Sur PR elle est ignorée.
9. Pour publier sur Docker Hub, préparer le dépôt roombook-api et un jeton Docker Hub Read & Write. Sous Actions → Secrets enregistrer DOCKERHUB_TOKEN puis sous Variables ajouter DOCKERHUB_USERNAME avec le nom Docker Hub. Fusionner une PR de documentation vers main. Vérifier les tags latest et SHA puis lancer docker run --rm salmabahami/roombook-api:latest sur le Mac. Aucun jeton dans le code.
