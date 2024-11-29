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
## Situation 2
### Ping
Pour cette situation, j'ai commencé par tester le ping depuis la console du directeur.   

- **Ping vers www.woodytoys.lab** : Échec avec l'erreur `Name or service not known`.  
- **Ping vers 1.1.1.1** et **www.google.com** : Fonctionnels.  
Cela indique un problème spécifique au domaine `woodytoys.lab`. Je décide donc d'investiguer côté serveur DNS (`SOA`).  
![vmware_Zx9neigZ0x](https://github.com/user-attachments/assets/eab3e302-2b91-4832-b7a7-240a2c5df6e9)

### Recherche du problème
Je vérifie les ports écoutés par le service avec **netstat -nltpu**  
![vmware_SblKLoDD2T](https://github.com/user-attachments/assets/4164a352-711f-41ea-8f73-87eb4b8227e7)
Comme on peut le voir dans les résultats, l’adresse 192.168.x.x n’apparaît pas, ce qui confirme que le serveur DNS n’écoute pas sur l’adresse réseau appropriée.    
Je me rends dans le fichier de configuration named.conf situé dans /etc/bind/
En analysant le fichier, je remarque que la directive listen-on n’est pas configurée sur any. Je la modifie pour permettre au serveur d’écouter sur toutes les interfaces.  
![vmware_YZ9e3KKfeO](https://github.com/user-attachments/assets/a17e48f1-c9fe-4bd6-b744-1edd3388b7be)
Une fois la modification effectuée, je sauvegarde le fichier (Ctrl+O, puis Ctrl+X) et relance le service DNS  
### Validation
Après avoir appliqué les modifications, je retourne dans la console du directeur pour vérifier si le problème est résolu. Je refais un ping vers www.woodytoys.lab  
- Ping vers www.woodytoys.lab : Réussi, avec des réponses obtenues.  
![PVa6wtg8Ha](https://github.com/user-attachments/assets/19965aa7-a9c3-442e-9520-1b686c1468de)
Le problème est maintenant corrigé, et le domaine woodytoys.lab est accessible.  
### Conclusion
Le problème provenait de la configuration du fichier named.conf, où la directive listen-on était limitée à 127.0.0.1. En la changeant pour any et en redémarrant le service DNS, le serveur a commencé à écouter sur toutes les interfaces réseau, ce qui a permis de résoudre le problème.