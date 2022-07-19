# Protocoles
Le round trip time est basé sur le principe du time of flight.
Le but de ce protocol est de faire un échange de message entre les deux modules comunicants.
En connaissant les temps de traitement, il est donc possible de determiner les temps de vol des échanges.
Nous avons traité les 2 méthodes principales du Round Trip Time (RTT) avant de les comparer.

- [Protocoles](#protocoles)
  - [Simple Sided](#simple-sided)
  - [Double Sided](#double-sided)
- [Tests](#tests)

## Simple Sided

- Le module **A** enregistre le timestamp auquel son message est envoyé, on l'appel T1
- **B** quant à lui recupère le temps d'arrivé de ce message : T2
- Le module **B** anticipe l'heure de reponse de son message T3 puis T2 et T3 sont ecrit dans son mesage de reponse
- **A** récupère donc ce message au temps T4 avec son contenu

Le module **A** possède donc T1, T2, T3, T4 pour effectuer le calcul du temps de vol :
**ToF = (Round A - Reply B) / 2**

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/SS_White_Rad.png?raw=true" alt="RTT Simple Sided" width=50%>
</p>

Cette méthode est appelée le Simple Sided, elle n'est pas très robuste car elle est sensible au décalage de vitesse d'horloge entre les modules.
Si l'un des modules a une horloge plus rapide que l'autre, le temps de traitement calculé n'est pas le meme de chaque coté et un décélage grandissant apparait, jusqu' arrivé au bouclage de l'horloge, ou celle ecart se réduit et ainsi de suite.
Cet écart fausse les calculs de distance, jusqu'à quelques dizaines de centimètres avant de reboucler.
Pour corriger cela, il existe une seconde méthode : le Double Sided.

## Double Sided

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/DS_White_Rad.png?raw=true" alt="RTT Double Sided" width=50%>
</p>

Le principe mis en place ici est identique au simple sided, et on ajoute un message supplémentaire.
- Le module **A** renvoi à **B** ses propres timestamps
- **B** enregistre le temps auquel ce dernier message est arrivé

Ici c'est le module **B** qui possède les informations necessaires au calcul de la distance :
**(Round A * Round B - Reply A * Reply B) / (Round A + Round B + Reply A + Reply B)**

# Tests
 simple avec les courbes, la clock qui bouge, les sauts de clock
 double stable sans tout ces problèmes, meilleurs mesures ?
  filtres ?... on fait ici les algo, pas les capteurs /!\

Lors de nos tests, les relevés de mesures ont montré la que la téorie etait correcte : lors du bouclage de l'horloge, en Simple Sided, le decalage repart à 0 et recommence a grandir petit. Ce décalage d'horloge peu aussi bien etre positif que negatif selon quel module compte plus vite.

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/SS_Measures.png?raw=true" alt="SS Measures" width=75%>
</p>

Pour le Double Sided, les mesures restent stable, du moins dans une certaines plage de valeurs (+/- 10cm).

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/DS_Measures.png?raw=true" alt="DS Measures" width=75%>
</p>

La stabilité de ces mesures depant majoritairement du hardware que nous avons utilisé : les modules UWB DW3000 de chez Qorvo (Decawave)
