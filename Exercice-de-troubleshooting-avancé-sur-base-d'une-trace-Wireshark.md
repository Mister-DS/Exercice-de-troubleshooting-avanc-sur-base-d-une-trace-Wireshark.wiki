# Identification des échanges : 
1. On observe des requêtes DNS (des trames 1 à 4 et 18 à 21) : 

![image](https://github.com/user-attachments/assets/c3bcfb6a-3c34-448b-9ace-f1a16a49aceb)

![image](https://github.com/user-attachments/assets/4b7dc5ab-abbb-4de9-820e-a9924af5332f)

2. On observe une connexion TCP qui est initié entre le client et le serveur (trames 5 à 7) : 

![image](https://github.com/user-attachments/assets/cc83048c-0e39-4cd4-add1-489e7b637c7e)

3. Un échange IMAP (trames 9 - 17) pour récupérer des emails. 

![image](https://github.com/user-attachments/assets/d41422f0-40cb-4c48-8bc2-8acc8430765d)

# Possible origine du problème : 

## 1. Echec authentification IMAP : 

Trames 12, 16: Les réponses du serveur montrent que les tentatives d'authentification échouent avec des erreurs AUTHENTICATIONFAILED. Cela indique probablement un mot de passe invalide ou un changement de configuration au niveau du serveur.
Hypothèse : Une personne a modifié le mot de passe ou les paramètres d'authentification du compte utilisé par le directeur.

Trame 12 : 
![image](https://github.com/user-attachments/assets/cdcc33b2-8b4b-4990-8f82-4d2c0c990c1f)

Trame 16 : 
![image](https://github.com/user-attachments/assets/aaec38b3-2d9a-4114-9dbc-e0ce11100855)


## 2. Impossible d'envoyer des mails : 

Trames 18 à 21 : Les requêtes DNS pour le serveur SMTP smtp.woodytoys.lab échouent avec une réponse "No such name". Cela indique un problème DNS.
Hypothèse : Une personne a supprimé ou modifié les enregistrements DNS liés au serveur SMTP.

![image](https://github.com/user-attachments/assets/4acbfa50-569f-405c-8132-07815b3e2728)


# Proposition de solutions : 
1. Accéder au serveur DNS pour vérifier et corriger les enregistrements relatifs à smtp.woodytoys.lab.
2. Récupérer ou réinitialiser le mot de passe root pour examiner la configuration du serveur IMAP et vérifier les comptes/mots de passe.

 