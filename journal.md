**TP06:**

**Etape1**: Création du depot

Le dépôt inventaire-legacy a été créé avec le script creer-depot.sh.

Branche principale : main

Hash du premier commit : 7a858c6ce4bf7979b87b80815f1b8b77416a4ec4



**Etape2:**

Repérage du fichier .env contenant une clé API.

Repérage du dossier target/ et du fichier Panier.java.bak.

Vérification de l'historique Git pour identifier les fichiers concernés.

Vérification des branches et des auteurs des commits.

Création de AUDIT.md pour noter les problèmes constatés et les corrections à prévoir.



**Etape3:**

Installation de git-filter-repo.

Création d'une copie de sauvegarde du dépôt.

Suppression du fichier .env de tout l'historique Git.

Vérification : aucune occurrence de .env dans l'historique.

Ajout de .env dans .gitignore pour éviter qu'il soit suivi à nouveau.

Création de .env.example sans valeur confidentielle.



**Etape4**:

Création du fichier **LICENSE** avec la licence MIT et **le copyright 2026 Ange et Fatoumata.**



**Étape 5** :

Publication du dépôt sur GitHub.

Invitation du binôme comme collaborateur.

Mise en place de la protection de la branche main avec une approbation obligatoire avant fusion.



**Étape 6** :

Création des issues pour les tâches restantes.

Création du **milestone v1.0.0.**

Création d'un tableau GitHub Projects avec les colonnes Todo, In Progress et Done.



**Étape 7** :

Création d'une branche nettoyage-fichiers et fusion de la PR après approbation.

Création d'une branche documentation et d'une PR.

Création d'une branche verification-panier et d'une PR.

Création d'une branche resolution-conflit et d'une PR.

Ajout du binôme comme reviewer pour les Pull Requests.





**Étape 8** :

Comparaison des branches arrondi et nouvelle-tva.

Identification d'un conflit sur la méthode totalTtc().

Décision de conserver une TVA **de 5,5 % avec un arrondi à deux décimales**.



**Étape 9** :

Fusion de la branche arrondi.

Fusion de la branche nouvelle-tva.

Résolution manuelle du conflit dans src/Panier.java.

Le conflit a été résolu en conservant la TVA de 5,5 % et l'arrondi à deux décimales.

Création du commit **c35d795** pour enregistrer la résolution.





**Étape 10** :

Création du fichier CHANGELOG.md.

Préparation de la version v1.0.0.

Préparation des notes de publication.

Création du tag annoté v1.0.0 et de la release GitHub (à réaliser après la fusion des Pull Requests).



**Étape 11** :

Création du fichier rex-fatoumata.md.

Rédaction du retour d'expérience sur les difficultés rencontrées et les compétences acquises.

Création du fichier rex-ange.md par mon binôme.

**Vérification du panier**

Le calcul du panier a été vérifié avec une TVA de 20 %.

Pour 15,50 € HT, le total TTC obtenu est de 18,60 €.

 
Version 1.0.0

Nouveautés
Documentation du projet avec README.md et CONTRIBUTING.md.
Ajout du fichier .env.example.
Organisation du travail avec GitHub Issues, Pull Requests et Milestone.

Améliorations
Nettoyage des fichiers inutiles.
Amélioration du calcul du panier.
Application d'une TVA de 5,5 % avec un arrondi à deux décimales.

Corrections
Suppression du fichier .env de l'historique Git.
Résolution du conflit entre les branches arrondi et nouvelle-tva.

tag v1.0.0
Tagger: Fatoumata LY <fly.bach2027@esaip.org>
Date:   Thu Dec 17 22:29:06 2026 +0100

Version 1.0.0

commit 8dbfefb2c56eaaf69d9112d8abb56b1fe65121ff (HEAD -> main, tag: v1.0.0, origin/main, origin/HEAD)
Merge: 783966d 98f7417
Author: Fatoumata LY <fly.bach2027@esaip.org>
Date:   Thu Dec 17 22:21:29 2026 +0100

    Merge pull request #8 from fat66-cyber/resolution-conflit

    Resolution conflit entre arrondi et nouvelle tva
