# Troubleshooting : DNS
## Prérequis
Avant de commencer à analyser les différentes situations, il est nécessaire de démarrer les serveurs DNS et DHCP sur les machines concernées. Voici les commandes à exécuter :
### Démarrer le serveur DNS
utiliser la commande **named -g** en console
### Démarrer le serveur DHCP
utiliser la commande **dhcpd -cf /etc/dhcp/dhcpd.conf** en console  
Une fois les serveurs lancés, nous pouvons rechercher les problèmes et les résoudre pour chaque situation.
## Situation 1
### Identification du problème
Pour cette première situation, j'ai testé le système en utilisant des commandes ping dans la console du directeur :

- Ping vers www.google.com : Échec avec une erreur de résolution de nom.
- Ping vers www.woodytoys.lab : Échec également avec une erreur de résolution de nom.
- Ping vers 1.1.1.1 : Fonctionne parfaitement.
Ces résultats indiquent que la connectivité réseau est bonne, mais qu'il y a un problème de résolution DNS. 
![vmware_d1xxGjRtKm](https://github.com/user-attachments/assets/fb7711c5-f76c-4102-868b-0efb87d60c2c)
### Collecte des symptômes  
Outils utilisés
- **Ping** : Utilisé sur la machine du directeur pour vérifier la résolution des noms de domaine.
- **Affichage de fichiers systèmes** : J'ai vérifié le fichier de configuration named.conf sur le serveur DNS.  
Connexion au serveur résolveur et navigation vers le répertoire /etc/bind/.  
![Mx2UVvtYbd](https://github.com/user-attachments/assets/9e08b906-b278-45e5-89ed-300ec3208955)  
Ouverture et analyse du fichier named.conf :
- Une adresse IP incorrecte **192.168.1.0/24** a été détectée dans la section allow-recursion.
- Modification effectuée pour utiliser **192.168.0.0/24**. 
![vmware_rdI8ri5XUU](https://github.com/user-attachments/assets/e76e495b-d571-4592-bc99-1f4ce5ad5eb2)
### Description du problème
L’erreur provenait de la configuration de la section allow-recursion dans le fichier named.conf. La mauvaise adresse IP empêchait la résolution des noms de domaine sur le réseau autorisé.
### Proposition de solution
- Modification du fichier named.conf pour corriger l’adresse IP.
- Sauvegarde des modifications (Ctrl+O, puis Ctrl+X).
- Relance du service DNS (named -g) 
### Validation 
De retour sur la console du directeur, j’ai refait les tests ping :    
- Ping vers www.google.com : Réussi.    
- Ping vers www.woodytoys.lab : Réussi.   
Le problème de résolution DNS est désormais corrigé, et tout fonctionne comme attendu.   
![vmware_B6l9s9bs7K](https://github.com/user-attachments/assets/36703f3d-11f1-45d6-bf07-6bd4376bbf34)
 
### Conclusion
Ce problème provenait d’une mauvaise configuration dans le fichier named.conf, où une adresse IP incorrecte était définie dans la section allow-recursion. Après avoir corrigé cette adresse et redémarré le service DNS, la résolution des noms de domaine est redevenue fonctionnelle.  
## Situation 2
### Identification du problème
Dans cette situation, j'ai testé le ping depuis la console du directeur :
Ping vers www.woodytoys.lab : Échec avec l'erreur Name or service not known.
Ping vers 1.1.1.1 et www.google.com : Fonctionnels.
Cela indique un problème spécifique au domaine woodytoys.lab.
![vmware_Zx9neigZ0x](https://github.com/user-attachments/assets/eab3e302-2b91-4832-b7a7-240a2c5df6e9)

### Collecte des symptômes
Outils utilisés
- Ping : Vérification de la résolution des noms de domaine sur le directeur.
- netstat : Vérification des ports écoutés par le service DNS sur le serveur SOA.
- Affichage de fichiers systèmes : Analyse du fichier named.conf pour corriger la configuration. 
Commandes et résultats:  
netstat -nltpu
![vmware_SblKLoDD2T](https://github.com/user-attachments/assets/4164a352-711f-41ea-8f73-87eb4b8227e7)
Comme on peut le voir, l’adresse réseau 192.168.x.x n’était pas configurée pour écouter.
Analyse et modification du fichier named.conf :
- La directive listen-on était limitée à 127.0.0.1.
- Je l’ai modifiée pour écouter sur toutes les interfaces avec any.
![vmware_YZ9e3KKfeO](https://github.com/user-attachments/assets/a17e48f1-c9fe-4bd6-b744-1edd3388b7be)
### Description du problème
Le problème venait de la directive listen-on dans le fichier named.conf, qui était limitée à l’adresse locale 127.0.0.1. Cela empêchait le serveur DNS d’écouter les requêtes provenant d’autres adresses du réseau.
### Proposition de solution
- Modification de la directive listen-on pour utiliser any.
- Sauvegarde des modifications (Ctrl+O, puis Ctrl+X).
- Relance du service DNS 
### Validation
Après avoir appliqué les modifications, je retourne dans la console du directeur pour vérifier si le problème est résolu. Je refais un ping vers www.woodytoys.lab  
- Ping vers www.woodytoys.lab : Réussi, avec des réponses obtenues.  
![PVa6wtg8Ha](https://github.com/user-attachments/assets/19965aa7-a9c3-442e-9520-1b686c1468de)
Le problème est maintenant corrigé, et le domaine woodytoys.lab est accessible.  
### Conclusion
Le problème provenait de la configuration du fichier named.conf, où la directive listen-on était limitée à 127.0.0.1. En la changeant pour any et en redémarrant le service DNS, le serveur a commencé à écouter sur toutes les interfaces réseau, ce qui a permis de résoudre le problème.
## Situation 3
### Identification du problème
Pour commencer, j'ai effectué un test de ping sur le client direction.  

- Ping vers www.woodytoys.lab : Échec avec l'erreur Name or service not known.
- Requête DNS inversée avec dig : Échec également (le SOA ne répond pas correctement).  
Ces symptômes montrent que le client ne peut pas joindre le domaine woodytoys.lab, ni effectuer de requêtes DNS inversées. Cela indique un problème potentiel soit avec le SOA lui-même, soit avec la configuration des zones du résolveur.
![vmware_4LIh8Logdf](https://github.com/user-attachments/assets/d62e7849-79cb-4e9e-b5f5-18d96b4cebc0)
### Collecte des symptômes
Outils utilisés
- Ping : Vérification de la résolution des noms de domaine sur le client direction.
- dig : Vérification des requêtes DNS inversées pour confirmer le problème avec le SOA.
- Affichage de fichiers systèmes : Vérification des zones dans le fichier named.conf sur le résolveur.
Test de résolution directe et inverse depuis le client direction  
Vérification du fichier named.conf sur le résolveur :  
En analysant ce fichier, j’ai remarqué que les zones nécessaires (woodytoys.lab et la zone inverse 0.168.192.in-addr.arpa) n’étaient pas créées. Cela empêche le résolveur de communiquer correctement avec le SOA.
![vmware_3g1xECtuzF](https://github.com/user-attachments/assets/e90434bb-4d62-4e80-ba0c-26e9f9a1035d)
### Description du problème
Le problème venait de deux points majeurs  
- Les zones nécessaires pour joindre le SOA (woodytoys.lab et 0.168.192.in-addr.arpa) n’étaient pas définies dans le fichier named.conf du résolveur.
- Sans ces zones, le résolveur ne pouvait pas relayer correctement les requêtes DNS au SOA.
### Proposition de solution
- Modifier le fichier named.conf sur le résolveur pour ajouter les zone
- Sauvegarder et redémarrer le service DNS 
### Validation
Une fois les modifications appliquées, j’ai refait les tests sur le client direction :  
- Ping vers www.woodytoys.lab: Réussi.
- Requête DNS inversée (dig) : Réussie.
![2UEO5wbe4l](https://github.com/user-attachments/assets/fe593ce9-7523-4aea-9bcd-b791fd9a77bc)
### Conclusion
Le problème venait de l’absence de zones définies dans le fichier named.conf sur le résolveur. Cela empêchait toute communication avec le SOA. Après avoir ajouté les zones manquantes et redémarré le service DNS, la résolution directe et inversée fonctionne désormais correctement.

