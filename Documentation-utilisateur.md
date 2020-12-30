# Sommaire
[[_TOC_]]

# Présentation du produit

LocalKube est une application permettant le déploiement et le contrôle d'applications écrite en Java à l'intérieur de conteneurs docker.
\
\
Localkube est composée :
- d'une **application serveur nommée local-kube**
- d'une **librairie cliente nommée local-kube-api**

# Application serveur : local-kube

## Présentation des services REST

### Démarrer une application

Afin de démarrer une application, il faut que son fichier `.jar` soit dans le dossier `/apps`.
Après il suffit de faire une requête **POST** sur l'url `/app/start` avec un fichier JSON contenant le **nom de l'application et le numéro de port** sur lequel l'application doit être accessible depuis l'extérieur.
\
Se référer [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-post-sur-htpplocalhost8080appstart) pour avoir un exemple de fichier JSON.

### Arrêter une application

Afin d'arrêter une application déjà lancée, il suffit de faire une requête **POST** sur l'url `/app/stop` avec un fichier JSON contenant **l'identifiant de l'application** attribué par _**local-kube**_.
\
Se référer [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-post-sur-htpplocalhost8080appstop) pour avoir plus d'explications à propos de la requête à faire.

### Lister toutes les applications actuellement en marche

Afin de lister toutes les applications qui sont actuellement en marche, il suffit de faire une requête **GET** sur l'url `/app/list`. Diverses informations liées aux applications seront alors retournées dans un fichier JSON.
\
Se référer [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080applist) pour avoir un aperçu du fichier JSON retourné.

# Librairie cliente : local-kube-api

Cette librairie est ajoutée dans chaque conteneur docker. Elle est accessible par chaque application déployée et peut discuter avec les services REST de discussion entre LocalKube et les applications déployées.

## Contenu

Une seule méthode est disponible. Elle permet de d'envoyer un log depuis une application déployée vers _**local-kube**_ de manière sécurisée. Chaque application déployée utilise un port de service unique afin de pouvoir discuter avec _**local-kube**_.

![API](https://gitlab.com/uge-master1-2020/cahay-durand/-/blob/master/doc/api_classes.png "local-kube-api")

## Utilisation

Pour l'utiliser il faut se servir d'un service loader. En utilisant la méthode `void insertLog(String message)`, _**local-kube-api**_ envoie une requête **POST** à _**local-kube**_ contenant le message du log.
\
\
Le dossier [`/demo`](https://gitlab.com/uge-master1-2020/cahay-durand/-/tree/master/demo) contient un exemple d'utilisation de l'api.

# Erreurs possibles

1. `Error response from daemon: This node is already part of a swarm. Use "docker swarm leave" to leave this swarm and join another one.`
   - Avant le lancement de _**local-kube**_ assurez vous que le swarm de docker ne soit pas actif en faisant : `docker swarm leave --force`
2. "J'ai modifié mon fichier .jar dans le dossier /apps mais j'ai l'impression que les changements ne sont pas effectifs dans local-kube"
   - Quand vous lancez pour la première fois une application grâce à _**local-kube**_ une image docker va être créée. Si vous modifiez le `.jar` mais que le nom reste identique _**local-kube**_ ne va pas le savoir et va donc utiliser l'ancienne image docker. Pour régler ce problème il suffit de supprimer l'ancienne image qui se trouve dans le dossier `/docker-images`, ce qui obligera _**local-kube**_ a rebuilder une image.

