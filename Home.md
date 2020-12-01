Scénario:

Les postes de travail de mon entreprise sont gérés par Active Directory. Mon entreprise dispose d'un site distant qui ne contient qu'une dizaine de  personnes. Étant donné la petite taille de ce site, jusqu'à présent les 10 postes de travail de ce site étaient gérés à part sans Active Directory, mais les employés se plaignent de ne pas pouvoir accéder à tous les services de l'entreprise.

L’objectif est de pouvoir aussi gérer ces postes distants via l’AD. Pour cela, on a créé une connexion VPN entre les deux sites pour intégrer les postes de travails du site distant dans le réseau local mère. On a installé un contrôleur de domaine en lecture seule (RODC) sur le site distant afin que ces dix employés est aussi un accès aux ressources de l'entreprise. Ensuite, il faut créer des comptes AD et intégrer les 10 employés du site distants.

Contexte:

Dans le but d'illustrer l'automatisation de tâches d'administration redondantes, on a créé deux scripts qui vont permettent d'automatiser la gestion des utilisateurs dans un environnement Active Directory. Ces scripts ont pour intérêt, de permettre à l'administrateur de créer des comptes utilisateurs des 10 employés du site distant dans Active Directory en évitant les erreurs de saisie et en gagnant du temps, et aussi de créer un compte utilisateur lorsqu'un ou deux nouveaux employés intègrent un des deux sites. 

Explication des scripts:

- Le premier script CompteUtilisateur.py (script interactif), va permettre la création d'un nombre limité d'utilisateurs (un ou deux, voir trois utilisateurs) dans une unité d'organisation et dans un groupe. 
Pour ce faire, on a utilisé la boucle "While".
En effet, en saisissant la réponse à la question posée, "Souhaitez-vous ajouter un utilisateur (oui/non)?", tant que la réponse saisie est "oui", on saisit les paramètres prénom et nom de l'utilisateur à créer, et le script se chargera de créer l'utilisateur automatiquement en complétant automatiquement les paramètres nom complet (prénom et nom) et nom d'ouverture de session (première lettre du prénom + nom de l'utilisateur). On peut ainsi créer plusieurs utilisateurs mais la tâche deviendra fastidieuse. D'où la mise en place du deuxième script.

- Le deuxième script MassUserCreate.py va permettre la création de plusieurs utilisateurs en même temps dans une unité d'organisation qu'on a nommé "Distant" et dans un groupe nommé "G_Distant" à l'aide d'un fichier csv.
Pour ce faire, on a utilisé la boucle "For". Cette boucle va permettre de lire le contenu de tout le fichier csv ligne par ligne en récupérant à chaque fois chaque paramètre de la ligne séparé par une virgule et en l'affectant dans chaque variable correspondante et créant ainsi, pour chaque ligne le compte utilisateur grâce aux paramètres récupérés. Ces comptes sont crées avec un mot de passe par défaut (Azerty1#) que l'utilisateur changera lors de sa première connexion.

N.B: Ce fichier .csv doit être dans le même répertoire que le script pour permettre sa prise en compte. 
On peut également utiliser le fichier .txt à condition de modifier l'extension dans le script sur la ligne 70. Remplacer users.txt par users.csv (users étant le nom du fichier).
Vous devrez disposer d'un contrôleur de domaine de niveau fonctionnel Windows serveur 2016 et d'un rôle ADDS.

     

