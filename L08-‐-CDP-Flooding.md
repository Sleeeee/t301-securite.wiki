## Schéma du réseau

<img width="924" height="503" alt="20251011_11h27m13s_grim" src="https://github.com/user-attachments/assets/16411b8a-62e9-4756-9372-339987648b88" />

## Fonctionnement

## Questions

> 1. Vérifiez la connectivité de RED-01 en générant du trafic vers Internet.

```
root@RED-01:~# ping linux.org
PING linux.org (104.26.15.72) 56(84) bytes of data.
64 bytes from 104.26.15.72: icmp_seq=2 ttl=56 time=33.9 ms
64 bytes from 104.26.15.72: icmp_seq=3 ttl=56 time=34.0 ms
64 bytes from 104.26.15.72: icmp_seq=4 ttl=56 time=35.4 ms
64 bytes from 104.26.15.72: icmp_seq=5 ttl=56 time=35.2 ms
```

> 2. Lancez une capture Wireshark sur le lien du conteneur RED-01.

> 3. En utilisant yersinia (via le mode CDP) envoyez une trame CDP et attendez quelques instants.

La capture nous affiche l'envoi de la trame CDP dans un premier temps, et quelques secondes plus tard arrive la réponse provenant de SW-01. Voici leurs contenu : 

Trame malveillante envoyée par RED-01            |  Trame légitime envoyée par SW-01
:-------------------------:|:-------------------------:
<img width="229" height="73" alt="20251012_15h40m24s_grim" src="https://github.com/user-attachments/assets/3389991a-1094-471d-bbb3-9f6e526d8e69" /> | <img width="753" height="492" alt="20251012_15h44m49s_grim" src="https://github.com/user-attachments/assets/bd84434c-e3f3-47a6-809d-4a9f9ce18681" />

> 4. Que pouvez-vous déduire des informations ?

> 5. Réalisez une attaque de type CDP flooding.

> 6. Que pouvez-vous déduire des commandes show processes cpu history et sh cdp neighbors?

> 7. Quelles sont les limitations de cette technique ?

> 8. Quel type d'attaque est réalisé ici ?

> 9. Comment se protéger ?