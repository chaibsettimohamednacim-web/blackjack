========================================================================
             PROJET BLACKJACK & CARTES - GUIDE D'UTILISATION
========================================================================

Ce projet est composé de deux modules distincts gérés par Apache Ant :
1. "cartes" : La librairie de gestion des cartes.
2. "blackjack" : Le jeu utilisant la librairie cartes.


STRUCTURE DES DOSSIERS
----------------------
Les scripts Ant supposent que les deux projets sont côte à côte :
/workspace
    /cartes
        build.xml
        src/
        ...
    /blackjack
        build.xml
        src/
        lib/ (recevra cartes-0.1.jar automatiquement)
        ...

========================================================================
  MODULE 1 : CARTES (Librairie)
========================================================================
IMPORTANT : Ce module doit être compilé EN PREMIER car le module 
Blackjack en dépend.

Ouvrez un terminal dans le dossier 'cartes' :

1. COMPILATION ET INSTALLATION
   Cette commande compile le projet, crée le JAR, et copie automatiquement
   ce JAR dans le dossier 'lib' du projet Blackjack.
   > ant dist

2. LANCER LA DÉMO (MainClass)
   > ant run

3. LANCER LES TESTS (Test)
   > ant test

4. NETTOYER LE PROJET (Supprimer les fichiers compilés)
   > ant clean

========================================================================
  MODULE 2 : BLACKJACK (Jeu)
========================================================================
Une fois le module 'cartes' construit (via 'ant dist'), vous pouvez 
passer au Blackjack.

Ouvrez un terminal dans le dossier 'blackjack' :

1. COMPILATION
   > ant compile

2. CRÉATION DE L'EXÉCUTABLE (JAR)
   > ant dist

3. LANCER LE JEU
   > ant run

4. LANCER LE JEU EN ANGLAIS
   (Utilise la cible spécifique définie dans le xml)
   > ant run-english

5. LANCER LES TESTS
   > ant test

6. NETTOYER LE PROJET
   > ant clean

========================================================================
  DÉPANNAGE
========================================================================

ERREUR : "package cartes... does not exist" lors de la compilation du Blackjack.
CAUSE  : La librairie 'cartes-0.1.jar' n'est pas dans 'blackjack/lib'.
SOLUTION : 
   1. Allez dans le dossier 'cartes'.
   2. Exécutez la commande : ant dist
   3. Revenez dans 'blackjack' et relancez la compilation.
