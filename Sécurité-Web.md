## Identification des biens à protéger

- <b>Les données utilisateur</b>: Les informations personnelles des utilisateurs, telles que les noms, adresses, identifiants, mots de passe, etc., doivent être protégées contre tout accès non autorisé. Cela peut être réalisé en utilisant des protocoles de cryptage, en appliquant des bonnes pratiques de gestion des mots de passe et en mettant en place des mesures de sécurité telles que l'authentification à deux facteurs.

- <b>L'infrastructure technique</b> : Les serveurs, les bases de données, les réseaux et autres composants de l'infrastructure technique doivent être sécurisés. Cela implique de mettre en place des pare-feu, des systèmes de détection d'intrusion, des mécanismes de surveillance en temps réel et de maintenir les logiciels et les systèmes à jour pour éviter les vulnérabilités connues.

- <b>Les données sensibles de l'entreprise</b> : Si le service web traite des données sensibles de l'entreprise, comme des secrets commerciaux, des plans, des informations financières, il est crucial de les protéger contre les fuites ou les accès non autorisés. Cela peut être fait en utilisant des systèmes de gestion des accès et en limitant les autorisations en fonction des rôles et des responsabilités.

## Identification des risques possible

- ### Beast

Cette attaque profite d'une faille dans le protocole SSL 3.0, permettant à l'attaquant de saisir et décrypter les cookies HTTPS sur le navigateur d'un utilisateur de ce fait il peut détourner la session de la victime. C'est attaque est généralement réalisé par le chargement d'un code javascript BEAST dans le navigateur de la victime bien que particulièrement difficile à exécuter.

- ### DDos

Attaque par déni de service distribué(DDoS) vise à pertuber le fonctionnement des services. Techniquement, ce type d'attaque envoie un volumen élevé de trafic pour surcharger le fonctionnement normal d'un service, d'un serveur ou d'une interconnexion de réseau, les rendant ainsi indisponibles. Elle est en effet beaucoup plus pertubant que l'attaque DoS qui permet juste d'intérompre les services. Dans notre cas présent elle pourrait intérrompre les services permettant au site internet de fonctionner normalement.


- ### Cross-Site Scripting (XSS)

Cette attaque vise à injecter des scripts malveillant côté client dans les pages web consultés par les d'autres utilisateur. Elle est généralement utilisé afin de contourner les contrôles d'accès. Les failles qui permettent à ces attaques de réussir sont assez répandues et se produisent partout où une application web utilise l'entrée d'un utilisateur dans la sortie qu'elle génère sans la valider ou l'encoder.

Afin de déterminer si on est vulnérable à ce type d'attaque, il faudra effectuer un examen de sécurité sur le code et rechercher tous les endroit où l'entrée d'une requête HTTP pourrait être utilisées pour transmettre un Javascript malveillant. Il existe plusieurs outils disponibles tels que Nessus, Nikto qui permettent d'analyser les sites web à la recherche de ces défauts. d'autre part une bonne qualité de codage permet aussi d'éviter ce genre de faille.


- ### Injection SQL

C'est une technique permettant d'injecter du code de type SQL  langage utilisés pour la manipulation des bases de données dans les champs des formulaires web ou dans les liens des pages afin des envoyer au serveur. De cette façon les attaquants réussissent à passer les contrôles de sécurité et parviennet à afficher ou à modifier les éléments présents dans un base de données tels que des mots de passe. Cette attaque permet ainsi l'accès à toutes les données personnelles ou non personnelles contenues dans une base de données SQL

### Source

