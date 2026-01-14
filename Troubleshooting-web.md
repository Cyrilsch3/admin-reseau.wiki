# Troubleshooting-web-situation-1 

Auteur(s) : Cyril Schweicher

Date : 14-01-26

Usage de l'IA : Non

Enoncé : 

L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même! . Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème ?

# 1.Bug report

**Avant de commencer, je démarre mon serveur dhcp et mon serveur dns, mon soa, mon serveur web et mon serveur mail**

Démarrage de dhcp avec : dhcpd -cf /etc/dhcp/dhcpd.conf --> succès

Démarrage de resolver avec : named -g --> succès

Démarrage du soa avec :  named -g --> succès

Démarrage service web avec : mkdir /etc/apache2/mods-enabled puis a2enmod mpm_prefork puis a2enmod authz_core et finalement service apache2 restart
--> succès

Démarrage service mail avec : service postfix start --> succès

## 2.Collecte des symptômes 


**Ip a**

On vérifie que nos clients possèdent bien une adresse ip grâce au dhcp.

<img width="945" height="335" alt="image" src="https://github.com/user-attachments/assets/65eb5de3-c554-4e30-952c-2d27987a883a" />


**Utilisation de ping :**

Ping [www.google.com](http://www.google.com/)

Pour tester l’accès vers internet : 

<img width="945" height="231" alt="image" src="https://github.com/user-attachments/assets/dbcace41-8f2a-4c9c-bbeb-f36b660cc55a" />

<img width="945" height="121" alt="image" src="https://github.com/user-attachments/assets/8810a5ff-e6c6-4b81-ba7f-ce9d9e065b68" />

Je teste la connectivité vers [www.woodytoys.lab](http://www.woodytoys.lab/) : 

<img width="945" height="168" alt="image" src="https://github.com/user-attachments/assets/bed71c80-28e0-45f6-b906-b3eab5abccdf" />


**Utilisation de dig :**

Test de connectivité avec dig vers woodytoys.lab : 

<img width="945" height="584" alt="image" src="https://github.com/user-attachments/assets/a37e51a5-e2e6-48eb-b117-e10f6e5eeeb1" />

**Utilisation de netstat :**

Netstat -nltp sur le serveur web :

<img width="945" height="233" alt="image" src="https://github.com/user-attachments/assets/7829bde2-39e2-4c5b-b74c-8181d6a25d66" />

Le port 8000 ne devrait pas être là, le fait qu’il soi la fait qu’un user devra automatiquement encoder le port 8000 à la fin de sont lien web pour que celui-ci s’ouvre.


**Utilisation de links :**

Links vers [www.woodytoys.lab](http://www.woodytoys.lab/) : 

<img width="945" height="215" alt="image" src="https://github.com/user-attachments/assets/7d731672-4bc4-453b-a38f-1fe33cf04426" />

Links vers blog.woodytoys.lab : 

<img width="945" height="203" alt="image" src="https://github.com/user-attachments/assets/5e4ee397-f2c3-4cd1-9e08-fbb017b33426" />

On est ramené à la même page que la page http://www.woodytoys.lab/. C’est problématique !

## 3. Identification et correction du problème 

Pour avoir accès à la page blog.woodytoys.lab, on doit mentionner le port 8000 que l’on à dans notre netstat -nltp. Quand on entre le links http://blog.woodytoys.lab:8000/, on obtient :

<img width="945" height="145" alt="image" src="https://github.com/user-attachments/assets/ecc0d741-7318-464f-997f-bfaaaf2dbdbe" />

On obtient la bonne page mais c’est problématique du côté client car celui-ci ne devrait pas devoir écrire le port 8000 pour que la bonne page s’ouvre.

## 4. Résolution du problème

Le problème vient donc de la configuration du site woodytoys.lab. On va donc aller corriger ce fichier : 

<img width="945" height="340" alt="image" src="https://github.com/user-attachments/assets/0b18d9a6-adff-4e92-a8bc-256511f33bca" />

On voit que le VirtualHost utilise le port 8000, il devrait cependant utiliser le port 80. On va donc corriger cela :

<img width="945" height="326" alt="image" src="https://github.com/user-attachments/assets/04ed12b0-3b37-40d9-aef4-e7c2881147bb" />

On restart ensuite le service apache2

Puis quand on fait links http://blog.woodytoys.lab/ sur un client, on obtient à présent la bonne page 

<img width="866" height="281" alt="image" src="https://github.com/user-attachments/assets/b377c50b-c078-4ce2-b840-03f06f2afd59" />

Comme le blog était configuré sur le port 8000, Apache ne le trouvait pas dans la liste des sites disponibles pour le port 80.
