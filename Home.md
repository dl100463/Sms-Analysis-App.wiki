# Wiki du projet Sms-Analysis-App

## Présentation du projet

Nom 1 : Loïc DALIAN  
Créneau (AM ou PM) : AM  
Nom 2 : Matthieu BARZELLINO  
Créneau (AM ou PM) : AM  
Nom du Projet : Sms Analysis App  

## Courte description

Ce projet a pour but de réaliser une application qui permettrait de savoir quelles sont les personnes auxquelles un utilisateur envoie le plus souvent des sms, non seulement pour qu'il puisse satisfaire sa curiosité mais surtout pour lui présenter rapidement les contacts a qui il envoie le plus souvent des sms pour gagner du temps.

## Un scénario d'illustration du Projet

Prenons un utilisateur lambda appelé Bob; Bob envoie des sms a plusieurs personnes différentes tout au long de la journée et doit à chaque fois parcourir sa liste des contacts afin de trouver la bonne personne, ou sa liste des derniers sms envoyés qui ne possède pas toujours les personnes les plus contactées par sms en haut de la liste. Il peut donc utiliser l'application pour obtenir directement les personnes qu'il va le plus probablement vouloir contacter si il sait ou pense que c'est une personne qu'il contacte fréquemment, de façon plus rapide que sans l'application. Il peut ensuite envoyer un message à une de ces personnes directement depuis l'application.

## Matériel disponbile

+ Référence du SmartPhone : Motorola G3 2015
+ Caractéristiques techniques :
    + [Lien vers les fiches techniques du constructeur](https://www.motorola.com/us/products/moto-g-gen-3) (vers le bas de la page)
    + Résumé des fiches techniques en terme de ressources du SmartPhone (capteurs mais aussi Data collectés par le Mobile) : Gps, Proximity sensor, Accelerometer, Ambient light sensor
+ Caractéristiques de l'OS : Android 5.1.1
+ Caractéristiques des environnements logiciels utilisables pour développer sur ce SmartPhone : Android studio, Visual Studio (Xamarin)

## Ressources utilisées dans le Projet

+ En terme de capteurs, est utilisé la sonde système permettant d'obtenir la liste des sms utilisée par l'application de gestion des sms du télephone. Les données utiles pour notre projet obtenues par ces capteurs seront, une fois extraites de la base de donnée SQLite via un curseur :
    + la personne contactée par sms
    + la date et l'heure de l'envoi du sms
+ En terme d'API, est utilisé android.provider.Telephony.Sms.Conversations ([Lien vers la doc](https://developer.android.com/reference/android/provider/Telephony.Sms.Conversations.html)) pour avoir accès aux sms envoyés.

## Faisabilité des choix

Le Projet est réalisable grâce à l'API Telephony.Sms.Conversations d'Android qui permet d'accéder à la base de données stockant tous les sms envoyés par l'application d'Android de gestion des sms. Il sera ainsi possible de récupérer toutes les informations dont nous avons besoin pour fournir suffisamment de données à l'algorithme d'apprentissage qui pourra alors déduire les personnes les plus fréquement contactées par sms.
