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

Afin de démarrer une application Java, il faut que son fichier `.jar` soit dans le dossier `/apps`.
Après il suffit de faire une requête POST sur l'url `/app/start` avec un fichier JSON contenant le **nom de l'application et le numéro de port** sur lequel l'application doit être accessible depuis l'extérieur.
\
Se référer [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-post-sur-htpplocalhost8080appstart) pour avoir un exemple de fichier JSON.

### Arrêter une application

Afin d'arrêter une application Java déjà lancée, il suffit de faire une requête POST sur l'url `/app/stop` avec un fichier JSON contenant **l'identifiant de l'application** attribué par localkube.
\
Se référer [ici](https://gitlab.com/uge-master1-2020/cahay-durand/-/wikis/Documentation-technique#requ%C3%AAte-post-sur-htpplocalhost8080appstop) pour avoir plus d'explication à propos de la requête à faire.

# Présentation de la librairie local-kube-api
