# Home

Un exemple de rapport de troubleshooting est disponible [ici](https://github.com/EphecLLN/template-rapport-troubleshooting/wiki/Troubleshooting-DHCP)

Exercice de troubleshooting DNS numéro 1

## Troubleshooting DNS (1)

Auteur(s) : Cyril Schweicher

Date : 26-11-25

### 1. Bug Report
Pour information, nous sommes sur un OS Linux. Sur une machine GNS3. 

Les clients n’ont pas encore d’adresse IPv4, j’estime donc que le serveur dhcp n’est pas 
lancé, je vais donc exécuter la commande dhcpd -cf /etc/dhcp/dhcpd.conf. 

Effectivement, après avoir lancé un ip a sur les clients, ces derniers possèdent à présent 
une adresse IPv4. (exemple ci-dessous : 192.168.0.11) 

<img width="817" height="289" alt="image" src="https://github.com/user-attachments/assets/b2077a41-ab3b-4aa3-ad80-593e3d5b2257" />



Test de ping depuis client vers serveur puis vers serveur DNS publique (1.1.1.1) :  

Les deux clients peuvent ping chacun des serveurs, aucun problème à ce niveau-là. 

Chaque client peut aussi ping les serveurs DNS publique (1.1.1.1 et 8.8.8.8), pas de 
problème à ce niveau la non-plus.  

Il n’y a donc pas de problème au niveau de la configuration DHCP.


Je lance ensuite mon serveur DNS avec la commande service named start 

Test avec dig @192.168.0.2 www.google.com : 

Sur le client direction, j’ai bien une réponse mais il y’a un problème

<img width="595" height="324" alt="image" src="https://github.com/user-attachments/assets/2b3d3b56-f294-46fa-b4fd-77dd94a1c522" />


Le status de ma requête est refusé (status : REFUSED) et j’ai un warning qui me dit «WARNING : recursion requested but not available ». plus particulièrement au niveau de 
la récursivité. 

Même problème sur le client atelier 


### 2. Collecte des symptômes

Wireshark :

J’utilise Wireshark entre le client direction et le switch, puis je fais une demande de résolution DNS (dig @192.168.0.2 [www.google.com](http://www.google.com/)) depuis le client.

Dans ma trace Wireshark  : 

<img width="945" height="201" alt="image" src="https://github.com/user-attachments/assets/e947c974-5f96-4b11-b043-95f168f93140" />

La réponse DNS à été refusée

Idem sur la connexion entre client atelier et switch.

Netstat sur le serveur dhcp :

Aucun problème, UDP écoute bien sur le port 67 et le service dhcp est actif :

<img width="945" height="164" alt="image" src="https://github.com/user-attachments/assets/81c4e998-40f5-434a-b495-52e9f0af297c" />

Netstat sur le résolveur :

<img width="945" height="157" alt="image" src="https://github.com/user-attachments/assets/7376a2cc-61f4-40ce-aeb7-99fa85c822b5" />

Le service named écoute bien sur le port 53, aucun problème à ce niveau la non plus.


### 3. Identification et description du problème

Consultation du fichier named.conf sur le résolveur et utilisation de named-checkconf pour voir s’il y a un problème au niveau de la configuration :
 
<img width="359" height="474" alt="image" src="https://github.com/user-attachments/assets/4574174f-5a84-4316-b88e-a50f4b3e5ccb" />

On voit dans la configuration named.conf qu’il y’a une erreur majeure. Dans le allow-recursion, j’ai 2 IPv4, 127.0.0.1 et 192.168.1.0 qui correspond au réseau global de mon système. Cependant, mon réseau global n’est pas 192.168.1.0 mais 192.168.0.0


### 4. Proposition de solution

Pour corriger cette erreur, il faut que j’aille modifier le fichier de configuration named.conf qui se trouve à l’emplacement /etc/bind/named.conf.

Pour modifier ce fichier, j’utilise la commande nano /etc/bind/named.conf, ensuite je modifie la mauvaise adresse IPv4 (192.168.1.0) en celle de mon réseau global (192.168.0.0) puis j’enregistre le fichier avec un ctrl+x puis save modified buffer (yes)

Je dois ensuite redémarrer mon service named avec la commande service named restart. Cela va appliquer la nouvelle configuration sur mon système.

Je peux ensuite refaire une requête dig sur un de mes clients pour voir si le service fonctionne correctement. 

<img width="617" height="398" alt="image" src="https://github.com/user-attachments/assets/5bd72c16-9e40-4055-ae3c-6a56368fae91" />

J’obtiens bien ma réponse et le serveur DNS fonctionne correctement à présent.

