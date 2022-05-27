# Installation

## Windows

Pour commencer, il vous faut installer le serveur local sur votre ordinateur.  
Pour cela téléchargez la dernière version avec ce lien ci dessous :  
 - [Installateur](https://github.com/oskardn/sikontrol-desktop/releases/download/v1.0.0/Sikontrol.Setup.1.0.0.exe)  
 - [Version ZIP](https://github.com/oskardn/sikontrol-desktop/releases/download/v1.0.0/Sikontrol.Portable.v.1.0.0.zip)

Une fois installé, lancez l'application.  
Une interface comme ci dessous devrait se présenter à vous.  
  
![Home Page](https://sikelio.s-ul.eu/JiNgoUg6)  
Si aucun message d'erreur ne s'affiche le serveur est démarré.

Par défaut le serveur se lance avec les paramètres suivants :
 - PORT : 3000
 - TOKEN : 1234
Vous pouvez modifier ces paramètres si vous le souhaitez en cliquant sur le bouton "Config".  

## Android

Maintenant il est temps d'installer l'application Sikontrol.  
Vous avez le choix entre 2 plateformes pour télécharger l'application :
 - [Play Store](https://play.google.com/store/apps/details?id=fr.sikontrol.app) (recommandé)
 - GitHub :
   - [arm64-v8a](https://github.com/oskardn/sikontrol-app/releases/download/v1.0.0/sikontrol-app-arm64-v8a-release.apk)
   - [armeabi-v7a](https://github.com/oskardn/sikontrol-app/releases/download/v1.0.0/sikontrol-app-armeabi-v7a-release.apk)
   - [universal](https://github.com/oskardn/sikontrol-app/releases/download/v1.0.0/sikontrol-app-universal-release.apk)
   - [x86](https://github.com/oskardn/sikontrol-app/releases/download/v1.0.0/sikontrol-app-x86-release.apk)
   - [x86_64](https://github.com/oskardn/sikontrol-app/releases/download/v1.0.0/sikontrol-app-x86_64-release.apk)

Je vous recommande d'installer depuis le [Play Store](https://play.google.com/store/apps/details?id=fr.sikontrol.app) pour des questions de mises à jour faciles. Après libre à vous de choisir.

Une fois l'application installée, vous accéderez à une interface comme ci dessous :  
![](https://sikelio.s-ul.eu/JRcI0zdO)  
Avant de continuer il va falloir s'assurer que votre téléphone et votre ordinateur soit sur le même réseau. Une fois cette condition vérifiée, rendez-vous sur votre ordinateur et aller sur votre "Invité de commandes" et entrez la commande suivante :  

```bash
ipconfig
```

Vous aurez une liste des IP de votre ordinateur :

```bash
Carte Ethernet Ethernet :

   Suffixe DNS propre à la connexion. . . : 
   Adresse IPv6 de liaison locale. . . . .:
   Adresse IPv4. . . . . . . . . . . . . .: 192.168.X.X
   Masque de sous-réseau. . . . . . . . . :
   Passerelle par défaut. . . . . . . . . :
```

Prenez le paramètre IPv4 (les "X" sur l'exemple ci-dessus servent juste d'exemples).  
Maintenant on peut retourner sur l'application, cliquez sur le bouton "Paramètres" pour rentrer les informations pour se connecter au serveur.  

![](https://sikelio.s-ul.eu/rc3jzR3N)

Configuration par défaut :
  - PORT : 3000 *(par défaut)*
  - TOKEN : 1234 *(par défaut)*
  - IP : 192.168.X.X *(voir image ci-dessus)*

Pensez à valider les informations en cliquant sur les boutons en dessous de chaque entrées
Une fois que toutes les informations aies été entrées vous pouvez revenir en arrière en cliquant sur la flèche en haut a gauche.  

On reviens donc au menu principal, il vous suffit de vous connecter au serveur en cliquant sur "Connexion".
Si vous n'avez pas d'erreur vous accéderez à l'interface suivante :

![](https://sikelio.s-ul.eu/Pg97Wrt6)

Si les informations que vous avez rentrées sont correctes vous pouvez dès à présent contrôler l'audio de votre ordinateur.