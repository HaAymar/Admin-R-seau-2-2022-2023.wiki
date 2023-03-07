# Besoins techniques
Notre client, Mr Cooper, souhaiterait avoir 2 sites webs pour son entreprise.
- Un site présentant les produits de l'entreprise : www.woodytoys.be 
- Un site de vente réservé uniquement de vendeur à vendeur : b2b.woodytoys.be 
- Un outil ERP Web uniquement accessible sur le réseau interne pour la gestion des clients, commandes, stocks et l'organisation de la production


### Elément technique:<br> 

  
# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
- Apache : Apache est un logiciel de serveur web gratuit et open-source qui alimente environ 46% des sites web à travers le monde.
- Ngnix :  C'est un serveur web open-source qui, depuis son succès initial en tant que serveur web, est maintenant aussi utilisé comme reverse proxy, cache HTTP, et load balancer.

## Comparatif 

|               | Apache                                                               | Nginx                                                             |
|---------------|----------------------------------------------------------------------|-------------------------------------------------------------------|
| Configuration | Très facile                                                          | Facile en surface mais complexe si l'on veut intégrer des modules |
| Support       | Windows et Linux complet                                             | Linux complet / Peu compatible avec Windows                       |
| Popularité    | Très populaire / installé par défaut sur certaine distribution Linux | Populaire / grande croissance                                     |
| Documentation | Complète                                                             | Complète                                                          |
| Performance         | Prend en charge le contenu dynamique et statique                     | Prend en charge le contenu statique mais requiert un processus externe pour gérer le dynamique (PHP)                                               |
 


## Choix, descriptif précis et justification de la solution

Au vue du comparatif ci-dessus, nous pouvons observer que les deux solutions sont viables malgré leurs différences. Nous avons finalement choisi Apache comme serveur Web car celui-ci est open source, gratuit et très performant. La facilité de configuration et la facilité d'accès a la documentation grâce à sa popularité et sa stabilité/fiabilité.
Nginx est plus performant pour gérer du contenu statique mais ne peut pas gérer du contenu dynamique tandis qu'Apache le fait mais est moins performant pour le contenu statique.


## Bibliographie
