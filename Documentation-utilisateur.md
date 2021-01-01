# Sommaire
- [Présentation du produit](#pr-sentation-du-produit)
- [Application serveur : local-kube](#application-serveur-local-kube)
  * [Présentation des services REST permettant de contrôler les applications déployées](#pr-sentation-des-services-rest-permettant-de-contr-ler-les-applications-d-ploy-es)
    + [Démarrer une application](#d-marrer-une-application)
    + [Arrêter une application](#arr-ter-une-application)
    + [Lister toutes les applications actuellement en marche](#lister-toutes-les-applications-actuellement-en-marche)
    + [Démarrer ou changer la configuration de l'_auto-scale_](#d-marrer-ou-changer-la-configuration-de-l--auto-scale-)
    + [Obtenir les actions que doit effectuer l'_auto-scale_](#obtenir-les-actions-que-doit-effectuer-l--auto-scale-)
    + [Arrêter l'_auto-scale_](#arr-ter-l--auto-scale-)
  * [Présentation des services REST permettant d'afficher les logs](#pr-sentation-des-services-rest-permettant-d-afficher-les-logs)
    + [Afficher tous les logs](#afficher-tous-les-logs)
    + [Afficher tous les logs émis depuis `:time` minutes](#afficher-tous-les-logs--mis-depuis---time--minutes)
    + [Afficher tous les logs émis depuis `:time` minutes et filtrés grâce à `:filter`](#afficher-tous-les-logs--mis-depuis---time--minutes-et-filtr-s-gr-ce-----filter-)
- [Librairie cliente : local-kube-api](#librairie-cliente---local-kube-api)
  * [Contenu](#contenu)
  * [Utilisation](#utilisation)
- [Erreurs possibles](#erreurs-possibles)

<a name="pr-sentation-du-produit"></a>
# Présentation du produit

LocalKube est une application permettant le déploiement et le contrôle d'applications écrite en Java à l'intérieur de conteneurs docker.
\
\
LocalKube fonctionne sur **Unix** et **Windows**.
\
\
Localkube est composée :
- d'une **application serveur nommée local-kube**
- d'une **librairie cliente nommée local-kube-api**

<a name="application-serveur-local-kube"></a>
# Application serveur : local-kube

<a name="pr-sentation-des-services-rest-permettant-de-contr-ler-les-applications-d-ploy-es"></a>
## Présentation des services REST permettant de contrôler les applications déployées

<a name="d-marrer-une-application"></a>
### Démarrer une application

Afin de démarrer une application, il faut que son fichier `.jar` soit dans le dossier `/apps`.
Après il suffit de faire une requête **POST** sur l'url `/app/start` avec un fichier JSON contenant le **nom de l'application et le numéro de port** sur lequel l'application doit être accessible depuis l'extérieur.
\
Se référer [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-post-sur-htpplocalhost8080appstart) pour avoir un exemple de fichier JSON.

<a name="arr-ter-une-application"></a>
### Arrêter une application

Afin d'arrêter une application déjà lancée, il suffit de faire une requête **POST** sur l'url `/app/stop` avec un fichier JSON contenant **l'identifiant de l'application** attribué par _**local-kube**_.
\
Se référer [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-post-sur-htpplocalhost8080appstop) pour avoir plus d'explications à propos de la requête à faire.

<a name="lister-toutes-les-applications-actuellement-en-marche"></a>
### Lister toutes les applications actuellement en marche

Afin de lister toutes les applications qui sont actuellement en marche, il suffit de faire une requête **GET** sur l'url `/app/list`. Diverses informations liées aux applications seront alors retournées dans un fichier JSON.
\
Se référer [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080applist) pour avoir un aperçu du fichier JSON retourné.

### Démarrer ou changer la configuration de l'_auto-scale_

Vous avez la possibilité de mettre en marche un service d'_auto-scale_ qui permet d'assurer que le nombre d'instances d'une application qui tournent reste constant et supprimant ou démarrant de nouvelles instances.
\
\
Pour cela il suffit de faire une requête **POST** sur l'url `/auto-scale/update` avec un fichier JSON contenant **les noms des applications** qui seront gérées par l'_auto-scale_ et **le nombre d'instances** qui seront maintenues.

### Obtenir les actions que doit effectuer l'_auto-scale_

Vous avez la possibilité de connaître les actions que doit entreprendre l'_auto-scale_ afin de garder le bon nombre d'instances en marche grâce à une requête **GET** sur l'url `/auto-scale/status`.
\
\
Voici un exemple de retour :

```
{
    "todomvc:8081": "need to start 1 instance(s)",
    "demo:8083": "need to stop 2 instance(s)"
}
```

### Arrêter l'_auto-scale_

Vous pouvez arrêter le service d'_auto-scale_ grâce à la requête **GET** sur l'url `/auto-scale/stop`.  Les instances des applications qui étaient gérées par l'_auto-scale_ continuent de fonctionner normalement, seul l'_auto-scale_ est arrêté. 

## Présentation des services REST permettant d'afficher les logs

### Afficher tous les logs

On a la possibilité de récupérer tous les logs émis grâce à une requête **GET** sur l'url `/logs`.
\
\
Le retour de la requête est un fichier JSON, voir [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080logstimer) pour plus d'informations.

### Afficher tous les logs émis depuis `:time` minutes

On peut récupérer seulement les logs émis depuis un certain temps grâce à une requête **GET** sur l'url `/logs/:time`.
\
`:time` doit être un entier qui correspond à un nombre de minutes.
\
\
Le retour de la requête est un fichier JSON, voir [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080logstimer) pour plus d'informations.

### Afficher tous les logs émis depuis `:time` minutes et filtrés grâce à `:filter`

On peut aussi choisir d'appliquer un filtre sur les logs émis depuis un certain temps grâce à une requête **GET** sur l'url `/logs/:time/:filter`.
\
`:time` doit être un entier qui correspond à un nombre de minutes. `:filter` peut correspondre à plusieurs format, l'ensemble des formats est disponible [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080logstimerfilter).

# Librairie cliente : local-kube-api

Cette librairie est ajoutée dans chaque conteneur docker. Elle est accessible par chaque application déployée et peut discuter avec les services REST de discussion entre LocalKube et les applications déployées.

## Contenu

Une seule méthode est disponible. Elle permet de d'envoyer un log depuis une application déployée vers _**local-kube**_ de manière sécurisée. Chaque application déployée utilise un port de service unique afin de pouvoir discuter avec _**local-kube**_.

![API](https://gitlab.com/uge-master1-2020/cahay-durand/raw/master/doc/api_classes.png "local-kube-api")

## Utilisation

Pour l'utiliser il faut se servir d'un service loader. En utilisant la méthode `void insertLog(String message)`, _**local-kube-api**_ envoie une requête **POST** à _**local-kube**_ contenant le message du log.
\
\
Le dossier [`/demo`](https://gitlab.com/uge-master1-2020/cahay-durand/-/tree/master/demo) contient un exemple d'utilisation de l'api.

# Erreurs possibles

1. `Error response from daemon: This node is already part of a swarm. Use "docker swarm leave" to leave this swarm and join another one.`
   - Avant le lancement de _**local-kube**_ assurez vous que le swarm de docker ne soit pas actif en faisant : `docker swarm leave --force`
2. `"J'ai modifié mon fichier .jar dans le dossier /apps mais j'ai l'impression que les changements ne sont pas effectifs dans local-kube"`
   - Quand vous lancez pour la première fois une application grâce à _**local-kube**_ une image docker va être créée. Si vous modifiez le `.jar` mais que le nom reste identique _**local-kube**_ ne va pas le savoir et va donc utiliser l'ancienne image docker. Pour régler ce problème il suffit de supprimer l'ancienne image qui se trouve dans le dossier `/docker-images`, ce qui obligera _**local-kube**_ a rebuilder une image.

