# Troubleshooting-dhcp-1 

Auteur(s) : Cyril Schweicher

Date : 14-01-26

Usage de l'IA : Non

Enoncé : 

Depuis peu, les employés et la direction de WoodyToys se plaignent de ne plus pouvoir 
consulter Internet.  Vous savez qu'un consultant extérieur est venu travailler sur le 
serveur DHCP récemment, et soupçonnez donc que le problème vient de là.  Pourrez
vous trouver l'erreur sans consulter la config DHCP ?

## 1. Bug report 

Circonstance du bug :
 
Les employés signalent que depuis qu’un consultant extérieur est venu travailler sur le 
serveur DHCP, ils n’arrivent pas à accéder à Internet. 

Bug observé : 

Impossible depuis un client, d’accéder à internet 

Résultat attendu : 

Le serveur dhcp dervrait permettre au client d’accéder à internet

## 2. Collecte des symptômes
 
Je vais commencer par lancer le service dhcp via la commande dhcpd -cf 
/etc/dhcp/dhcpd.conf 

Je lance aussi mon resolver avec la commande service named start 
Netstat -nltpu :  

On vérifie si le service est bien actif sur le serveur dhcp 

Sur le serveur : 

<img width="945" height="169" alt="image" src="https://github.com/user-attachments/assets/aea7541a-2f63-4dec-9711-25277c3a9b1b" />

**Ip a :**

J’obtiens bien une ip sur mes deux clients après avoir lancé le service 

Sur direction : 

<img width="945" height="360" alt="image" src="https://github.com/user-attachments/assets/046238c6-9c29-48ff-a9e6-50f21415790d" />

Et sur atelier : 

<img width="945" height="335" alt="image" src="https://github.com/user-attachments/assets/6b25cb2b-938a-49b8-872c-05222917a9bd" />

**Ping vers le serveur dhcp depuis client et visualisation sur Wireshark : **

Je regarde ensuite si j’obtiens bien une ip sur mes clients après avoir lancé le service 

<img width="945" height="282" alt="image" src="https://github.com/user-attachments/assets/64c16924-295c-4953-bf04-a8a96dadf85b" />

<img width="945" height="128" alt="image" src="https://github.com/user-attachments/assets/bbc0a639-d350-45e0-b300-b0490b92884b" />

**Ping vers google.com depuis un client :**

<img width="945" height="71" alt="image" src="https://github.com/user-attachments/assets/ace17378-82d0-45c4-b76a-7d8527d6d054" />

**Dig depuis un client vers google :**

<img width="945" height="603" alt="image" src="https://github.com/user-attachments/assets/4d02111a-0db0-44ef-94cc-f9c37a0ef2d2" />

**Conclusion collecte symptômes :**

Ce qui fonctionne :

* Les services dhcp et dns fonctionnent. 
* J’obtiens bien des ip sur mes clients
* Mon resolver vers google fonctionne
* Je peux ping mon server dhcp et mon resolver depuis les clients

Ce qui ne va pas : 

* Je ne peux pas faire des requêtes depuis un client vers google. 

## 3.Identification et description du problème

**Indices **:

* Depuis mon resolver, je peux faire une requêtes vers [www.google.com](http://www.google.com/) mais depuis mes clients je ne peux pas

Hypothèse :

Il doit y avoir une erreur dans la configuration dhcp qui redirige mes clients vers mon resolver.

Vérification de l’hypothèse dans la configuration de mon service dhcp (/etc/dhcp/dhcpd.conf) :

<img width="783" height="370" alt="image" src="https://github.com/user-attachments/assets/54149cf2-15c9-4a3d-9b0e-7c780147c117" />

On voit bien que l’ip attribuée à mon resolver est la 192.168.0.1

Cependant, cette ip appartient à mon serveur dhcp et celle de mon resolver est la 192.168.0.2

Solution : remplacer l’ip 192.168.0.1 par 192.168.0.2

## 4.Résolution du problème

Je vais donc remplacer l’ip 192.168.0.1 par 192.168.0.2 dans mon fichier /etc/dhcp/dhcpd.conf

<img width="742" height="383" alt="image" src="https://github.com/user-attachments/assets/e9a0217b-e655-454d-9ecd-98b21aef6273" />

Je redémarre à présent mon service dhcp et j’attribue un nouveau bail à mes clients en suivant la nouvelle configuration dhcp.

Je test à présent un nouveau ping vers google.com une fois que le problème est résolu :

Je redémarre à présent mon service dhcp et j’attribue un nouveau bail à mes clients en suivant la nouvelle configuration dhcp.

Je test à présent un nouveau ping vers google.com une fois que le problème est résolu :

<img width="945" height="291" alt="image" src="https://github.com/user-attachments/assets/975f4dd8-ba60-4884-851f-070b2e5922eb" />

Le ping est un succès, mes clients peuvent de nouveau avoir accès à internet.


