# Round trip time

Le round trip time est basé sur le principe du time of flight.
Le but de ce protocol est de faire un échange de message entre les deux modules comunicants.
En connaissant les temps de traitement, il est donc possible de determiner les temps de vol des échanges.

Nous avons traité les 2 méthodes principales du Round Trip Time (RTT) :

- [Round trip time](#round-trip-time)
- [Simple Sided](#simple-sided)
- [Double Sided](#double-sided)

# Simple Sided

- Le module **A** enregistre le timestamp auquel son message est envoyé, on l'appel T1
- **B** quant à lui recupère le temps d'arrivé de ce message : T2
- Le module **B** anticipe l'heure de reponse de son message T3 puis T2 et T3 sont ecrit dans son mesage de reponse
- **A** récupère donc ce message au temps T4 avec son contenu

Le module **A** possède donc T1, T2, T3, T4 pour effectuer le calcul du temps de vol :
**ToF = (Round A - Reply B) / 2**

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/SS_White_Rad.png?raw=true" alt="RTT Simple Sided" width=75%>
</p>

Cette méthode est appelée le Simple Sided, elle n'est pas très robuste car elle est sensible au décalage de vitesse d'horloge entre les modules.
Si l'un des modules a une horloge plus rapide que l'autre, le temps de traitement calculé n'est pas le meme de chaque coté et un décélage grandissant apparait, jusqu' arrivé au bouclage de l'horloge, ou celle ecart se réduit et ainsi de suite.
Cet écart fausse les calculs de distance de quelques centimètres au fils du temps.
Pour corriger cela, il existe une seconde méthode : le Double Sided.

# Double Sided

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/DS_White_Rad.png?raw=true" alt="RTT Double Sided" width=75%>
</p>

Le principe mis en place ici est identique au simple sided, et on ajoute un message supplémentaire.
- Le module **A** renvoi à **B** ses propres timestamps
- **B** enregistre le temps auquel ce dernier message est arrivé

Ici c'est le module **B** qui possède les informations necessaires au calcul de la distance :
**(Round A * Round B - Reply A * Reply B) / (Round A + Round B + Reply A + Reply B)**

