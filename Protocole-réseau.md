# Protocole réseau de la communication entre le serveur et java et le client web :

#### Ce fichier décrit le protocole servant pour la communication entre le serveur java qui exécute le code qu'on lui envoie et le client web qui permet à l'utiliser d'entrer son code.

## Démarrage

### Démarrer le serveur java

Pour que la communication puisse se faire, il faut dans premier temps exécuter le fichier WebSocket.java sur la même machine que celle qui contient le client web. 

### Démarrer la page internet 

Il faut ensuite que la page web permettant à l'utilisateur d'entrer son code soit démarrée.
Ainsi, la communication est faite automatiquement sur le port 9000.

## Protocole réseau 

### Généralités

Notre protocole réseau se décompose en plusieurs commandes :
- [execution](https://github.com/univ-lorraine-iut-charlemagne/S3D_S00_BERGERAT_CAPELLINA_CONDENSEAU/blob/main/protocole.md#ex%C3%A9cution) (pour que le serveur exécute du code)
- [message](https://github.com/univ-lorraine-iut-charlemagne/S3D_S00_BERGERAT_CAPELLINA_CONDENSEAU/blob/main/protocole.md#message) (pour afficher les informations écrites par le code exécuté)
- [clear](https://github.com/univ-lorraine-iut-charlemagne/S3D_S00_BERGERAT_CAPELLINA_CONDENSEAU/blob/main/protocole.md#clear) (pour nettoyer la mémoire)

### Exécution

La commande 'execution' est utilisé par le client lorsqu'il désire que le serveur exécute du code qu'il lui fournit.
Cette commande prend trois paramètres en arguments :
- le type d'exécution désiré
- les entrées à lire
- le code a exécuter


Il y a deux types d'exécutions, l'exécution 'oneshot' qui exécute d'un seul coup tout le code.
Et il y a l'exécution 'pasapas' qui exécute le code instruction par instruction.

Information à propos du mode d'exécution 'pasapas', le serveur va exécuter le code d'un seul coup, mais il renverra au client une liste d'état mémoires correspondant à l'état mémoire après chaque instruction.
Il suffira au client d'afficher au fur et à mesure cette liste.

Voici deux exemples illustrant les deux types d'exécutions :

```json
{
    "commande": "execution",
    "type": "oneshot",
    "entrees": ["bonjour"],
    "code": "Debut \n x <- 5 \n Fin \n"
}
```

```json
{
    "commande": "execution",
    "type": "paspas",
    "entrees": ["bonjour"],
    "code": "Debut \n x <- 5 \n Fin \n"
}
```

Il est possible d'entrer des valeurs lors de l'éxecution du code avec la méthode lire(), ces valeurs seront dans le paramètre
"entrees" qui est un tableau de chaînes.

Le tableau contient autant d'éléments que le code appelle la méthode lire(), le tableau ne contient que des expressions
littérales et il peut être vide.

Voici deux exemples illustrant les entrees possibles :

```json
{
    ...
    "entrees": ["bonjour","oui","4"],
    ... 
}
```

```json
{
    ...
    "entrees": [],
    ...
}
```

Et un exemple qui ne fonctionne pas

```json
{
    ...
    "entrees": ["7 + 4","vrai ou faux"],
    ...
}
```
### Message

'message' est la commande envoyé par le serveur au client pour lui communiquer un type de message.
Il y a quatre types de messages :
- message (pour les ecrire)
- error (pour les erreurs)
- retour (pour les executions)
- warning (pour les erreurs ne faisant pas s'arrêter le programmer)

Les types "message", "error" et "warning" possèdent une chaine de caractères en paramètres que le client peut récupérer.
Ces deux types existent pour permettre au client de faire une différence sémantique entre les différents messages s'il en a l'envie.

Le type "retour" possède un tableau de chaine de caractères pour l'état mémoire des fonctions et un tableau de maps contenant tous les
états mémoires.

Voici un exemple pour les différents types de message

```json
{
    "commande": "message",
    "type": "message",
    "message": "5"
}
```

```json
{
    "commande": "message",
    "type": "error",
    "message": "Erreur: Variable 'x' inconnue."
}
```

```json
{
    "commande": "message",
    "type": "retour",
    "etats_fun": ["f: (entier, chaine) => entier","g: (chaine, entier) => boolean"] ,
    "etats_var": [
    {
     "x": "3",
     "y": "4"
    },
    {
      "x": "4",
      "y": "5"
    }]
}
```

```json
{
    "commande": "message",
    "type": "warning",
    "message": "Warning: ..."
}
```

### Clear

Lorsque l'utilisateur souhaite exécuter un autre programme, il faut envoyer la commande "clear" au serveur pour nettoyer la mémoire contenu dans la Session de l'utilisateur.
La commande clear vide la map représentant les variables et les fonctions dans le précedent programme ainsi que les 'entrees' fournis par la dernière commande réseau 'execution'.
Exemple de clear :

{\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"commande": "clear"\
}