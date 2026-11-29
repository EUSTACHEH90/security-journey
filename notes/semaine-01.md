
# Semaine 1
- Machine virtuelle Kali installée avec VirtualBox.
- Dépôt GitHub créé.
## Bandit niveau 0
Objectif : lire un fichier "readme" pour trouver le mot de passe du niveau suivant.
Commandes :
- ls : liste les fichiers du dossier
- cat readme : affiche le contenu du fichier
Ce que j'ai compris : ls montre ce qu'il y a, cat montre ce qu'il y a dans un fichier.

##Bandit niveau 1
Objectif : lire les fichiers "-" pour retrouver le mot de passe du niveau 2
Commandes:
-ls: liste les fichiers du dossier
-cat ./- : affiche le contenu du fichier "-"
Ce que j'ai compris : "."represente représente le répertoire actuel.
"/" sépare le répertoire du nom du fichier.
"-" est le nom du fichier. 
##Bandit niveau 2
Objectif : lire les fichiers "-" pour retrouver le mot de passe du niveau 2
Commandes:
-cd inhere: lire dans le dossier inhere
-ls -la: lister la liste des dossiers/fichiers détaillés avec (-l) ; et dossiers/fichiers cachés avec (-a)
-Pour -rw-r----- 1 bandit4 bandit3 33 Oct 25 13:37 ...Hiding-From-You: 
Élément	Signification
-rw-r-----	Permissions du fichier
1	Nombre de liens physiques
bandit4	Propriétaire
bandit3	Groupe
33	Taille en octets
Oct 25 13:37	Date de modification
...Hiding-From-You	Nom du fichier

-
Type

rw-
Propriétaire

r--
Groupe

---
Autres


2. Comprendre les trois catégories
Linux distingue trois catégories d'utilisateurs.

A. Propriétaire (User)

Dans ton exemple, le propriétaire est bandit4.

Il possède les permissions :
rw-


Cela signifie :
- r : il peut lire le fichier.
- w : il peut modifier le fichier.
- - : il ne peut pas l'exécuter.
B. Groupe (Group)

Dans ton exemple, le groupe est bandit3.

Ses permissions sont :
r--


Cela signifie :
- r : les membres du groupe peuvent lire le fichier.
- - : ils ne peuvent pas le modifier.
- - : ils ne peuvent pas l'exécuter.
C. Autres (Others)

Les autres utilisateurs possèdent :
---


Cela signifie qu'ils ne peuvent ni lire, ni modifier, ni exécuter le fichier.
