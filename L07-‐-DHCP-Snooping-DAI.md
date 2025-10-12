## Schéma du réseau

<img width="924" height="503" alt="20251011_11h27m13s_grim" src="https://github.com/user-attachments/assets/9905cb65-148f-4c1c-8030-ae60eface341" />

## Fonctionnement

Le DHCP Snooping est une contre-mesure qui permet à un switch de refuser les réponses DHCP (OFFER/ACK) provenant de serveurs malveillants, en ne faisant confiance qu'aux ports explicitement spécifiés. Le switch conserve également une table reliant les adresses IP fournies par le serveur DHCP légitime à l'adresse MAC à l'origine de la requête. C'est sur cette table que se base DAI (Dynamic ARP Inspection), pour vérifier le contenu des trames ARP et ainsi protéger contre des tentatives de Spoofing. Il est également possible de créer des mappings statiques MAC-IP pour les hôtes dont l'adresse IP ne provient pas du serveur DHCP.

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

Bien que le segment réseau soit maintenant protégé contre la mise en place de serveurs DHCP malveillants comme ROGUE-01, il est toujours possible d'effectuer des attaques d'ARP Spoofing (cfr [L04](https://github.com/Sleeeee/t301-securite/wiki/L04-%E2%80%90-ARP-Cache-Poisoning)). Une contre-mesure supplémentaire nous permettant de résister à ce type d'attaque est la Dynamic ARP Inspection (DAI), qui se base sur le DHCP Snooping afin d'apporter de la sécurité en couche 2.

> 10. Configurer DAI en vous basant sur l'exemple de la page précédente.

```
SW-01(config)#ip arp inspection vlan 1
SW-01(config)#int G3/3
SW-01(config-if)#ip arp inspection trust
```

> 11. Quel est le rôle de chaque ligne ?

Ce bloc de commande indique initialement au switch d'inspecter les trames ARP circulant sur le VLAN 1. Ensuite, nous indiquons notre confiance envers l'interface reliée à RT-01, désactivant la DAI des trames sur cette interface. Sans cette option, le switch remarquerait que l'adresse IP de RT-01 ne figure pas dans sa table de DHCP Snooping (puisque l'IP de RT-01 est statique), et rejeterait ses trames ARP. Nous pourrions éventuellement utiliser une ACL ARP comme remplacement.

> 12. Désactivez et réactiver l'interface de SW-01 liée à RED-01 (G0/1).

> 13. Vérifiez la connectivité de RED-01. Que pouvez-vous en déduire ?

Toutes les trames originant de RED-01 sont rejetées par le switch. En effet, son adresse IP fixe (.100) ne provient pas du service DHCP de RT-01, ce qui cause le switch à ne pas faire confiance à RED-01. Nous observons aisément cela dans les logs du commutateur : 

```
*Oct 12 10:18:08.011: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Req) on Gi0/2, vlan 1.([0242.4d20.0f00/10.1.0.100/0000.0000.0000/10.1.0.254/10:18:07 UTC Sun Oct 12 2025])
*Oct 12 10:18:09.011: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Req) on Gi0/2, vlan 1.([0242.4d20.0f00/10.1.0.100/0000.0000.0000/10.1.0.254/10:18:08 UTC Sun Oct 12 2025])
*Oct 12 10:18:10.011: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Req) on Gi0/2, vlan 1.([0242.4d20.0f00/10.1.0.100/0000.0000.0000/10.1.0.254/10:18:09 UTC Sun Oct 12 2025])
```

> 14. Autorisez la machine RED-01 (avec son IP fixe) en vous aidant de l'exemple ci-dessus.

```
SW-01(config)#arp access-list VL1-MAC-ALLOWED
SW-01(config-arp-nacl)#permit ip host 10.1.0.100 mac host 0242.4d20.0f00
SW-01(config-arp-nacl)# exit
SW-01(config)# ip arp inspection filter VL1-MAC-ALLOWED vlan 1
```

> 15. Quel est le rôle de chaque ligne ?

Ce bloc de commandes définit une Access List ARP dans laquelle on autorise l'adresse 10.1.0.100 à émettre du trafic sur le réseau seulement si sa MAC est 02:42:4d:20:0f:00. La dernière ligne a pour objectif d'appliquer cette inspection statique des trames ARP selon les entrées de l'Access List sur le VLAN 1.

> 16. Que pouvez-vous en déduire ?

Par la création d'une ACL ARP, le réseau autorise la machine RED-01 à communiquer sur le réseau, avec la restriction d'utiliser uniquement la MAC spécifiée. Cette machine disposera donc d'une connectivité standard. Cependant, si cette machine venait à être compromise (comme il en est l'hypothèse dans cette situation), elle serait incapable de réaliser des attaques d'ARP Spoofing, même si le switch lui accorde sa confiance par le biais d'une entrée statique dans son Access List ARP. Nous pouvons le vérifier en exécutant `arpspoof` (cfr [L04](https://github.com/Sleeeee/t301-securite/wiki/L04-%E2%80%90-ARP-Cache-Poisoning)). Voici le résultat affiché par SW-01 : 

```
*Oct 12 12:31:11.024: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Res) on Gi0/2, vlan 1.([0242.4d20.0f00/10.1.0.254/0242.e148.1600/10.1.0.51/12:31:10 UTC Sun Oct 12 2025])
*Oct 12 12:31:11.024: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Res) on Gi0/2, vlan 1.([0242.4d20.0f00/10.1.0.51/0000.0000.0000/10.1.0.254/12:31:10 UTC Sun Oct 12 2025])
*Oct 12 12:31:13.024: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Res) on Gi0/2, vlan 1.([0242.4d20.0f00/10.1.0.254/0242.e148.1600/10.1.0.51/12:31:12 UTC Sun Oct 12 2025])
```

Lorsque RED-01 essaye d'indiquer à ses voisins qu'il est la passerelle par défaut, SW-01 inspecte sa table de Snooping et son ACL ARP, et conclut que la MAC 0242.4d20.0f00 ne correspond pas à l'IP qu'elle prétend détenir (10.1.0.254). Le commutateur va donc rejeter les trames, et donc protéger le réseau de cette attaque. Une capture Wireshark nous confirme qu'aucune trame ARP malveillante n'est transmise par les ports du switch.