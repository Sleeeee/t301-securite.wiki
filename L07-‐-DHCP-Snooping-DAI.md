## Schéma du réseau

<img width="924" height="503" alt="20251011_11h27m13s_grim" src="https://github.com/user-attachments/assets/9905cb65-148f-4c1c-8030-ae60eface341" />

## Fonctionnement



## Questions

> 1. Activez DHCP Snooping sur le commutateur SW-01.

```
SW-01(config)#ip dhcp snooping
SW-01(config)#no ip dhcp snooping information option
SW-01(config)#ip dhcp snooping vlan 1
SW-01(config)#int G3/3
SW-01(config-if)#ip dhcp snooping trust
SW-01(config-if)#ip dhcp snooping limit rate 5
```

Ces commandes indiquent à SW-01 d'inspecter les paquets DHCP qu'il a pour objectif de relayer. Dans notre cas, l'unique serveur DHCP légitime est relié à l'interface G3/3 du commutateur. C'est pourquoi nous faisons confiance uniquement à cette interface. Pour réduire l'impact d'une tentative de DHCP Starvation, nous limitons également le débit acceptable de requête DHCP. Étant dans le cas de figure d'un petit réseau, nous définissons cette limite à 5 requêtes par secondes.

> 2. Le service DHCP de la machine ROGUE-01 est-il toujours actif ?

Afin de vérifier si les paquets DHCP provenant de ROGUE-01 sont toujours acceptés sur le réseau, nous pouvons (re)démarrer IT-01 afin qu'il émette un DISCOVER. Si la machine était préalablement démarrée, il est possible qu'elle n'envoie qu'un unicast à RT-01 pour récupérer l'adresse qu'il avait précédemment obtenue. Nous pouvons contourner ce problème en désactivant temporairement le serveur DHCP de RT-01 :

```
RT-01(config)#no service dhcp
```

Lorsque le client est redémarré, il perd sa connectivité. Cela nous indique que ROGUE-01 n'est plus capable de servir des adresses IP aux clients du réseau. Il suffit de réactiver le service DHCP sur RT-01 pour revenir à la normale.

> 3. Pourquoi les clients n'utilisent-t-ils plus ce DHCP ?

Même si le serveur ROGUE-01 est prêt à recevoir des DISCOVER, le switch armé du DHCP Snooping ne fait confiance qu'à son interface G3/3. Il ne transmettra donc les DISCOVER que par ce port, et pas les autres. Une capture Wireshark nous confirme qu'aucune requête DHCP n'est envoyée vers G0/3 (ROGUE-01).

> 4. Libérez les bindings DHCP du routeur avec la commande `clear ip dhcp binding *`.

```
RT-01#clear ip dhcp binding *
```

> 5. Comment fonctionne la protection contre les serveurs DHCP illégitimes ?

Le switch se débarassera de tous les paquets DHCP OFFER/ACK provenant de ports autres que ceux qui ont été manuellement indiqués comme légitimes.

> 6. Quel est le rôle de la commande `no ip dhcp snooping information option` ?

Cette commande indique au switch de ne pas insérer ni accepter d'informations liées à l'Option 82 DHCP sur les ports untrusted. Cette option permet au switch de localiser l'origine physique de la requête, et ainsi de permettre au serveur DHCP de détecter plus facilement des tentatives de Starvation (cfr [L05](https://github.com/Sleeeee/t301-securite/wiki/L05-%E2%80%90-DHCP-Flooding)). Cependant, il est assez simple de forger des faux headers contenant des informations d'Option 82 malveillantes. Étant donné que cela pourrait nous donner un faux sens de sécurité, nous choisissons de désactiver cette option, et de complémenter la défense avec d'autres mesures (cfr suite).

> 7. Quel est le rôle de la commande `ip dhcp snooping limit rate` ?

Cette commande applique une limite de paquets DHCP qu'une interface peut accepter par seconde. Dans notre cas, c'est l'interface légitime (G3/3) qui est limitée. Cela veut donc dire que ce ne sera pas le trafic entrant (DISCOVER/REQUEST) qui sera limité, mais bien les réponses du serveur DHCP (OFFER/ACK). Il est également intéressant d'appliquer des limites aux interfaces untrusted, comme conseillé par Cisco ("The rate limit normally applies to untrusted interfaces.").

