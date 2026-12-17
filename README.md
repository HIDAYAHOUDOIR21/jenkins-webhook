# TP Intégration Slack – Jenkins

**Nom :** Houdoir Hidaya
**Branche :** SlackPipeLine-HoudoirHidaya

## Objectif
Automatiser l'envoi de notifications de build Jenkins vers un channel Slack, afin d'améliorer la communication et la réactivité de l'équipe.

## Étapes réalisées
1. Création du workspace Slack `TP-DevOps` et du channel `#jenkins-notifs`.
2. Création de l'application Slack `Jenkins-Bot` avec les scopes `chat:write` et `chat:write.public`, puis installation dans le workspace (génération du Bot User OAuth Token).
3. Installation du plugin **Slack Notification** dans Jenkins.
4. Stockage du token dans les Credentials Jenkins (type *Secret text*, ID `slack-token`).
5. Configuration de Slack dans Jenkins (test de connexion réussi).
6. Création de la branche `SlackPipeLine-HoudoirHidaya` et ajout du Jenkinsfile avec `slackSend`.
7. Exécution du pipeline via un Multibranch Pipeline.

## Jenkinsfile
Le bloc `post` envoie un message de succès ou d'échec dans `#jenkins-notifs` avec `slackSend`, en utilisant le credential `slack-token`.

## Captures d'exécution
### Builds Jenkins
![Builds Jenkins](jenkins-builds.png)
### Build #4
![Build 4](build-4.png)
### Console Output
![Console Output](console-output.png)
### Message reçu dans Slack
![Message Slack](slack-message.png)
### Credentials Jenkins
![Credentials](credentials.png)
### Permissions de l'application Slack
![Scopes](scopes.png)

## Difficultés rencontrées
- Le test de connexion échouait tant que la case « Custom slack app bot user » n'était pas cochée.
- Le build restait vert sans message Slack : le log indiquait `tokenCredentialId: <empty>`. Solution : ajouter `botUser: true` et `tokenCredentialId: 'slack-token'` dans le Jenkinsfile.
- Une erreur de structure du Jenkinsfile (`No such DSL method 'post'`) a fait échouer le build #3, corrigée au build #4.

## Résultat
Le build #4 est passé au vert et le message « Build #4 réussi sur SlackPipeLine-HoudoirHidaya ✅ » est arrivé dans `#jenkins-notifs`. Le build #5, lancé après le renouvellement du token, a aussi réussi.

## Conclusion
Jenkins notifie désormais automatiquement l'équipe du résultat de chaque build. Le token est stocké dans les Credentials et n'apparaît jamais en clair dans le code.
