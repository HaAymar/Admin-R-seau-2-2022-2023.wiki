## Eléments à risque 
- confidentialité des données : il faut faire attention à ce que les requêtes DNS et les réponses ne soient pas intercepté ou écouté par un tiers malveillant. Pour protéger la communication entre le client et le server on peut installer DoT (DNS over TLS) ou DoH (DNS over HTTPS).
- intégrité des données : c'est un élément important à prendre en compte pour s'assurer de la conformité du contenu que ce soit un acte malveillant ou une manipulation des réponses DNS. Un mécanisme comme DNSSEC permet de s'assurer de la conformité du message.
- Disponibilité du service : il est important d'assurer que le DNS reste accessible et donc il faut éviter les attaques DoS qui ont pour objectif de submerger un service de demandes dans le but de le rendre inaccessible. Pour s'en protéger, une bonne configuration d'un pare-feu peut limiter les risques.

##  Contre-mesures contrant les risques identifiés
* assurer la redondance en cas de serveur infecter
* utiliser une version mise à jour du logiciel DNS sur les différents serveur 
* surveiller régulièrement l'état des différents serveur ainsi que leurs configurations 
* mettre en place un DNSSEC
* configurer le DNS pour qu'il ne fasse pas confiance aux autres DNS 
* réduire la cache 
* limiter les requêtes récursives

##  Choix des contre-mesures et justification.
* mettre à jour Bind9 : 
  * `sudo apt-get update;`
  * `sudo apt-get upgrade -y;`
  * `sudo apt-get install bind9 bind9-doc dnsutils;`

* configurer DNSSEC : 
  * commencer par initialiser l'utilisation du DNSSEC dans named.conf.options :
     * `dnssec-enable yes;`
     * `dnssec-validation auto;`
  * installer les outils de bind9 pour la sécurisation : 
     * `sudo apt install bind9-utils`
  * Créez maintenant le répertoire keys dans /etc/bind et allez dedans. cd /etc/bind
     * `mkdir keys`
     * `cd keys`
  * générer ensuite deux paires de clés, Key Signing Key (KSK) et Zone Signing Key (ZSK) : 
     * `dnssec-keygen -a RSASHA256 -b 1024 -f KSK mmes-4.ephec-ti.be`
     * `dnssec-keygen -a RSASHA256 -b 1024 mmes-4.ephec-ti.be`
  * Vérifiez que les fichiers avec vos clés ont bien les droits nécessaires, sinon tapez la commande:
     * `chmod 600`
     * Vous pouvez voir les droits avec la commande: ls -la /etc/bind/keys
  * ensuite référencez ces clés dans le fichier de zone du SOA externe : 
     * `$INCLUDE /etc/bind/keys/mmes-4.ephec-ti.be.ksk.key`
     * `$INCLUDE /etc/bind/keys/mmes-4.ephec-ti.be.zsk.key`
  * il nous reste plus qu'a signé notre zone dns avec la commande suivante : 
     * `dnssec-signzone -o mmes-4.ephec-ti.be -N INCREMENT -t -k mmes-4.ephec-ti.be.ksk.key mmes-4.ephec-ti.be mmes-4.ephec-ti.be.zsk.key`
  * et pour finir référencer ce fichier a la place de l'ancien dans le fichier de zone : 
     * `file"/etc/bind/mmes-4.ephec-ti.be.signed";`

## bibliographie 

#### NAMESHIELD, _3 attaques dns les plus connues_, [en ligne], https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/
#### AFNIC, _DNS types d'attaques et technique de sécurisation_, [en ligne] https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-sécurisation.pdf
#### INFORMATIQUE MANIA, _les principaux type d'attaque dns et comment les empêché_, [en ligne], https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/
#### APNIC, _how to deploying dnssec wirh bind and ubuntu server_, [en ligne], https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/