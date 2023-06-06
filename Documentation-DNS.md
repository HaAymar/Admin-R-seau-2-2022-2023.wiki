# SOA public 
## Création du SOA public 
Le SOA publique est chargé de géré les requêtes qui sont reçu sur le port 53 de notre VPS. Il devra résoudre les noms de domaines pour notre nom de domaine. 
```

options {
        directory "/etc/bind";
        # Configuration des Ip qui vont ecouter yes
        listen-on-v6 { any; };
        listen-on port 53 { any; };
        allow-query { any; };

        # Empeche le transfert de zone vu qu'il n'y a qu'un serveur pour cette zone
        allow-transfer {
                none;
        };

        pid-file "/var/run/named/named.pid";

        # Empeche la recursion pour eviter les attaque DDOS
        allow-recursion { none; };
        recursion no;

        # Active le DNSsec
        # dnssec-enable yes;
        # dnssec-validation auto;
};

#Zone utiliser, le chemin de cette zone, type de zone
zone "mmes-4.ephec-ti.be" IN {
    type master;
    file "/etc/bind/mmes-4.ephec-ti.be.signed";
};

#Log pour la gestion des erreurs
logging {
        channel "misc" {
            file "/var/log/named/misc.log" versions 4 size 4m;
            print-severity YES;
            print-category YES;
        };
        channel "query" {
            file "/var/log/named/query.log" versions 4 size 4m;
            print-time YES;
            print-severity NO;
            print-category NO;
        };
        category default {
            "misc";
        };
        category queries {
            "query";
        };
};
```

Dans le fichier de zone, on spécifie nos différents service accessible en public avec la même adresse IP (celle du VPS).

```
$ORIGIN mmes-4.ephec-ti.be.
$TTL    604800
@   IN  SOA  mmes-4.ephec-ti.be. admin.mmes-4.ephec-ti.be. (
         2022060701     ; Serial
              43200     ; Refresh
               7200     ; Retry
            2419200     ; Expire
              86400 )   ; Negative Cache TTL



;NS
mmes-4.ephec-ti.be.          IN         NS      ns.mmes-4.ephec-ti.be.
ns.mmes-4.ephec-ti.be.       IN         A       79.137.34.192
mmes-4.ephec-ti.be.          IN        MX     10    mail.mmes-4.ephec-ti.be.

;Web
www                         IN         A       79.137.34.192
```

Pour notre Dockerfile, on utilise l'image de bind9 sur laquelle on va ajouter des fichier qu'on a configurer avant. On expose aussi le port 53 qui correspond au port sur lequel le vps récupère les requêtes.  
```
FROM ubuntu:latest

RUN apt update && apt upgrade -y
RUN apt install bind9 bind9utils dnsutils net-tools -y
RUN apt install iputils-ping -y

RUN apt install nano -y

COPY woodytoysa.com /etc/bind/woodytoysa.com
COPY named.conf /etc/bind/named.conf

RUN mkdir /var/log/named
RUN touch /var/log/named/misc.log /var/log/named/query.log
RUN chown -R root:bind /var/log/named

WORKDIR /etc/bind

EXPOSE 53/udp
EXPOSE 53/tcp

#ENTRYPOINT ["tail" , "-F" , "/dev/null"]
#CMD ["named", "-c", "/etc/bind/named.conf"]
#CMD ["/usr/sbin/named", "-g"]
CMD ["named" , "-c", "/etc/bind/named.conf" , "-g"]
```

## Débeug 

* En cas de problème avec notre servie on utilise les log pour trouver la source de l'erreur et pour y accéder on utilise :
`docker logs <le nom de votre conteneur>`
* Pour ce qui est des erreur de zone les commandes 'checkconf' et 'checkzone' peuvent aider également :   
     named-checkzone : vérifie l'encodage des zones (si la zone existe)   
     named-checkconf : vérifie le fichier de configuration

# Service interne
Pour les services interne, donc ceux qui ne sont accessible que depuis l'intérieur du réseau, nous avons mis en place un docker compose qui nous permet de lancer tout les services en même temps et de les réparer plus simplement. Associer au docker compose on a des Dockerfile plus simple mais que garde le même fonctionnement que pour le SOA public.
```
version: "2.2"

services:
    resolver:
        build:
            context: ./resolver
            dockerfile: Dockerfile
        networks:
            local_network:
                ipv4_address: 192.168.0.2
        volumes:
            - ./resolver/named.conf:/etc/bind/named.conf
        container_name: resolver

    soa:
        build:
            context: ./soa
            dockerfile: Dockerfile

        networks:
            local_network:
                ipv4_address: 192.168.0.3
        ports:
            - "53:53/tcp"
            - "53:53/udp"
        volumes:
            - ./soa/named.conf:/etc/bind/named.conf
            - ./soa/intranet.mes-woodytoys.lab:/etc/bind/intranet.mes-woodytoys.lab

        container_name: soa_interne_container
    samba:
        build:
            context: ./samba
            dockerfile: Dockerfile
        networks:
            local_network:
                ipv4_address: 192.168.0.4
        ports:
            - "139:139"
        container_name: samba

    direction:
        build:
            context: ./user
            dockerfile: Dockerfile
        networks:
            local_network:
                ipv4_address: 192.168.0.5
        container_name: direction

    compta:
        build:
            context: ./user
            dockerfile: Dockerfile
        networks:
            user_network:
                ipv4_address: 192.168.1.2
        container_name: compta

    commerciaux:
        build:
            context: ./user
            dockerfile: Dockerfile
        networks:
            user_network:
                ipv4_address: 192.168.1.3
        container_name: commerciaux

    secretariat:
        build:
            context: ./user
            dockerfile: Dockerfile
        networks:
            local_network:
                ipv4_address: 192.168.0.6
        container_name: secretariat

    atelier:
        build:
            context: ./user
            dockerfile: Dockerfile
        networks:
            user_network:
                ipv4_address: 192.168.1.4
        container_name: atelier

networks:
    local_network:
        ipam:
            driver: default
            config:
                - subnet: 192.168.0.0/24
                  gateway: 192.168.0.1
    user_network:
        ipam:
            driver: default
            config:
                - subnet: 192.168.1.0/24
                  gateway: 192.168.1.1
```
## Resolver
Pour notre resolver on a créer un fichier de configuration personnaliser afin que le resolver puisse traiter les demandes des utilisateur et les rediriger vers le service qui correspond. Parmi les configuration on peut retrouver deux zones qui permettent de renvoyer des requêtes vers notre dns que ce soit par le nom ou par l'ip (intranet.mes-woodytoys.lab et 0.168.192.in-addr.arpa).

