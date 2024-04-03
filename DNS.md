# DNS

***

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
       file "/etc/bind/l2-6";
       allow-transfer {
         none;
       };
       inline-signing yes;
       dnssec-policy default;
     };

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

  file "/etc/bind/l2-6";

  allow-transfer {

  none;

  };

  inline-signing yes;

  dnssec-policy default;

};

## l2-6.zone

$TTL 86400
@       IN      SOA     l2-6.ephec-ti.be. admin.l2-4.ephec-ti.be. (

                        2024030901      ; Serial

                        3600            ; Refresh

                        1800            ; Retry

                        604800          ; Expire

                        86400           ; Minimum TTL

                        )

; Name servers
@       IN      NS      ns.l2-4.ephec-ti.be.


; A Records

@       IN      A       54.37.13.241

www     IN      A       54.37.13.241

blog 	IN	A	54.37.13.241

ns      IN      A       54.37.13.241	

github	IN 	CNAME	

;


## dockerfile