> 8. Analysez le résultat des commandes `sh ip dhcp snooping` et `sh ip dhcp snooping binding vlan 1`.

```
SW-01#sh ip dhcp snooping
Switch DHCP snooping is enabled
Switch DHCP gleaning is disabled
DHCP snooping is configured on following VLANs:
1
DHCP snooping is operational on following VLANs:
1
DHCP snooping is configured on the following L3 Interfaces:

Insertion of option 82 is disabled
   circuit-id default format: vlan-mod-port
   remote-id: 0c89.b2f8.0000 (MAC)
Option 82 on untrusted port is not allowed
Verification of hwaddr field is enabled
Verification of giaddr field is enabled
DHCP snooping trust/rate is configured on the following Interfaces:

Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet3/3         yes        yes             5
  Custom circuit-ids:
```

Cette commande nous affiche un résumé de la configuration du Snooping telle qu'effectuée précédemment. Nous y retrouvons entre autre l'activation sur le VLAN 1, la désactivation d'insertion d'informations relatives à l'Option 82 provenant de ports untrusted, ainsi que le statut trusted et la limitation du trafic de l'interface G3/3.

```
SW-01#sh ip dhcp snooping binding vlan 1
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  --------------------
02:42:E1:48:16:00   10.1.0.51        86338       dhcp-snooping   1     GigabitEthernet0/1
Total number of bindings: 1
```

L'activation du DHCP Snooping permet désormais au switch de détenir les informations relatives au bindings DHCP sur son segment réseau. Puisque le switch fait confiance à RT-01, il peut maintenant être certain que les adresses fournies sont légitimes. Il lui suffit maintenant de consulter cette table pour vérifier l'authenticité de la provenance d'une adresse IP, et rejeter les trames illégitimes (IP Spoofing).

> 9. Quelles sont les limitations de cette technique ?

Bien que le segment réseau soit maintenant protégé contre la mise en place de serveurs DHCP malveillants comme ROGUE-01, il est toujours possible d'effectuer des attaques de DHCP Starvation, puisque le Snooping ne nous offre aucune protection contre les requêtes DISCOVER. Nous pouvons donc à nouveau employer `yersinia` afin de lier toutes les adresses du pool DHCP de RT-01 et effectuer un déni de service : 

```
RT-01# sh ip dhcp binding
Bindings from all pools not associated with VRF:
IP address          Client-ID/	 	    Lease expiration        Type
		    Hardware address/
		    User name
10.1.0.51           0102.42e1.4816.00       Mar 02 2002 12:00 AM    Automatic
10.1.0.52           5967.4a35.8373          Mar 01 2002 12:07 AM    Automatic
10.1.0.53           f31c.0f6d.76ff          Mar 01 2002 12:07 AM    Automatic
10.1.0.54           1b6b.2067.4521          Mar 01 2002 12:07 AM    Automatic
10.1.0.55           a0be.6911.1c1d          Mar 01 2002 12:07 AM    Automatic
...
10.1.0.95           fb71.4c67.3929          Mar 01 2002 12:09 AM    Automatic
10.1.0.96           159d.493a.e65a          Mar 01 2002 12:09 AM    Automatic
10.1.0.97           a574.6636.4c7f          Mar 01 2002 12:09 AM    Automatic
10.1.0.98           85f8.0b0a.91c7          Mar 01 2002 12:09 AM    Automatic
10.1.0.99           8968.4a19.495a          Mar 01 2002 12:09 AM    Automatic
```

> 10. Configurer DAI en vous basant sur l'exemple de la page précédente.

> 11. Quel est le rôle de chaque ligne ?

> 12. Désactivez et réactiver l'interface de SW-01 liée à RED-01 (G0/1).

> 13. Vérifiez la connectivité de RED-01. Que pouvez-vous en déduire ?

> 14. Autorisez la machine RED-01 (avec son IP fixe) en vous aidant de l'exemple ci-dessus.

> 15. Quel est le rôle de chaque ligne ?

> 16. Que pouvez-vous en déduire ?