
Reunion 25/09/2019
===


## Regis : Politique téléchargement
---
### Solution 
Politique de re-téléchargement si échoue encore => signalé => Si plusieurs échec => signal pour informer problème de la source/connection
Système de "maître des erreurs"

### Remarque 
Contrôle sur le débit ? => 
Controleur avec variable interne ?
-> Bourriner et/ou monopoliser la bande passant => Limite de débit 
Option dans les paramètres 0 : limitées sinon bande passante max allouées
Dépends de l'environnement => Machine virtuel ou ordinateur personnel => décidera de la politique
Fichier configuration en lecture seul pour l'INSA
Installer a un endroit. Exploiter la bande passante de plusieurs machines
Détail des sources : TODO 

## Thibault : Parallelisme des tâches
---
### Solution
Paralleliser les téléchargements avec nb téléchargement max par défauts => Emule ? 
Priorité => File ? Customiser avec options
Autre série de thread => Traite et enregistre les fichiers

### Remarque 
Logiciel de téléchargement avec source distribué librement => EMULE Cricri ! 

## Marie : Source de données 
---
### Solution
Réseaux sociaux/plateformes vidéo : 
- Youtube =/= CGUs l'interdisent
- Vimeo/Dailymotion => Uniquement certaine vidéo en flux de bytes.
- Instagram => Possible pour domaine publique mais application validé par Instagram
- Twiter => Possible de récupérer texte/vidéo/image via URL (limite de requête)
Token pour les APIs !
### Remarque
- Voir les anciennes applications approuvé par instagram pour la recherche
- WikiCommons ? 
- Voir le son : 
    - SoundCloud
- Priorité à image/texte/vidéo
- Système de plugin a voir plus tard
- -> Faire un POC avec une source unique / traitement unique pour voir les limites/problèmes

## Hugo : Langages + bibliothèques 
---
### Solution
- Un peu trop tôt ? Après définir les politiques d'index/téléchargements etc
- Bases de données : SQL / Limon-> Données scientifique en masse
- Extensions/formats de fichier : Téléchargement -> ION de Amazon (Super-ensemble JSON : lecture en text ou binaire + compacte)
- C++ -> Toutes les bibliothèques
### Remarque 
- Voir les bases NOSQL pour différents format fichier + plusieurs machines
- Voir si montage réseau ou bien plusieurs machines
- Où sont stocké les fichiers ? TODO 
- A voir avec philippe pour l'indexation : TODO
## Julien : Système d'indexation de l'index
### Solution
- Pas mal de facteur
- Compression => Réduire la taille de l'index pour le stocker : Plus il y a de fichier plus l'index grossi
- Beaucoup de travail de compression + traitement ? Rentabilité ?
### Remarque 
- AZUR MEDIA INDEXER
- Index par type de fichier pour sûr 
- Vidéo => Qualité/durée/ Dresser une liste des trucs pertinents
- Image avec méta données : quelque chose qui analyse l'image et prédit les tags/métadonnées et qui apprends a indexer les images
