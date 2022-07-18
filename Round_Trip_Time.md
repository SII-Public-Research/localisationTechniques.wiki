## Round time trip

Le round time trip time est basé sur le principe du time of flight.
Le but de ce protocol est de faire un échange de message entre les deux modules comunicants et de mesurer les temps d'échange.
- Le module **A** enregistre le timestamp auquel son message est envoyé, on l'appel T1.
- **B** quant à lui recupère le temps d'arrivé de ce message : T2.
- Le module **B** anticipe l'heure de reponse de son message T3 puis T2 et T3 sont ecrit dans son mesage de reponse.
- Le module **A** récupère donc ce message au temps T4 avec son contenu.

**A** possède donc T1, T2, T3, T4 pour effectuer le calcul du temps de vol qui est le suivant : **ToF = ((T4-T1) - (T3-T2)) / 2**

![RTT Simple Sided](https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/SS.png?raw=true "RTT Simple Sided")
<img align="middle" 
src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/SS.png?raw=true"
alt="RTT Simple Sided"
width=75%
style="border-radius:50px">