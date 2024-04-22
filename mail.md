## DNS

l2-6.zone

     $ORIGIN l2-6.ephec-ti.be.
     $TTL 86400
     @       IN      SOA     ns.l2-6.ephec-ti.be. admin.l2-6.ephec-ti.be. (
                             2024030902      ; Serial
                             3600            ; Refresh
                             1800            ; Retry
                             604800          ; Expire
                             86400           ; Minimum TTL
                             )
     
     ; Name servers
     @       IN      NS      ns.l2-6.ephec-ti.be.
     
     ; A Records
     _acme-challenge IN TXT  YE10ri0JeU93bUFEkB59lHue7Ax-HDb8Ax0U8kl8tOk
     @       IN      A       54.37.13.241
     @       IN      MX      10 mail.l2-6.ephec-ti.be.
     www     IN      A       54.37.13.241
     blog    IN      A       54.37.13.241
     ns      IN      A       54.37.13.241
     github  IN      CNAME   github.com.l2-6.ephec-ti.be
     mail    IN      A       54.37.13.241
     l2-6.ephec-ti.be. IN TXT "v=spf1 mx -all"
     mail._domainkey.l2-6.ephec-ti.be. IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
               "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA07QrTaQuoKGbvJDYTm9LmpIzKpsYqXapGu5Y1xvMHLvl6dTxn5fhqMr2+EHWovXl6EuQZhQfb3SB6AbkV/RYjhttLYz5XCN053zvt7H5sJpngDI8Osh2smMqLvkjZTOSB8yyjyLJrlJ2oI0fSYrSp0GwFl2AfxDfOZkas1/TYnwa7bVTMNiU1OwPhvc9qT5RO7DW9qFtvzThUe"
               "EaFOgvZ4UaQ+s8S7WDg5gm3nJKWuqY+Sh0sqSGAIoCZi5YsjXkGE1IzNVxBlJQn31Yc4Gchui8e6kOZrACrFf5oRBhsklX3Z9zRQGQXUxGDB4i2D/13+Fh0FaX8sDVrLAIbqaUqwIDAQAB" )  ; ----- DKIM key mail for mail.l2-6.ephec-ti.be
     _dmarc.l2-6.ephec-ti.be. IN TXT "v=DMARC1; p=none; rua=mailto:reports@mail.l2-6.ephec-ti.be; ruf=mailto:reports@mail.l2-6.ephec-ti.be; sp=none; ri=86400"
     ;

la configuration du DNS pour le serveur mail marche, on peut faire un dig.

## Serveur mail

compose.yaml :

     services:
       mailserver:
         image: ghcr.io/docker-mailserver/docker-mailserver:latest
         container_name: mailserver
         # Provide the FQDN of your mail server here (Your DNS MX record should point to this value)
         hostname: mail.l2-6.ephec-ti.be
         env_file: mailserver.env
         # More information about the mail-server ports:
         # https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/
         # To avoid conflicts with yaml base-60 float, DO NOT remove the quotation marks.
         ports:
           - "25:25"    # SMTP  (explicit TLS => STARTTLS, Authentication is DISABLED => use port 465/587 instead)
           - "143:143"  # IMAP4 (explicit TLS => STARTTLS)
           - "465:465"  # ESMTP (implicit TLS)
           - "587:587"  # ESMTP (explicit TLS => STARTTLS)
           - "993:993"  # IMAP4 (implicit TLS)
         volumes:
           - ./docker-data/dms/mail-data/:/var/mail/
           - ./docker-data/dms/mail-state/:/var/mail-state/
           - ./docker-data/dms/mail-logs/:/var/log/mail/
           - ./docker-data/dms/config/:/tmp/docker-mailserver/
           - /etc/localtime:/etc/localtime:ro
           - ../certificate:/etc/letsencrypt/live/mail.l2-6.ephec-ti.be/
         restart: always
         stop_grace_period: 1m
         # Uncomment if using `ENABLE_FAIL2BAN=1`:
         # cap_add:
         #   - NET_ADMIN
         healthcheck:
           test: "ss --listening --tcp | grep -P 'LISTEN.+:smtp' || exit 1"
           timeout: 3s
           retries: 0

### Certificat TLS

Nous avons réutilisé le certificat du TP web grâce au volume sur /etc/letsencrypt/live/mail.l2-6.ephec-ti.be/, le serveur mail trouve bien le certificat.

### test du serveur

On peut envoyer et recevoir des mails depuis le serveur avec thunderbird, par exemple avec l'adresse créée test2@l2-6.ephec-ti.be