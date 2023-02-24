# Besoins techniques
  <b>Serveur DNS:</b> Domain Name System <br>
  Il s'agit d'un service qui va traduire un nom de domaine dans IP.<br>
  Celui-ci permettra aux utilisateurs d'accéder au site sans avoir à saisir une adresse IP mais son nom de domaine.
  
Le client souhaite que ses clients soient en mesure d'accéder à son site web http://www.woodytoys.be de sa société woodytoys.<br>
### Elément technique:<br> 
SOA (Start Of Authority) externe: Il va nous permettre à rediriger les requêtes externes vers un service.
  
# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
* A. BIND9</b>: C'est un serveur DNS le plus utilisé sur Internet, spécialement sur les systèmes de type UNIX et est devenu de facto standard
* B. PowerDNS</b>: C'est un serveur libre DNS sous licence GNU GPL(General Public Licence.
* C. DNSmasq</b>: C'est un serveur léger conçu pour fournir les services DNS,DHCP Bootstrap Protocol et TFTP(Trivial File Transfert Protocol)pour un petit réseau, voire pour un poste de travail.
* D. Unbound</b>: C'est un résolveur DNS validateur, cache, récursif développé par NLnet Labs, VeriSign Inc.,Nominet, et Kirei, il est distribué sus licence BSD


## Comparatif 
| Propriétés | BIND9 | PowerDNS | DNSmasq | Unbound |  
------- | -------- | ------- | ------- | ------------
|IPv6 | Oui | Oui  | Non | Oui |
|Libre | Oui | Oui | Oui | Oui |
|Récursive | Oui | Oui | Non | Oui |
|Authoritative | Oui | Oui | Non | Non |
 
1. BIND9, PowerDNS, DNSmasq, Unbound [I](https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/)
2. Unbound  [II](https://static.cinay.eu/htmldoc/Tutoriel%20DNS%20Unbound.html)
3. BIND9    [III](https://www.astronomie-astrophotographie.fr/COMPUTING/Administration-Ubuntu-Serveur-INSTALLATION-DNS-SERVEUR-BERNIER-FRANCOIS.pdf)
4. DNSmasq  [IV](https://www.linuxtricks.fr/wiki/dnsmasq-le-serveur-dns-et-dhcp-facile-sous-linux)
5. PowerDNS [V](https://doc.ubuntu-fr.org/pdns)

## Choix, descriptif précis et justification de la solution
BIND9:
Suite à l'analyse des services DNS, dans notre groupe nous avons choisie d'utiliser la solution du BIND9(Berkeley Internet Name Domain). Il est totalement complet pour les besoins du client car il est Open source et celui-ci livre plusieurs fonctionnalités comme le DNSSEC, TSIG, IPv6 etc. Aussi BIND est gratuit, supporte les systèmes d'opération comme (Windows, Mac, Linux) et offre les outils permettant la gestion d'un nom serveur comme: dig, host, nslookup  
En comparaison avec les autres DNS(PowerDNS, DNSmasq, Unbound), le BIND9 est capable de faire le SOA et le Résolveur .  

source: https://ns1.com/resources/bind-dns-pros-cons-and-alternatives

## Schéma réseau
[Schéma réseau](https://user-images.githubusercontent.com/71372488/167289655-981803f3-fa77-4cd9-986b-1722ffeb57a8.png)
## Eléments de configuration

- [x] Installer Docker 
- [x] Se connecter avec le compte Docker
- [x] Créer un container Docker 
- [x] Installer BIND9 et l'implémenter en SOA externe 
- [x] Traiter les fichiers de configuration <br>
       * Fichier de Zone <br>
       * 3 fichiers de configuration<br>
- [x] Faire démarrer le serveur <br>
- [ ] Sécuriser le container<br>

## Bibliographie
| Numéros | Nom | Auteurs | Dates | Liens |
---|-----|-----|-------|------------
| I | Comparatif des 4 solutions| Kibet John | September 22, 2021 | [Lien vers le site](https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/)|
| II | Unbound |Inconnu | Inconnu | [Lien vers le site](https://static.cinay.eu/htmldoc/Tutoriel%20DNS%20Unbound.html) |
| III | BIND9 | BERNIER François | 2012-2013 | [Lien vers le site](https://www.astronomie-astrophotographie.fr/COMPUTING/Administration-Ubuntu-Serveur-INSTALLATION-DNS-SERVEUR-BERNIER-FRANCOIS.pdf) | 
| IV | DNSmasq | Inconnu | Inconnu | [Lien vers le site](https://www.linuxtricks.fr/wiki/dnsmasq-le-serveur-dns-et-dhcp-facile-sous-linux) |
| V | PowerDNS | Stephane Arobase | Dernière modification: Le 21/03/2021 | [Lien vers le site](https://doc.ubuntu-fr.org/pdns) |
| VI | Configuration | Administration Ubuntu | Le 01/05/2022 | [Lien vers le site](https://doc.ubuntu-fr.org/bind9#:~:text=Le%20serveur%20BIND9%20est%20configur%C3%A9,conf.) | 