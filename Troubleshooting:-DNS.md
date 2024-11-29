# Troubleshooting : DNS
## Prérequis
Avant de commencer à analyser les différentes situations, il est nécessaire de démarrer les serveurs DNS et DHCP sur les machines concernées. Voici les commandes à exécuter :  
### Démarrer le serveur DNS
utiliser la commande **named -g** en console
### Démarrer le serveur DHCP
utiliser la commande **dhcpd -cf /etc/dhcp/dhcpd.conf** en console  
Une fois les serveurs lancés, nous pouvons rechercher les problèmes et les résoudre pour chaque situation.
## Situation 1
### Ping
Pour cette première situation, j'ai commencé par tester le système en utilisant des commandes ping dans la console du directeur.
- Le ping vers [www.google.com](http://www.google.com/) ne fonctionne pas (erreur de résolution de nom).  
- Le ping vers [www.woodytoys.lab](http://www.woodytoys.lab/) ne fonctionne pas non plus.  
- Cependant, le ping vers 1.1.1.1 fonctionne parfaitement.  
Cela signifie que la connectivité réseau est bonne, mais qu'il y a un problème de résolution DNS, probablement côté résolveur.  
![vmware_d1xxGjRtKm](https://github.com/user-attachments/assets/fb7711c5-f76c-4102-868b-0efb87d60c2c)
### Recherche du problème  
Je me suis connecté à la console du résolveur.  
Ensuite, je me suis déplacé dans le répertoire contenant les configurations du serveur DNS avec la commande :  
![Mx2UVvtYbd](https://github.com/user-attachments/assets/9e08b906-b278-45e5-89ed-300ec3208955)  
J’ai ouvert le fichier named.conf pour analyser la configuration DNS  
En vérifiant la section allow-recursion, j’ai remarqué une adresse IP incorrecte configurée pour le réseau autorisé  
L’adresse 192.168.1.0/24 n’était pas correcte.  
Elle a été remplacée par 192.168.0.0/24.  
![vmware_rdI8ri5XUU](https://github.com/user-attachments/assets/e76e495b-d571-4592-bc99-1f4ce5ad5eb2)
Après avoir effectué cette modification, j’ai sauvegardé le fichier (Ctrl+O) et quitté l’éditeur (Ctrl+X).  
J’ai redémarré le service DNS (named -g)  
### Validation
De retour sur la console du directeur, j’ai refait les tests ping :  
- Ping vers [www.google.com](http://www.google.com/) : Réussi.  
- Ping vers [www.woodytoys.lab](http://www.woodytoys.lab/) : Réussi.  
Le problème de résolution DNS est désormais corrigé, et tout fonctionne comme attendu. 
![vmware_B6l9s9bs7K](https://github.com/user-attachments/assets/36703f3d-11f1-45d6-bf07-6bd4376bbf34)
 
### Conclusion
Ce problème provenait d’une mauvaise configuration dans le fichier named.conf, où une adresse IP incorrecte était définie dans la section allow-recursion. Après avoir corrigé cette adresse et redémarré le service DNS, la résolution des noms de domaine est redevenue fonctionnelle.
