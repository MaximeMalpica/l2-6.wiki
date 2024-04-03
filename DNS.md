# DNS

***

## named.conf

     options {
       directory "/var/cache/bind";
       // version statement for security to avoid hacking known weaknesses
       // if the real version number is revealed
       version "not currently available";
       allow-query { any; };
       allow-query-cache { none; };
       recursion no;
     };
     
     
     zone "l2-6.ephec-ti.be." {
       type master;
       file "/etc/bind/l2-6.zone";
       allow-transfer {
         none;
       };
       inline-signing yes;
       dnssec-policy default;
     };

Ici on fait en sorte que la zone piur l2-6.ephec-ti.be. utilise le bon fichier et on ajoute les deux lignes pour DNSSEC comme indiqué dans les consignes. On configure aussi le serveur pour interdire la récursion, la mise en cache etc comme dans les consignes.

## l2-6.zone

     $ORIGIN l2-6.ephec-ti.be.
     $TTL 86400
     @       IN      SOA     l2-6.ephec-ti.be. admin.l2-6.ephec-ti.be. (
                             2024030901      ; Serial
                             3600            ; Refresh
                             1800            ; Retry
                             604800          ; Expire
                             86400           ; Minimum TTL
                             )
     
     ; Name servers
     @       IN      NS      ns.l2-6.ephec-ti.be.
     
     ; A Records
     @       IN      A       54.37.13.241
     www     IN      A       54.37.13.241
     blog     IN    A    54.37.13.241
     ns      IN      A       54.37.13.241
     github    IN     CNAME    github.com.l2-6.ephec-ti.be
     ;

On indique le SOA l2-6.ephec-ti.be, le name server ns.l2-6.ephec-ti.be, et on donne l'IP du VPS pour tous les services sauf github qui renvoie à la page github du groupe.

## dockerfile

     FROM internetsystemsconsortium/bind9:9.18
     ADD ./named.conf /etc/bind/named.conf
     ADD ./l2-6.zone /etc/bind/l2-6.zone
     RUN chown -R bind:bind /etc/bind
     CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]

Dans ce dockerfile, on se base sur l'image "bind". On y copie les deux fichiers de configuration plus haut, on met l'utilisateur bind comme propriétaire du dossier /etc/bind pour qu'il puisse l'utiliser et finalement on lance le serveur bind.