# Sommaire :  

#### [1. Différences traducteur/éditeur](#1-différences-traducteuréditeur-1)
#### [2. Interface et fonctionnement](#2-interface-et-fonctionnement-1)
#####             [2.1. Le bloc principal](#21-le-bloc-principal-1)
######                         [2.1.a. Totaux](#21a-totaux-1)
######                         [2.1.b. Menu secondaire](#21b-menu-secondaire-1)
#####             [2.2. Les champs de contrôle supplémentaires](#22-les-champs-de-contrôle-supplémentaires-1)
######                         [2.2.a. Cohérence d’une traduction](#22a-cohérence-dune-traduction-1)
######                         [2.2.b. Cocher les avertissements en rouge](#22b-cocher-les-avertissements-en-rouge-1)
######                         [2.2.c. Afficher Tout ou Les avertissements](#22c-afficher-tout-ou-les-avertissements-1)
#####             [2.3. Entête fixe](#23-entête-fixe-1)
#####             [2.4. Les avertissements](#24-les-avertissements-1)
#####             [2.5. L’info-bulle sans avertissement](#25-linfo-bulle-sans-avertissement-1)
#####             [2.6. Aide sous l’éditeur](#26-aide-sous-léditeur-1)

    
    

# 1. Différences traducteur/éditeur  

Selon que vous soyez traducteur ou éditeur, l’interface aura quelques différences même si peu nombreuses :  

![interface](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/ux.jpg)  


# 2. Interface et fonctionnement

## 2.1. Le bloc principal

Le principal élément d’interface est le bloc sur fond Lilas apparaissant sous la barre de filtres de Translate.  
  

### 2.1.a. Totaux    

En rouge et majuscule est inscrit le nombre total d’éléments à vérifier.  
En dessous sont indiqués 3 sous-totaux :  
* Les mots déconseillés ou mal orthographiés
* Les apostrophes droites
* Les caractères à vérifier  

![totaux : nombre d’erreurs dans chaque catégorie](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/totaux.jpg)  

