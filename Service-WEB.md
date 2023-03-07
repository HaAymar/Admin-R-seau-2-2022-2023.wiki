# Besoins techniques
Notre client, Mr Cooper, souhaiterait avoir 2 sites webs pour son entreprise.
- Un site présentant les produits de l'entreprise : www.woodytoys.be 
- Un site de vente réservé uniquement de vendeur à vendeur : b2b.woodytoys.be 
- Un outil ERP Web uniquement accessible sur le réseau interne pour la gestion des clients, commandes, stocks et l'organisation de la production
  
# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
- **Apache** : Apache est un logiciel de serveur web gratuit et open-source qui alimente environ 46% des sites web à travers le monde. Il permet aux propriétaires de sites web de servir du contenu sur le web.
- **Ngnix** :  C'est un serveur web open-source qui, depuis son succès initial en tant que serveur web, est maintenant aussi utilisé comme reverse proxy, cache HTTP, et load balancer. Ses racines sont dans l’optimisation des performances à l’échelle, NGINX surpasse souvent d’autres serveurs web populaires dans les tests de benchmarks, en particulier dans les situations avec un contenu statique et/ou des requêtes simultanées élevées

## Comparatif 

|               | Apache                                                               | Nginx                                                             |
|---------------|----------------------------------------------------------------------|-------------------------------------------------------------------|
| Configuration | Très facile                                                          | Facile en surface mais complexe si l'on veut intégrer des modules |
| Support       | Windows et Linux complet                                             | Linux complet / Peu compatible avec Windows                       |
| Popularité    | Très populaire / installé par défaut sur certaine distribution Linux | Populaire / grande croissance                                     |
| Documentation | Complète                                                             | Complète                                                          |
| Performance         | Performant mais dépendant du nombre de .htaccess                     | Léger et performant                                               |
| Flexibilité         | Prend en charge le contenu dynamique et statique                     | Prend en charge le contenu statique mais requiert un processus externe pour gérer le dynamique (PHP)                                               |
 


## Choix, descriptif précis et justification de la solution

Au vue du comparatif ci-dessus, nous pouvons observer que les deux solutions sont viables malgré leurs différences.<br>

Tout d'abord, au niveau du support du système d'exploitation OS, Apache est complètement compatible pour Linux et Windows alors que Nginx ne l'est pas totalement pour Windows.<br>

Nginx est plus performant pour gérer du contenu statique mais ne peut pas gérer du contenu dynamique sur le serveur web tandis qu'Apache le fait mais est moins performant pour le contenu statique.<br>

Pour ce qui est des configurations, Apache permet des configurations additionnelles sur la base de répertoire via  .htaccess alors que Nginx ne permet aucune configuration additionnelle, ce qui, cependant augmente les performances. Apache est donc plus complet en terme de configuration mais moins performant en terme de rapidité.<br>

Apache et Nginx offrent tous les 2 une sécurité optimale, même si Nginx est plus avantageux en termes de sécurité, Apache assure la protection des menaces de piratages et autres menaces. De plus, il offre des astuces de configuration pour les attaques du style DoS, DDoS, http, ...<br>

Nous avons finalement choisi **Apache** comme serveur Web car celui-ci est open source, gratuit et très performant. La facilité de configuration et la facilité d'accès a la documentation grâce à sa popularité et sa stabilité/fiabilité.<br>

## Eléments de configuration

Voici les étapes qu'il faudra suivre : 

- [ ] Installation d'Apache2 sur le serveur
- [ ] Configurer Apache2 pour faire fonctionner un des 2 sites
- [ ] Faire du virtual hosting pour mettre les 2 sites web sur le même serveur
- [ ] Chaque site web doit avoir ses fichiers de logs (dans des répertoires différents)
- [ ] Tester l'accès aux sites webs

## Bibliographie
https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/<br>
http://guillaume-cortes.fr/serveur-nginx-debian-9/ <br>
https://guillaume-cortes.fr/serveur-web-apache-debian-9/<br>
https://kinsta.com/fr/blog/nginx-vs-apache/<br>
https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/<br>