```
options {
        directory "/var/cache/bind";
        auth-nxdomain no;
        allow-recursion {
                127.0.0.1/32;
                192.168.0.0/24;
                192.168.1.0/24;
                192.168.2.0/24;
                192.168.3.0/24;
                192.168.4.0/24;
                192.168.5.0/24;
        };
         allow-query{
               127.0.0.1/32;
                192.168.0.0/24;
                192.168.1.0/24;
                192.168.2.0/24;
                192.168.3.0/24;
                192.168.4.0/24;
                192.168.5.0/24;
        };
        forwarders{
                8.8.8.8;
                8.8.4.4;

        };

        listen-on {
                 any;
        };
        listen-on-v6 {
                none;
        };

        pid-file "/var/run/named/named.pid";
        allow-transfer {
                none;
        };
        //dnssec-enable no;
        dnssec-validation no;

};

zone "mes-woodytoys.lab" IN {
        type forward;
        forwarders { 79.137.34.192; };
        forward only;
};


zone "intranet.mes-woodytoys.lab" IN{
        type forward;
        forwarders { 192.168.0.3; }; //addresse du soa
        forward only;

};

zone "0.168.192.in-addr.arpa"{

        type forward;
        forwarders { 192.168.0.3; };
        forward only;
};

zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
        type master;
        file "db.local";
        allow-update { none; };
        notify no;
};

zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
        allow-update { none; };
        notify no;
```

# SOA interne
La configuration de ce service est assez similaire à la configuration du SOA public a quelque détails près. On possède 2 fichier de zone ("normal" et revers)

```
options {
        directory "/var/cache/bind";

        allow-query {
                192.168.0.2; //resolver
        };

        listen-on {
                127.0.0.1;
                192.168.0.3;//soa

        };
        listen-on-v6 { none; };

        pid-file "/var/run/named/named.pid";

        allow-recursion {none;};
        recursion no;
        //dnssec-enable no;
        //dnssec-validation no;

};

//Interne
zone "intranet.mes-woodytoys.lab" {
        type master;
        file "/etc/bind/intranet.mes-woodytoys.lab";
};

zone "0.168.192.in-addr.arpa" IN{

        type master;
        file "/etc/bind/0.168.192.in-addr.arpa";
```

On a ici les adresse liée au différent service accessible en interne 
```
$ORIGIN intranet.mes-woodytoys.lab.
$TTL 86400      ; 1 day
@                       IN SOA  ns.intranet.mes-woodytoys.lab. aymar.mes-woodytoys.lab. (
                                1          ; serial
                                21600      ; refresh (6 hours)
                                3600       ; retry (1 hour)
                                604800     ; expire (1 week)
                                86400      ; minimum (1 day)
                                )
;
@               IN      NS      ns.intranet.mes-woodytoys.lab.
@                       IN          A       192.168.0.3

ns              IN      A       192.168.0.3
samba           IN      A       192.168.0.4
```
On a ici le même fichier que ci-dessus à l'exception qu'on s'occupe des requêtes reverses (PTR).
```
$ORIGIN 0.168.192.in-addr.arpa.
$TTL 86400
@               IN     SOA      ns.intranet.mes-woodytoys.lab.     aymar.mes-woodytoys.lab. (
                                2001062501
                                21600
                                3600
                                604800
                                86400
)

@       IN     NS       ns.intranet.mes-woodytoys.lab. ;

2               PTR             resolv.intranet.woodytoys.lab.
3               PTR             ns.intranet.mes-woodytoys.lab.
```

## Erreurs fréquentes et solutions (troubleshooting)
Une erreur fréquente est qu'un "dig" vers un nom de domaine n'aboutit pas (aucune réponse renvoyée). Dès lors, il faut aller vérifier le fichier de configuration et le fichier de zone avec les outils suivants :    

* named-checkzone : vérifie l'encodage des zones (si la zone existe)
* named-checkconf : vérifie le fichier de configuration    
Une bonne aide pour le troubleshooting est d'aller vérifier le fichier de logs des conteneurs en tapant la commande suivante :    

docker logs