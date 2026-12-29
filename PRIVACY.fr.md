# Politique de confidentialité

*Version du 29 décembre 2026, pour Android TV.*

Music On LAN est une application pour Android TV. Elle lit la musique de **votre propre serveur Music Assistant**, sur votre réseau local. Cette page indique ce que l'application conserve, ce qu'elle envoie et à qui.

**En résumé :** l'application n'a ni compte, ni publicité, ni statistiques, ni suivi. Elle n'envoie elle-même rien à son développeur ; vous seul pouvez décider de lui envoyer un rapport de diagnostic par e-mail. Google Play peut lui montrer des données de plantage et de performance, comme indiqué plus bas. Vos données restent sur votre TV et ne vont que vers les serveurs que vous choisissez.

## Ce qui reste sur votre TV

Conservé dans un dossier privé de l'application, lisible par elle seule :

- **Serveur Music Assistant :** son adresse et ses ports, l'identifiant utilisé pour se connecter et le **jeton d'accès** donné par le serveur après la connexion. Votre **mot de passe n'est pas conservé** : il reste dans un fichier privé et chiffré le temps de la requête de connexion, puis il est effacé dès que le serveur répond.
- **Identité du lecteur et appairage :** une paire de clés qui identifie cette TV comme lecteur auprès du serveur, et la clé d'appairage convenue avec lui.
- **Home Assistant (facultatif) :** son adresse et une clé de renouvellement. Votre mot de passe Home Assistant sert une fois à se connecter et n'est jamais conservé.
- **Notifications de Home Assistant (facultatif, désactivé au départ) :** une fois l’option activée, l’application lit les notifications qui lui sont adressées (identifiant commençant par `musiconlan_`, ou événement `musiconlan_notify`) et les affiche. Elles ne restent en mémoire que le temps d’être affichées, ne sont jamais enregistrées ni envoyées ailleurs.
- **Scènes lumineuses (facultatif) :** les scènes que vous créez (noms, lumières et couleurs).
- **Réglages :** langue, style d'affichage, veille, options de l'horloge et de la date, choix d'accessibilité.
- **Informations techniques sur la TV** (modèle, version d'Android, liaison filaire ou Wi-Fi) affichées dans l'aide et dans le rapport de diagnostic. Elles restent sur la TV. Votre serveur Music Assistant reçoit seulement ce que tout lecteur annonce : le nom du lecteur (avec le nom de la TV), le fabricant de l'appareil, le nom de produit « Android TV » et la version de l'application.

**Pour effacer :** *Réglages > Aide et maintenance > Réinitialiser la configuration* efface l'adresse du serveur et les accès (l'identité du lecteur, l'appairage et la langue sont conservés). Désinstaller l'application efface tout ce qu'elle a enregistré sur la TV.

- **Journal d'erreurs :** les dernières erreurs et les événements de démarrage (60 lignes au plus), pour qu'un plantage laisse une trace. Les adresses, les noms et les clés sont retirés avant l'écriture.

## Rapport de diagnostic (seulement si vous le demandez)

*Réglages > Aide et maintenance > Rapport de diagnostic* établit un rapport sur la TV, l'application, la liaison avec vos serveurs (dont filaire ou Wi-Fi, sans le nom du réseau, et comment le son est arrivé pendant la dernière lecture) et ses performances, et vous le montre. Il ne contient ni mot de passe, ni clé, ni code d'appairage, ni identifiant, ni nom de la TV, ni nom de lumière ou de scène, ni titre de musique, ni ville ; les adresses sont absentes. Les lignes du journal ne sont ajoutées que si le rapport a un point à vérifier ou une erreur.

L'application n'envoie rien. Si vous choisissez *Envoyer au développeur*, la TV ouvre une page temporaire sur votre réseau local, présentée par un code QR : vous téléchargez le rapport sur votre téléphone ou votre ordinateur et vous le joignez vous-même à un e-mail. La page se ferme quand vous quittez la fenêtre, et au plus tard après 10 minutes ; la TV oublie alors le rapport. La liaison avec cette page n'est pas chiffrée (`http`).

Si vous envoyez cet e-mail, le développeur reçoit avec lui votre adresse e-mail. L'e-mail est supprimé dès que le rapport en a été enregistré. Le rapport, qui ne vous identifie pas, est conservé sans durée limite, pour corriger les problèmes.

## Ce que l'application envoie, et à qui

| Vers | Quoi | Pourquoi |
| --- | --- | --- |
| **Votre serveur Music Assistant** (adresse saisie par vous) | Identifiant et mot de passe à la connexion, puis le jeton d'accès ; commandes du lecteur ; la liaison audio (Sendspin) ; le nom du lecteur, qui commence par `MoL-AndroidTV-Player_` suivi du nom de la TV | Se connecter, parcourir et lire votre musique |
| **Votre serveur Home Assistant** (facultatif, adresse saisie par vous) | Votre connexion, puis la clé de renouvellement ; demandes de lumières et de météo ; si les notifications sont activées, une liaison permanente qui les lit | Scènes lumineuses, météo et notifications |
| **Open-Meteo** (`open-meteo.com`, facultatif) | Le nom de la ville que vous tapez pour chercher, puis les coordonnées (précision d'environ 1 km) de la ville choisie | Météo sur l'écran de l'horloge. Utilisé seulement si vous choisissez une ville ; Home Assistant peut fournir la météo à la place |
| **Serveurs hébergeant les pochettes** | La demande de chaque image de pochette, depuis la TV | Afficher les pochettes. Les adresses viennent de votre serveur Music Assistant |

Les échanges avec vos propres serveurs utilisent l'adresse et la sécurité que vous avez configurées : préférez les adresses `https://`. Une adresse en `http://` simple envoie vos données, identifiants compris, sans chiffrement sur les réseaux traversés. L'application n'accepte le `http://` que pour une adresse de réseau domestique (pour Music Assistant, aussi de VPN privé) : tout autre serveur doit être en `https://`. Cette exception existe parce que beaucoup de serveurs domestiques n'ont pas de certificat `https`. Une pochette peut aussi être chargée en `http://`, même depuis Internet, si votre serveur Music Assistant en donne l'adresse sous cette forme ; cette demande ne contient ni identifiant ni clé d'accès.

L'application n'envoie **aucune** donnée d'elle-même à son développeur, à Google ni à un annonceur. Elle n'a ni statistiques, ni rapport de plantage automatique, ni suivi. Elle ne lit ni vos contacts, ni la caméra, ni le micro, ni vos fichiers.

Android, le Google Play Store et le composant web d'Android sont fournis par Google et suivent ses propres règles de confidentialité. Si vous avez accepté dans Android de partager les données d'utilisation et de diagnostic, Google recueille des informations sur les plantages et les performances. Le développeur peut consulter dans Google Play des statistiques et des rapports de plantage, qui indiquent par exemple le modèle d'appareil, la version d'Android et le pays.

## Musique et contenus

L'application lit ce que **votre** serveur Music Assistant fournit. Elle n'héberge aucune musique. Les services de streaming, leurs comptes et leurs conditions sont ceux que vous avez configurés dans Music Assistant.

## Réseau local

Pour trouver votre serveur, l'application peut chercher sur votre réseau local (mDNS). Elle ouvre aussi une liaison audio locale qui envoie le son vers le lecteur de la TV. Les deux restent sur votre réseau.

## Enfants

L'application est un lecteur de musique généraliste et ne collecte pas sciemment de données sur les enfants.

## Vos droits et contact

Le développeur ne détient ni compte ni donnée personnelle sur vous : un e-mail que vous envoyez avec un rapport est supprimé une fois le rapport enregistré. Vous gardez la main depuis la TV (réinitialisation) et depuis vos propres serveurs. Pour une question sur cette politique, contactez le développeur via la page du projet : https://github.com/JustKidding49/Music-On-Lan.

## Modifications

Si l'usage des données change, cette politique est mise à jour avant la publication de la nouvelle version, avec une nouvelle date.
