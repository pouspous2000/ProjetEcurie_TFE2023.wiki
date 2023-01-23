# 1. RGPD

Dans mon projet, à la création d'un compte client/administrateur/employé, leurs données personnelles sont enregistrées dans la base de données afin de lui permettre d’accéder aux différents services du site. Lorsque les profils sont supprimés, les informations sont supprimées également (sauf les factures générés durant cette période afin d'assurer un historique de facturation) 

## Quelles sont les données utilisées nécessaire à la création d'un compte ?

* Nom et prénom de la personne 
* Nom et prénom de la personne facturable
* Numéro de téléphone 
* Adresse mail
* Adresse de facturation 

**Q**: _Peut-on retrouver la personne physique avec les informations contenues dans la base de données ?_ Oui. 
**Q** : _Qu’allons-nous faire pour y remédier ? _ Les informations seront chiffrées dans les bases de données et passées sous forme d’id. De cette manière même si une base de données fuite, il n’y aura pas suffisamment d’information pour retrouver une personne.

## La sauvegarde des données personnelles doit être limité dans le temps

La durée de conservation des données s’étend pendant toute la durée d'activité du compte. Lors de la suppression du compte, les informations sont supprimées de la base de données. 

## Le droit à l'oubli

Le droit à l’oublie ne peut être appliqué dans le cas d’un client, patron ou employé que si ils suppriment leur compte. 

## Le droit d'obtenir l'accès aux données personnelles

Toutes les données personnelles du client, de l'employé et de l'administrateur sont réunis dans leurs comptes personnels et peuvent être consultées, modifiés ou supprimées (si elles ne sont pas nécessaire à la création du compte).  

## Le droit de s'opposer au traitement des données personnelles à des fins de prospection

Il n’y a pas de prospections mise en place.

# 2. Conditions d'utilisations 

Grâce au site [rocketlawyer](https://www.rocketlawyer.com/fr/fr/document/cgv?gclid=Cj0KCQiA_bieBhDSARIsADU4zLdWRy_bSnfT7oxzqrgPBPdBzETvM3imhIe1lGH3hS3GsNdItBlJ8dkaAkxnEALw_wcB) il est possible de générer rapidement les conditions générales d'utilisation du site.

# 3. Sécurité (A compléter selon le déroulement du projet) 



  
  * <u>Les en-têtes de sécurité HTTP</u> :
Ils permettent d'indiquer au navigateur comment se comporter lorsqu'il traite le contenu d'un site Web.  

  * <u>Réduire les dépendances</u> :
Il est recommandé de supprimer les dépendances inutiles. La surveillance et la mise à jour continues des versions du framework, des bibliothèques et des autres, ainsi que la création de correctifs de sécurité pour les anciennes versions des dépendances, doivent être une priorité.  
    * <u>Hashage des mots de passe</u> :
Dans le cadre de la connexion, nous avons utilisé un hashage sur les mots de passe. Pour faire ceci, nous avons utilisé bcrypt.
    * <u>TLS</u> :
Le protocole TLS, également nommé SSL/TLS, a introduit le chiffrement des contenus envoyés. Pour s’en tenir à la comparaison mentionnée ci-dessus, ce chiffrement correspond à une enveloppe scellée que seul le destinataire légitime peut ouvrir. 
TLS signifie Transport Layer Security , c’est-à-dire sécurité de la couche de transport. Ce terme fait référence à la couche de transport du modèle TCP/IP. Le protocole TLS permet de chiffrer les flux de données sur Internet afin que ces données ne puissent être lues que par les destinataires autorisés
   
  * <u>Protéger les informations sensibles</u> : 
Chiffrer toutes les données et utiliser un stockage sécurisé pour les informations d’identification. Examiner les rôles et les autorisations accordées aux utilisateurs, aux tiers et aux fonctions de l’application.

  * <u>Utiliser des passerelles API</u> : 
Une façon d’empêcher l’injection de données dans les applications serverless est de séparer les données des fonctions en utilisant des passerelles API. Cela réduit les attaques en fournissant plusieurs contrôles de sécurité à l’aide d’un proxy inverse.
    * <u>Mise en place d'un reverse proxy</u> :
Un reverse-proxy est un intermédiaire de communication réseau permettant de transmettre une requête au serveur cible en fonction du nom de domaine de cette requête.
   




