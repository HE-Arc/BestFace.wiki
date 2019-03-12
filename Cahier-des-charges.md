Le principe de ce projet est de fournir la meilleure photo d'une personne passant devant une caméra. Ce projet est réalisé dans le cadre du travail de bachelor NIFFF 2019.

Ce projet est réalisé par Mme. Kim Aurore Biloni dans le cadre du cours de Traitement d'images à la Haute-École Arc Ingénierie de Neuchâtel.

Il y a donc phases dans ce projet:

1. Détection d'un visage
2. Sélection de la meilleure photo

Le programme doit pouvoir tourner sur n'importe quelle machine munie d'une caméra. Il sera réalisé en Python à l'aide d'OpenCV pour l'utilisation de la caméra.

## Détecion de visage

OpenCV2 fournit une classifier de visage. Ce dernier ne possède pas une fiabilité à 100% mais paraît suffisant dans une premier temps. Lorsqu'un visage est détecté, l'application doit prendre une série de photo (4 ou 5 par secondes) tant qu'il détecte le visage. Ces photos seront enregistrées dans un dossier unique à la prise.

## Sélection de la meilleure photo

Dans un premier temps, il n'a pas encore été trouvé d'API ou code existant pour la sélection de la meilleure image pour la détection de visage. Il est donc nécessaire de continuer les recherches à ce sujet dans un premier temps. S'il n'existe pas d'API à cet effet, il faudra alors créer un réseau neuronal avec Keras et TensorFlow.

### Réseau de neuronnes

Il faudra premièrement obtenir des photos de différentes personnes dans une environnement similaire à celui que l'on pourra retrouver sur le lieu de l'installation. Il faudra ensuite reconnaître les visages ainsi que les différents points références (yeux, nez, bouche). Les paramètres qui rentreront dans le réseau de neuronnes seront soit les différents points.

Le selecteur devra donc, à partir d'un set d'images, trouver la photo plus neutre, contenant donc le moins d'expressions, avec les yeux ouverts, la bouche fermé, le plus en face possible. Ensuite, la photo sera sauvé dans un autre dossier avec le même identifiant que le dossier inital. Cette photo sera donc la photo sélectionnée par le module.

## Objectifs

Les objectifs de ce modules sont donc les suivants:

* Détection d'un visage devant une caméra
* Prise de photo continue tant que le visage est devant la caméra (limite à déterminer)
* Etablissement de paramètre permettant de définir une bonne photo
* Sélection de la meilleure photo

Les objectifs secondaires sont:

* Trouver un meilleur classifier que celui fournit par OpenCv
* Réaliser le réseau de neuronnes