- [Beast](https://www.undernews.fr/hacking-hacktivisme/90-des-sites-web-utilisant-ssl-sont-vulnerables-a-lattaque-beast-ssl.html)
- [DDoS](https://www.ovhcloud.com/fr/security/anti-ddos/ddos-definition/#:~:text=Une%20attaque%20par%20d%C3%A9ni%20de,la%20concurrence%20ou%20le%20profit.)
- [XSS](https://owasp.org/www-community/attacks/xss/#:~:text=Overview,to%20a%20different%20end%20user.)
- [Injection SQL](https://www.cnil.fr/fr/definition/injection-sql#:~:text=L'injection%20SQL%20est%20une,les%20envoyer%20au%20serveur%20web.)
## Classement des menaces en fonction du risque 
dfghjkl
## Classement des menaces en fonction des risques

|     Menace          | Probabilité impact                                                               | Estimation du risque  |  Contre mésure                                                         |
|---------------|----------------------------------------------------------------------|-------------------------------------------------------------------|
| Configuration | Très facile                                                          | Facile en surface mais complexe si l'on veut intégrer des modules |
| Support       | Windows et Linux complet                                             | Linux complet / Peu compatible avec Windows                       |
| Popularité    | Très populaire / installé par défaut sur certaine distribution Linux | Populaire / grande croissance                                     |
| Documentation | Complète                                                             | Complète                                                          |
| Performance         | Performant mais dépendant du nombre de .htaccess                     | Léger et performant                                               |
| Flexibilité         | Prend en charge le contenu dynamique et statique                     | Prend en charge le contenu statique mais requiert un processus externe pour gérer le dynamique (PHP)                                               |
 
## Contre-mesures contrant les risques identifiés
- ### Beast

Afin de se protéger au mieux de se type d'attaque qui vise particuliérement les protocoles de sécurité mis en place telles que TLS et SSL il est important d'éffectuer des mises à jour régulière des protocoles de sécurité et ne pas utiliser une acienne version succeptible de contenir encore des failles de sécurité.

- ### DDos

Afin d'anticiper ce type d'attaque il est important de mettre en place : un pare feu ainsi qu'un répartiteur de charge qui peuvent contribuer à absorber certaines attaques DDoS. Les pare-feux peuvent ainsi être utilisés pour filtrer du trafic en fonction du protocole de transport et des ports source ou destination, ou encore limiter le nombre de requêtes par adresse IP source à destination d'un serveur.

Une attaque DDoS vise normalement à épuiser les ressources mémoire de la cible. Dans ce cas, les pare-feux et répartiteur de charges seront les premiers élément de l'infrastructure à être touchés. Bien que ce sont des protection de base, il est nécessaire de se prémunir de certains équipement supplémentaire afin de se protéger au max tels que

* Effectuer du filtrage basé sur la position géographique des sources
* Limiter le nombre de requêtes dans un intervalle de temps donné pour des ressource particulières 
* Définir des seuils de détection d'attaque en fonction de paramètres comme la bande passante.


- ### Cross-Site Scripting (XSS)

Afin d'éviter ce type d'injection qui peut s'avérer critique, il est impératif d'abopeter des bonne pratiques de filtrage de données lorsqu'un utilisateur est amené à saisir une quelconque donnée. Des fonctions de filtrage en PHP peuvent permettre d'appliquer certaines règles lors du traitement du flux de données transmis.

Adopter des bonnes pratques de programmation, vérifier le type de chaque données transmises et maintenir son code à jour, permet de limiter ce genre de faille.

Du côté utilisateur ce type d'attaque peut venir de n'importe où depuis un mail un lien contaminé. des outils de protection tels que paladin browser protection peuvent permettre de détecter ce genre de failles.

- ### Injection SQL

Afin d'empêcher la modification ou suppression d'éléments de notre base de données il est nécessaire de préférer non seulement l'utilisation des comptes utilisateurs à accès limité mais aussi de mettre en place une vérification des données avec des expréssions régulières.

Une solution mais qui n'est pas la plus adapté pour les petits sites vitrine est de mettre en place un ORM qui rajoute une couche d'abstraction entre la couche applicative et la base de données.

### Source

- [DDoS](https://www.ssi.gouv.fr/uploads/2015/03/NP_Guide_DDoS.pdf)
- [XSS](https://le-guide-du-secops.fr/2022/01/26/failles-xss-theorie-pratique-et-contre-mesures/#IV_Contres-mesures)
- [SQL](https://www.leblogduhacker.fr/se-proteger-de-l-injection-sql/)

## Choix des contre-mesures et justification.
### Securisation via HTTPS

Le protocole https à été mis en place pour nos différents site [www](www.l1-4.ephec-ti.be) et [b2b](b2b.l1-4.ephec-ti.be) et ceci grâce au module [certbot](https://www.entrustsolutions.be/fr/solutions-de-certificats/certificats-numeriques/?gclid=Cj0KCQjwjIKYBhC6ARIsAGEds-JfJGAdC3d7f25f9dcmRpl5kq8-epxjJVOOsAX28liCwT2mQN3H6gUaAi2XEALw_wcB) qui nous permet de générer automatique des certificats TLS/SSL afin d'activer l'HTTPS et permettre une authentification. Avec une mise à jour régulière de ces module SSL, TLS, On évite ainsi les attaque Beast visées sur les protocoles de sécurité. 

* installation de certbot
```
sudo apt install certbot python3-certbot-apache
```

* installation du pare feu
```
sudo apt install ufw

ufw allow 'Apache Full'
ufw delete allow 'Apache'
```

* Obtention du certificat SSL

```
certbot --apache
```
### Activation du PareFeu

Le module UFW Uncomplicated Firewall à été activer sur le conteneur qui contient les différents site web ce qui nous permet de filtrer toutes les connexions à nos différents sites web. Il va nous permettre de bloquer toutes les connexions non désirées et les personnes qui essaie d'exploiter les différentes failles de sécurité sur le site internet.

Le pare-feu nous permet ainsi de contrer les attaques telles que DDoS et XSS

### Fail2Ban

Le service Fail2Ban nous permet de bloquer les tentives de connexion répétées sur notre serveur cela permet ainsi de nous protéger au mieux contre les attaque par brute force sur le serveur web. Le service analyse les logs de divers services SSH, Apache en cherchant des correspondances entre motifs définis dans ses filtres et les entrées des logs. Lorsqu'une correspondanse est trouvée et qu'elle correspond à une tentative de connexion répétée, Fail2ban procède à un bannissement en ajoutant une règle au pare-feu iptables ou nftables pour bannir l'adresse ip source

## Identification des risques résiduels (non-couverts par des contre-mesures)

- ### Attaque par Injection SQL

Etant donnée que nos site ne comporte pas de formulaire on a donc aucune entré utilisateur néamoins un attaquants pour soumettre une code malveillant via le lien sur le navigateur il est donc important de prendre en considération cette attaque malgré que le site ne comporte aucune entrée du côté client.

- ### [Falsification de requête inter-sites (CSRF)](https://developer.mozilla.org/fr/docs/Learn/Server-side/First_steps/Website_security#falsification_de_requ%C3%AAte_inter-sites_csrf)

Ces attaques permettent à un utilisateur malveillant d'éxécuter des actions à l'aide des identifiants d'un autre utilisateur sans que cet uilisateur ne soit informé ou consentant.

D'autre attaque comme le clickjacking ou encore le déni de service sont des menaces qui n'ont pas encore été couvert mais qui doivent être pris en considération.

# Bibliographie

1. https://developer.mozilla.org/fr/docs/Learn/Server-side/First_steps/Website_security#falsification_de_requ%C3%AAte_inter-sites_csrf
2. https://www.ssi.gouv.fr/uploads/2015/03/NP_Guide_DDoS.pdf
3. https://www.ovhcloud.com/fr/security/anti-ddos/ddos-definition/#:~:text=Une%20attaque%20par%20d%C3%A9ni%20de,la%20concurrence%20ou%20le%20profit
4. https://owasp.org/www-community/attacks/xss/#:~:text=Overview,to%20a%20different%20end%20user
5. https://www.cnil.fr/fr/definition/injection-sql#:~:text=L'injection%20SQL%20est%20une,les%20envoyer%20au%20serveur%20web
6. https://le-guide-du-secops.fr/2022/01/26/failles-xss-theorie-pratique-et-contre-mesures/#IV_Contres-mesures
7. https://www.leblogduhacker.fr/se-proteger-de-l-injection-sql/
 