Si l’un d’entre eux n’apparait pas, c’est tout simplement qu’il n’y a pas d’éléments de ce type ayant fait remonter un avertissement sur la page.  
L’analyse s’applique uniquement aux lignes de traduction affichées sur la page en cours. Si vous souhaitez avoir des totaux pour l’ensemble d’une traduction il vous faudra au préalable modifier [vos paramètres sur votre compte Translate](https://translate.wordpress.org/settings/) et paramétrer un nombre d’éléments par page assez important.  

L’option « Masquer la légende » vous permettra de masquer le texte de présentation situé sous les totaux qui sert essentiellement à expliquer succinctement les niveaux d’importances des erreurs soulignées par SPTE.  
Cette option est directement accessible en cliquant sur ce lien dans l’interface et est très utile pour alléger l’interface.  
  
Avant :  

![Option Masquer la légende](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/option-masquer-legende.jpg) 

Après :  

![Légende masquée](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/legende-masquee.jpg) 
  
  

### 2.1.b. Menu secondaire    

Le menu secondaire composé de pictogrammes permet d’accéder rapidement :

* Au glossaire officiel de la locale sur laquelle vous êtes
* Aux règles typographiques de la langue française si vous êtes sur la locale fr-FR, sinon vous ne verrez pas ce menu
* A la page d’analyse de la cohérence de la locale sur laquelle vous êtes
* D’activer/désactiver l’entête fixe (sticky header)
  
![Menu secondaire](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/menu-secondaire.jpg) 
    
  
## 2.2. Les champs de contrôle supplémentaires

SPTE ajoute sous le bloc principal plusieurs champs de contrôle permettant différentes actions suivant que vous êtes traducteur ou éditeur.  
    
  

### 2.2.a. Cohérence d’une traduction    

Un premier champ de saisie vous permet de vérifier rapidement la cohérence d’une traduction en saisissant le mot en anglais.  

![Cohérence d’une chaîne](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/coherence-recherche.jpg)  
  

Les résultats s’affichent dans une fenêtre surgissante (popup) et les touches Entrée et Échappement permettent respectivement d’exécuter le bouton Vérifier, et de fermer la fenêtre surgissante.  

![Popup cohérence](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/popup-coherence.jpg) 
    
  
### 2.2.b. Cocher les avertissements en rouge    

![Cocher les avertissements en rouge](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/cocher-avertissements-en-rouge.jpg) 

Si vous êtes éditeur, cette case à cocher vous permettra de cocher automatiquement toutes les lignes ayant des avertissements de première importance (en rouge) : les mots déconseillés ou mal orthographiés et les apostrophes droites. Cette option ne permet pas de cocher automatiquement les avertissements sur les caractères car ces derniers doivent obligatoirement être vérifiés (par un humain).

Si vous êtes traducteur, vous ne verrez pas ce champs.  
    
  
### 2.2.c. Afficher Tout ou Les avertissements    

![Afficher Tout ou Les avertissements](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/afficher-les-avertissements.jpg) 

Ce bouton radio vous permet de n’afficher que les lignes ayant des avertissements SPTE et de masquer les autres. Par sécurité, si vous êtes éditeur et si vous avez au préalable coché manuellement des lignes dans la table, elles seront automatiquement décochées par SPTE si vous cliquez ensuite sur N’afficher que les avertissements.  
    

## 2.3. Entête fixe

Lorsque vous faites défiler la page, l’entête se fixe au haut de page afin de vous permettre d’avoir toujours accès aux contrôles et aux totaux.
Ces derniers se mettent en effet à jour à chaque saisie de traduction (pour les traducteurs), à chaque modification de statut (pour les éditeurs).

Un bouton permettant de remonter en haut de page est disponible en bas à gauche de l’écran.

Le bouton « Épingle » disponible dans le menu secondaire vous permet de désactiver l’entête fixe.

![Entête fixe](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/defilement.jpg) 
    

## 2.4. Les avertissements

Comme vu précédemment dans le paragraphe sur les totaux, SPTE affiche 3 types d’avertissements :   

* Les mots déconseillés ou mal orthographiés
* Les apostrophes droites
* Les caractères à vérifier  

Les caractères que vérifie SPTE sont nombreux et listés sur la page des [règles de typographie française](https://fr.wordpress.org/team/handbook/traduire-wordpress-en-francais/les-regles-typographiques-utilisees-pour-la-traduction-de-wp-en-francais/).  
Lorsque vous survolez un avertissements, une info-bulle sur fond noir apparait et vous indique quelle est l’erreur possible sur le caractère ou le mot concerné en relation avec ces règles, ou le glossaire officiel s’il s’agit d’un mot.  
Cette info-bulle apparait aussi en naviguant au clavier lorsque l’avertissement prend le focus.
De même, cette info-bulle est lue par les lecteurs d’écran puisque contenue dans un `aria-label`.

Avertissement sur caractère :  
![Avertissement sur caractère](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/message.jpg)  

Avertissement sur mot :  
![Avertissement sur mot](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/message2.jpg)  

## 2.5. L’info-bulle sans avertissement  

Au survol de la dernière cellule d’une ligne de traduction (celle contenant le lien Details) apparait une info-bulle noire affichant la traduction sans les avertissements de SPTE : 
Cette information permet de mieux visualiser le texte rédigé par le traducteur car il est parfois difficile de visualiser l’erreur remontée par SPTE. C’est aussi la raison pour laquelle elle s’affiche en dessous de la traduction, pour comparer les 2 textes, celui avec les avertissements, celui sans.
Le texte est très légèrement agrandi et en blanc sur fond noir pour en améliorer la visibilité.

![info-bulle sans avertissement](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/popupnoire.jpg)  
    
## 2.6. Aide sous l’éditeur

Lorsque vous entrez en modification d’une traduction, SPTE ajoute une copie de la traduction avec les avertissements sur fond gris afin de vous permettre de visualiser les erreurs à corriger : 

![aide en modification](https://raw.githubusercontent.com/Association-WPFR/SPTE/refonte/3.0/assets/wiki/clone.jpg)  
