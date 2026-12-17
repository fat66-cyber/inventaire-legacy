AUDIT – TP06

Etape2

En regardant le dépôt, j'ai remarqué plusieurs choses à corriger avant de le mettre sur GitHub.



* Il manque un **fichier README** pour expliquer le projet.
* 
* Il n'y a pas de **fichier** **.gitignore** pour éviter d'ajouter certains fichiers au dépôt.
* 
* **Le fichier CONTRIBUTING** est absent, donc les consignes pour les personnes qui veulent participer ne sont pas indiquées.
* 
* Il manque également **une licence** pour préciser les conditions d'utilisation du projet.
* 
* Le **fichier .env** est présent dans le dépôt. C'est un problème car il peut contenir des informations privées.
* 
* Le **dossier target** contient des fichiers générés automatiquement qui ne sont pas nécessaires dans le dépôt.
* 
* Le **fichier Panier.java.bak** est une ancienne sauvegarde qui n'a pas besoin d'être conservée.



Avant de publier le projet, il faudra donc faire un peu de nettoyage, protéger les informations privées et ajouter les fichiers manquants.



Etape3:

Le **fichier .env** contient **une clé API liée au paiement**. Même s'il s'agit d'une clé de démonstration, elle ne doit pas être exposée dans un dépôt public. Il faudra la retirer de tout l'historique Git.



Le **dossier target/** a été ajouté dans un commit. Il faudra le retirer de l'historique et l'ajouter **au .gitignore** pour éviter qu'il soit suivi à nouveau.

Le fichier **Panier.java.bak** est présent dans l'historique alors qu'il s'agit simplement d'une copie de sauvegarde. Il faudra le supprimer du dépôt.



Si le dépôt avait déjà été public, il aurait également fallu changer la **clé API**, vérifier son éventuelle utilisation et prévenir les personnes concernées. Le nettoyage de l'historique n'aurait pas suffi.



Les auteurs des commits utilisent plusieurs formats de noms et différentes adresses e-mail. Il faudra vérifier les identités et harmoniser les informations des auteurs dans l'historique si nécessaire.





