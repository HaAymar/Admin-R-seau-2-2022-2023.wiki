## Elément à risque 
* Nous avons un SOA externe qui est exposé à internet afin de permettre aux resolvers externes au projet de le consulter pour avoir accès à nos différents serveurs publics.
* Nous avons également un container resolver + SOA interne à l'entreprise donc accessible uniquement par les utilisateurs de la lan.

## Menace
* L'ID Spoofing est basée sur l'usurpation d'identité pour pouvoir ce mettre entre le client et le resolver pour envoyer des faux paquets réseaux aux clients. Cette attaque a pour but de diriger vers des sites frauduleux. Une bonne manière de ce protéger est de pouvoir savoir d'où vient un paquet.
* Le cache poisonning ce base sur les même principes que l'IP Spoofing et cherche aussi à modifier les informations envoyer à l'utilisateur c'est la façon de c'y prendre qui est différente. Dans le resolver il y a un cache dans lequel il stocke des informations récurrente pour y accéder plus rapidement. C'est donc la que ce passe l'attaque pour envoyer au client de mauvaises informations. Il est donc important de pouvoir vérifier d'où viennent les information qu'on reçoit 
* DDos est une attaque visant le resolver ou un soa en l'inondant de requête afin de le mettre hors service le ralentissant ou le forçant à l'arrêt. Pour s'en prémunir il est important de pouvoir détecter les requêtes abusives et de pouvoir les gérer automatiquement ou même de fonctionner avec une black/white liste des machines.
* Tunneling DNS est une attaque, ne s'appliquant pas forcément au DNS mais à tout les autres services disponible, visant à contourner le Firewall au travers du DNS souvent moins contrôlé que les autres requêtes. Pour contrer cela il faut plus les contrôler afin de pouvoir détecter des paquets suspect et les mettre en quarantaine.

## Tableau comparatif des risques par attaque

attaque | probabilité d'occurence | impact sur le service | estimation du risque | contre mesures
-- | -- | -- | -- | --
ID spoofing | faible | moyen | faible | DNSSec-aware resolvers, DNSSec
cache poisonning | moyen | élevé | moyen | DNSSec-aware resolvers, DNSSec
DDos | élevé | élevé | élevé | DNS filtering
Tunneling DNS | moyen | élevé | élevé | DoT, DoH

- confidentialité des données : il faut faire attention à ce que les requêtes DNS et les réponses ne soient pas intercepté ou écouté par un tiers malveillant. Pour protéger la communication entre le client et le server on peut installer DoT (DNS over TLS) ou DoH (DNS over HTTPS).
- intégrité des données : c'est un élément important à prendre en compte pour s'assurer de la conformité du contenu que ce soit un acte malveillant ou une manipulation des réponses DNS. Un mécanisme comme DNSSEC permet de s'assurer de la conformité du message.
- Disponibilité du service : il est important d'assurer que le DNS reste accessible et donc il faut éviter les attaques DoS qui ont pour objectif de submerger un service de demandes dans le but de le rendre inaccessible. Pour s'en protéger, une bonne configuration d'un pare-feu peut limiter les risques.

## Solutions existantes 
Voici une analyse des différentes options de sécurité pour le DNS, avec leurs avantages et inconvénients :

DNSsec est un ensemble de protocoles qui permettent de garantir l'authenticité et l'intégrité des données de DNS en utilisant des signatures numériques. L'avantage de DNSSEC est qu'il protège contre les attaques de type cache poisoning et man-in-the-middle (MITM).

Les résolveurs DNSSec-aware sont des résolveurs DNS qui sont capables de valider les signatures numériques fournies par les serveurs DNS qui utilisent DNSSEC. Ces résolveurs protègent les utilisateurs contre les attaques de type cache poisoning et MITM, en vérifiant l'authenticité des données de DNS.

DNS over TLS est un protocole qui permet de chiffrer les communications entre les résolveurs DNS et les serveurs DNS. DoT protège contre les attaques de type interception et surveillance, en chiffrant les requêtes DNS et les réponses DNS.

DNS over HTTPS est un protocole similaire à DoT, qui permet de chiffrer les communications entre les résolveurs DNS et les serveurs DNS, mais utilise le protocole HTTPS pour ce faire. DoH protège également contre les attaques de type interception et surveillance, et peut être plus facile à mettre en œuvre que DoT.

Le filtrage DNS est une technique qui permet de bloquer ou de rediriger des noms de domaine indésirables, tels que des sites malveillants ou des contenus inappropriés. Le filtrage DNS peut être mis en place à différents niveaux, tels que les résolveurs DNS, les pare-feu ou les routeurs. Le filtrage DNS peut être efficace pour protéger les utilisateurs contre les menaces en ligne, mais il peut également causer des problèmes de censure et de liberté d'expression.

