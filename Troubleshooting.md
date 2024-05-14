# Identification du problème

Actuellement, notre serveur de messagerie ne peut pas recevoir de nouveaux e-mails provenant d'autre service de messagerie.

# Collecte de symptômes et outils utilisés

Les mails passent bien dans l'autre sens :
![2024-05-10_00h50m04s_Mail - ABRAHAM Louis - Outlook — Mozilla Firefox](https://github.com/MaximeMalpica/l2-6/assets/147056896/a9c55a6b-aaa0-4cc3-ad5f-63ad38c06c28)

On vérifie du côté DNS en testant ce service via la commande `dig mail.l2-6.ephec-ti.be` :
![2024-05-10_01h18m09s_~ : bash — Konsole](https://github.com/MaximeMalpica/l2-6/assets/147056896/07850213-9995-45cf-a6a8-cb1900d7fd94)

On observe qu'a ce niveau, le serveur renvoie bien mail.l2-6.ephec-ti.be. avec son adresse IP correspondante qui figure bien dans nos configurations.

Au niveau de wireshark on observent que les communication Smtp ne semble pas avoir de problème nous n’excluons cependant toujours aucune possibilités à ce stade , Nous avons procéder à l’enregistrement de la trace sur le vps ou est héberger le serveur mail sur son interface réseau eth0 avec la commande : `sudo tcpdump -i eth0 -w nom_du_fichier_capture.pcap`,En effet outlook peut nous joindre mais dans les échanges SMTP certaines information sensible peuvent être masquer dans notre capture wireshark, ce que nous soupçonnons ici.
 
![FZEFZEFZE](https://github.com/MaximeMalpica/l2-6/assets/127987331/dd1a5c78-5a26-444f-b1ab-dea05f01ba00)


Nous regardons donc les logs du container du serveur mail :
![2024-04-15_14h17m39s_(he202259) 54 37 13 241:49152 — Konsole](https://github.com/MaximeMalpica/l2-6/assets/147056896/b48a69f8-454f-451e-9746-6d5bffcd3116)

On peut observer dans les logs propre a notre service mail qu'un serveur d'Outlook à essayer de se connecter, mais il se produit une erreur : "Recipient address rejected: User unknown in local recipient table"; L'erreur indique que le serveur mail (dans ce cas, le serveur Outlook) a tenté d'envoyer un mail à une adresse e-mail spécifique, mais que cette adresse e-mail n'est pas reconnue comme étant valide sur le serveur de messagerie de destination.

1. "Recipient address rejected" signifie que l'adresse du destinataire a été rejetée.
2. "User unknown" indique que l'utilisateur associé à l'adresse e-mail n'est pas trouvé sur le serveur.
3. "in local recipient table" signifie que le serveur de messagerie a vérifié sa propre base de données locale des utilisateurs (ou destinataires) et n'a pas trouvé l'adresse e-mail dans cette table.

Les causes potentielle que nous avons notées sont ;

1. Erreur de saisie de l'adresse e-mail : Il est possible que l'adresse e-mail du destinataire ait été mal saisie ou qu'elle contienne des erreurs typographiques.

2. Adresse e-mail non existante : L'adresse e-mail du destinataire pourrait ne pas exister du tout, ou elle pourrait avoir été supprimée du serveur de messagerie.

3. Problèmes de configuration du serveur de messagerie : Il pourrait y avoir des problèmes de configuration sur le serveur de messagerie qui empêchent la reconnaissance des adresses e-mail valides.


![2024-04-15_14h17m39s_(he202259) 54 37 13 241:49152 — Konsole2](https://github.com/MaximeMalpica/l2-6/assets/147056896/c0adc6ce-cebf-4f6f-bd70-9c21d9371986)

Après un certain temps Outlook affiche que le mail n'a pas pu être envoyé :
![2024-05-10_00h50m24s_Mail - ABRAHAM Louis - Outlook — Mozilla Firefox](https://github.com/MaximeMalpica/l2-6/assets/147056896/e84db333-576b-4537-b34a-b21d03ecad02)

Nous constatons en multipliant les méthodes pour recouper les informations et voire si elle sont cohérente entre elle qu'il semble que nos constations sur l'origine du problème étayer par les logs sont correct à ce stade .

![egrgergerger](https://github.com/MaximeMalpica/l2-6/assets/127987331/3aaac1f1-b7b6-4ccc-baf7-16cbc3c25417)


# Analyse des symptômes

Après avoir effectué des vérifications approfondies, il semble que le dysfonctionnement ne soit pas lié au DNS, et aucune modification n'a été apportée à la configuration du serveur qui pourrait être à l'origine de ce problème.

En fait, le problème ne vient pas du serveur lui-même, mais du fait que l'adresse e-mail écrite en créant le compte n'était pas bonne :

![2024-05-10_00h50m24s_Mail - ABRAHAM Louis - Outlook — Mozilla Firefox2](https://github.com/MaximeMalpica/l2-6/assets/147056896/7291ace0-4a48-41da-90c0-c3ff4704aa24)

En lisant attentivement les log on comprend que louis2@mail.l2-6.ephec-ti.be ne marche pas puisque le serveur mail est le MX de l2-6.ephec-ti.be, pas de mail.l2-6.ephec-ti.be. Il faut donc crée les adresses avec @l2-6.ephec-ti.be , la réponse d'erreurs relayer par protonmail (message delivery status ) nous l'indique également. 

# Résolution du problème

Procédez à la création d'un nouveau compte utilisateur sur le serveur de messagerie en veillant à attribuer la bonne adresse électronique correspondant aux besoins spécifiques de l'utilisateur.
Il est également judicieux de supprimée l'ancien compte utilisateur . 

# vérification

Cette fois-ci on peut recevoir des mails sur le serveur , les messages d'erreurs dans les log on naturellement disparue et les services de messagerie  telle que outlook et proton mail ne renvoi plus de message d'erreur ; les e-mail sont donc selon toutes vraisemblance correctement envoyer:

![2024-05-10_00h52m20s_test1 - Mozilla Thunderbird](https://github.com/MaximeMalpica/l2-6/assets/147056896/13e3af59-47bc-4d56-8958-0e2be7c03bce)
![2024-05-10_00h51m47s_Mail - ABRAHAM Louis - Outlook — Mozilla Firefox](https://github.com/MaximeMalpica/l2-6/assets/147056896/e8f24b28-04f4-40ae-a18c-4f0b99c2aaa6)

