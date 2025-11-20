## Schéma du réseau

<img width="867" height="410" alt="20250926_10h10m04s_grim" src="https://github.com/user-attachments/assets/37518af6-ceed-4560-810b-f00cba47912d" />

## Fonctionnement

Les commutateurs ont une MAC Address Table de taille limitée. Lorsque cette dernière est remplie, ils passent en mode fail-open, et arrêtent de réfléchir, et forwardent les trames dans toutes les directions (sauf le port d'origine). Si un attaquant réussit à remplir les bindings de la MAC Address Table, il pourra donc forcer le switch à broadcast le trafic.

## Questions

> 1. Vérifiez la connectivité de RED-01.

```
root@RED-01:~# ping linux.org
PING linux.org (104.26.14.72) 56(84) bytes of data.
64 bytes from 104.26.14.72: icmp_seq=2 ttl=55 time=28.0 ms
64 bytes from 104.26.14.72: icmp_seq=3 ttl=55 time=63.5 ms
64 bytes from 104.26.14.72: icmp_seq=4 ttl=55 time=27.9 ms
64 bytes from 104.26.14.72: icmp_seq=5 ttl=55 time=28.4 ms
```

> 2. Affichez la table d'adresses MAC du commutateur SW-01 via la commande sh mac address-table dynamic.

```
SW-01#sh mac address-table dynamic
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0242.32bb.4400    DYNAMIC     Gi0/1
   1    0242.399e.d200    DYNAMIC     Gi0/2
   1    c201.164c.0000    DYNAMIC     Gi3/3
Total Mac Addresses for this criterion: 3
```

> 3. La commande sh mac address-table count permet d'afficher le nombre d'adresse MAC enregistrées.

```
SW-01#sh mac address-table count

Mac Entries for Vlan 1:
---------------------------
Dynamic Address Count  : 3
Static  Address Count  : 0
Total Mac Addresses    : 3

Total Mac Address Space Available: 77818696
```

> 4. En utilisant macof (via le mode DHCP) réalisez une tentative d'attaque de type DHCP Starvation.

```
root@RED-01:~# macof -i eth0
```

Voici ci-dessous l'état de la MAC Address Table du commutateur après 60 secondes d'exécution : 

```
SW-01#sh mac address-table count

Mac Entries for Vlan 1:
---------------------------
Dynamic Address Count  : 25121
Static  Address Count  : 0
Total Mac Addresses    : 25121

Total Mac Address Space Available: 77818696
```

Comme nous le voyons, le débit envoyé par RED-01 n'est clairement pas suffisant pour remplir la table. À ce rythme, cela prendrait environ 51.6 heures, ce qui dépasse le scope de l'exercice.

Nous pouvons cependant observer un pic important de l'utilisation du processeur du switch. Cela nous indique qu'il a eu des difficultés à concilier le grand débit de trames avec ses autres activités. Cela pourrait cependant être dû à la virtualisation de l'appareil et aux performances limitées qui lui ont été conférées sur ma machine physique.

```
SW-01#sh processes cpu history

                                                          66666
      555555555555555555555566666666666666655555555555555522222
  100
   90
   80
   70
   60                                                     *****
   50                                                     *****
   40                                                     *****
   30                                                     *****
   20                                                     *****
   10 *********************************************************
     0....5....1....1....2....2....3....3....4....4....5....5....6
               0    5    0    5    0    5    0    5    0    5    0
               CPU% per second (last 60 seconds)
```

> 5. Qu'est-ce qui différencie une trame légitime d'une autre ?


Trame malveillante envoyée par RED-01 (`macof`)           |  Trame légitime envoyée par IT-01 (`ping`)
:-------------------------:|:-------------------------:
<img width="735" height="366" alt="20251120_14h54m31s_grim" src="https://github.com/user-attachments/assets/c1a4543e-f14d-491c-8178-fb835f2f0c2f" /> | <img width="736" height="352" alt="20251120_14h58m19s_grim" src="https://github.com/user-attachments/assets/14afb98e-e75f-4d5e-bcca-7bf18a400389" />

Plusieurs facteurs peuvent différencier les trames, et donc disinguer quel trafic accepter, et lequel bloquer. Les adresses MAC provenant de `macof` ne sont utilisées qu'une fois (hors collisions), et proviennent d'une même interface, contrairement au trafic légitime qui utilise toujours la même MAC. De plus, les OUI (Organizationally Unique Identifier), les 3 premiers bytes des adresses de couche 2 sont complètement aléatoires, et ne correspondent à aucune valeur existante. L'identifiant `02:42:ef` correspond à la range attribuée par Docker à ses conteneurs, ce qui permet également de différentier le trafic légitime.

> 6) Quel type d'attaque est réalisé ici ?

L'attaque tentée ici a principalement un objectif de déni de service (DoS). En effet, lorsque la MAC Address Table du switch est remplie, il passe en mode fail-open, et broadcast effectivement l'intégralité du trafic. De ce fait, il est possible pour une machine malveillante d'intercepter les échanges passant par le commutateur. J'ai appelé cela un DoS car le switch ne remplit pas ses fonctions, mais on pourrait également classifier l'attaque comme un Man In The Middle car l'attaque a pour but d'intercepter le trafic, bien que cela soit un peu différent d'un MITM classique.

Étant donné que l'attaque n'a pas porté ses fruits au niveau du passage en fail-open, et qu'elle a surtout posé des problèmes au niveau du CPU, le type d'attaque observé a été une tentative de DoS.

> 7. Comment se protéger ?

Les switches modernes peuvent implémenter la `port-security`, qui permet d'empêcher partiellement ce type d'attaque. Il est également possible de limiter la quantité de MAC addresses acceptées par interface réseau, et de segmenter le réseau en VLANs pour limiter l'étendue de l'impact.