## Solution
Nous allons partir sur une solution de DNSSec car c'est la solution la plus complète proposée. La documentation est également conséquente et ajouter le DNSSec s'applique bien à notre configuration en place.

Il existe cependant quelques risques résiduels avec le service une fois implémenté.
* L'adoption de DNSSec par les opérateurs de noms de domaine et les fournisseurs de services DNS est encore limitée, ce qui peut entraîner une couverture incomplète et des vulnérabilités persistantes.
* Comme avec tout système basé sur des clés de chiffrement, il existe un risque de compromission des clés utilisées dans DNSSec.
*L'utilisation de DNSSec implique l'ajout de données supplémentaires dans les réponses DNS, ce qui peut entraîner une augmentation de la taille des paquets DNS et potentiellement une surcharge de trafic sur les réseaux. Ce problèmes reste cependant fort minime au vue de l'appliation qu'on en fait.
* Au vue de la seule implémentation du DNSSec, certaines attaques ne sont pas couvertes. C'est notamment le cas des attaques DDOS contre lesquelles la sécurité DNSSec ne protège pas.

## Monitoring
Une fois que le service fonctionne, il est important de pouvoir le maintenir fonctionnel. 

Vérifiez les performances : Utilisez des outils de benchmarking DNSBench pour mesurer les performances de votre service DNSSEC. Vous pouvez effectuer des tests de charge pour évaluer les temps de réponse.

Effectuez des mises à jour régulières : Assurez-vous de suivre les mises à jour du logiciel DNSSEC que vous utilisez en l'occurence BIND9. Consultez les documentations et les sites web des fournisseurs pour obtenir les dernières versions et correctifs de sécurité.

Effectuez des tests de validation : Utilisez des outils tels que dnssec-check, DNSViz ou Verisignlabs DNSSEC Debugger pour effectuer des tests de validation DNSSEC. Ces outils permettent de vérifier si les signatures DNS sont correctement générées et vérifiées.

## Maintenance
La maintenance peut être utile dans le cas où on désirerait changer/supprimer/ajouter un ressource record.

Dans le cas où un service supplémentaire est créé, il faut mettre un Ressource Record dans le fichier SOA.
nano /etc/bind/mmes-4.ephec-ti.be

ensuite rajouter la ligne composée de l'extension, IN, A, et l'adresse IP du nouveau container.
extension          IN     A       192.168.0.X

faire pareil avec le fichier reverse

ensuite rajouter la ligne composée de l'adresse IP, IN, PTR, et l'extension suivi du domaine.

IP       IN      PTR     extension.intranet.woodytoys.lab.
si on a besoin d'ajouter une nouvelle zone, il va falloir ajouter cela dans le fichier "named.conf" du SOA et du DNS :

SOA :
```
zone "la nouvelle zone" IN {
    type master;
    file "le chemin de votre fichier";
    allow-update { none;};
    notify no;
};
```

RESOLVER :
```
zone "la nouvelle zone" IN {
    type forward;
    forwarders{l'adresse ip de votre conteneur SOA};
    forward only;
};
```
Ces étapes étaient déjà présentes dans la documentation DNS sauf que il est désormais nécessaire de resigner la zone via la commande:

`dnssec-signzone -o mmes-4.ephec-ti.be -N INCREMENT -t -k mmes-4.ephec-ti.be.ksk.key mmes-4.ephec-ti.be mmes-4.ephec-ti.be.zsk.key`

![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/71373028/93c33d2a-c494-498b-bfeb-eb669136639b)

## bibliographie 

#### NAMESHIELD, _3 attaques dns les plus connues_, [en ligne], https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/
#### AFNIC, _DNS types d'attaques et technique de sécurisation_, [en ligne] https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-sécurisation.pdf
#### INFORMATIQUE MANIA, _les principaux type d'attaque dns et comment les empêché_, [en ligne], https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/
#### APNIC, _how to deploying dnssec wirh bind and ubuntu server_, [en ligne], https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/
#### [ID Spoofing wikipedia](https://en.wikipedia.org/wiki/Spoofing_attack) consulté le 9/5/23
#### [DNSSec-aware resolver](https://csrc.nist.gov/glossary/term/dnssec_aware_resolver#:~:text=An%20entity%20acting%20in%20the,is%20incapable%20of%20performing%20validation.) 
#### [DNS over TLS vs. DNS over HTTPS | Secure DNS](https://www.cloudflare.com/fr-fr/learning/dns/dns-over-tls/)
#### [What is DNS filtering? | Secure DNS servers](https://www.cloudflare.com/fr-fr/learning/access-management/what-is-dns-filtering/)
#### Chat GPT

#### [tuto DNSSec](https://www.skyminds.net/serveur-dedie-mettre-en-place-dnssec/)
#### [moodle du cours](https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76304)

