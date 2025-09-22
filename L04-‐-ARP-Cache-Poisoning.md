## Schéma du réseau

<img width="698" height="358" alt="20250922_10h25m03s_grim" src="https://github.com/user-attachments/assets/86a93df7-e935-4d28-8335-9de9554213a7" />

Comme représenté sur ce schéma, le réseau employé dans le cadre de ce labo simule un réseau local simple, connectant une machine utilisateur à Internet. Une machine malveillante (Red) est parvenue à accéder au réseau local par le biais du switch. Les configurations des dispositifs sont disponibles ici.

## Fonctionnement



## Questions

> 1. Vérifiez la connectivité de IT-01 et de RED-01 en générant du trafic vers Internet.

```
root@IT-01:~# ping linux.org
PING linux.org (172.67.73.26) 56(84) bytes of data.
64 bytes from 172.67.73.26: icmp_seq=2 ttl=55 time=22.9 ms
64 bytes from 172.67.73.26: icmp_seq=3 ttl=55 time=83.6 ms
64 bytes from 172.67.73.26: icmp_seq=4 ttl=55 time=33.1 ms
64 bytes from 172.67.73.26: icmp_seq=5 ttl=55 time=93.8 ms
```

```
root@Red-01:~# ping linux.org 
PING linux.org (172.67.73.26) 56(84) bytes of data.
64 bytes from 172.67.73.26: icmp_seq=2 ttl=55 time=27.7 ms
64 bytes from 172.67.73.26: icmp_seq=3 ttl=55 time=16.9 ms
64 bytes from 172.67.73.26: icmp_seq=4 ttl=55 time=27.2 ms
64 bytes from 172.67.73.26: icmp_seq=5 ttl=55 time=59.1 ms
```

> 2. Affichez et analysez les tables arp de IT-01, RED-01 et de RT-01.

```
root@IT-01:~# ip neighbor
10.1.0.254 dev eth0 lladdr c2:01:16:4c:00:00 REACHABLE
```

```
root@Red-01:~# ip neighbor
10.1.0.254 dev eth0 lladdr c2:01:16:4c:00:00 REACHABLE
```

```
RT-01#sh arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  10.1.0.1                1   0242.32bb.4400  ARPA   FastEthernet0/0
Internet  10.1.0.100              4   0242.399e.d200  ARPA   FastEthernet0/0
Internet  10.1.0.254              -   c201.164c.0000  ARPA   FastEthernet0/0
Internet  192.168.122.1           1   5254.0031.25ff  ARPA   FastEthernet0/1
Internet  192.168.122.50          -   c201.164c.0001  ARPA   FastEthernet0/1
```

> 3. Dans un fonctionnement standard quel trafic peut être intercepté par un terminal ?

Dans cette configuration, un terminal est supposé ne recevoir que les trames qui lui sont adressées en couche 2. Le switch dispose des adresses MAC de tous les endpoints qui lui sont connectés, et il a pour objectif de forwarder les trames uniquement vers les destinataires. Un terminal pourra intercepter uniquement les trames qui sont destinées à son adresse MAC (à moins qu'il s'agisse d'un broadcast ou multicast).

> 4. Activez l’IPv4 forwarding sur IT-01.



> 5. Utilisez arpspoof sur RED-01 pour intercepter le trafic entre IT-01 et RT-01.



> 6. Comparez les deux types d’empoisonnement.



> 7. Quelles sont les limitations de cette technique ?



> 8. Quel type d'attaque est réalisé ici ?



> 9. Comment se protéger ?