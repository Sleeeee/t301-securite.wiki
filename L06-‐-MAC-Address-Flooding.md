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

> 5. Qu'est-ce qui différencie une trame légitime d'une autre ?



> 6) Quel type d'attaque est réalisé ici ?

L'attaque tentée ici a principalement un objectif de déni de service (DoS). En effet, lorsque la MAC Address Table du switch est remplie, il passe en mode fail-open, et broadcast effectivement l'intégralité du trafic. De ce fait, il est possible pour une machine malveillante d'intercepter les échanges passant par le commutateur. J'ai appelé cela un DoS car le switch ne remplit pas ses fonctions, mais on pourrait également classifier l'attaque comme un Man In The Middle car l'attaque a pour but d'intercepter le trafic, bien que cela soit un peu différent d'un MITM classique.

> 7. Comment se protéger ?

Les switches modernes peuvent implémenter la `port-security`, qui permet d'empêcher partiellement ce type d'attaque. Il est également possible de limiter la quantité de MAC addresses acceptées par interface réseau, et de segmenter le réseau en VLANs pour limiter l'étendue de l'impact.