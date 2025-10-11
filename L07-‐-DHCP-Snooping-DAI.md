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

> 4. Libérez les baux dhcp du routeur avec la commande clear ip dhcp binding *.

```
RT-01#clear ip dhcp binding *
```

> 5. Comment fonctionne la protection contre les serveurs DHCP illégitimes ?

Le switch se débarassera de tous les paquets DHCP OFFER/ACK provenant de ports autres que ceux qui ont été manuellement indiqués comme légitimes.

> 6. Quel est le rôle de la commande no ip dhcp snooping information option ?

> 7. Quel est le rôle de la commande ip dhcp snooping limit rate ?

> 8. Analysez le résultat des commandes sh ip dhcp snooping et sh ip dhcp snooping
binding vlan 1.

> 9. Quelles sont les limitations de cette technique ?

> 10. Configurer DAI en vous basant sur l'exemple de la page précédente.

> 11. Quel est le rôle de chaque ligne ?

> 12. Désactivez et réactiver l'interface de SW-01 liée à RED-01 (G0/1).

> 13. Vérifiez la connectivité de RED-01. Que pouvez-vous en déduire ?

> 14. Autorisez la machine RED-01 (avec son IP fixe) en vous aidant de l'exemple ci-dessus.

> 15. Quel est le rôle de chaque ligne ?

> 16. Que pouvez-vous en déduire ?