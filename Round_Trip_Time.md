## Round time trip
<p style="">
    Le round time trip time est basé sur le principe du time of flight.
    Le but de ce protocol est de faire un échange de message entre les deux modules comunicants et de mesurer les temps d'échange.
    </br></br>
    <ul style="list-style-type: circle;">
    <li>
    Le module <span style="color:green;"><B>A</B></span> enregistre le timestamp auquel son message est envoyé, on l'appel T1.
    </li>
    <li>
    <span style="color:orange;"><B>B</B></span> quant à lui recupère le temps d'arrivé de ce message : T2.
    </li>
    <li>
    Le module <span style="color:orange;"><B>B</B></span> anticipe l'heure de reponse de son message T3 puis T2 et T3 sont ecrit dans son mesage de reponse.
    </li>
    <li>
    Le module <span style="color:green;"><B>A</B></span> récupère donc ce message au temps T4 avec son contenu.
    </li>
    </ul><br>
    <B>A</B> possède donc T1, T2, T3, T4 pour effectuer le calcul du temps de vol qui est le suivant :
    </br></br>
    <div style="text-align:center; font-size:300%;"><B>
    ToF = ((T4-T1) - (T3-T2)) / 2
    </B></div>
    </br></br>
</p>

<div><center>
    <img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/SS.png?raw=true" 
    style="
    width:75%; 
    border-radius:25px;
    "/>
</center></div>

</br></br>
## Image dessous en MD
