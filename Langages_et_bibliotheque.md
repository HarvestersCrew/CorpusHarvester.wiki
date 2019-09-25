# Recherche de langage & bibliothèques utiles.

Tâche en question :
- stocker une grosse quantité de données, notamment média, sur l'ordinateur qui execute le prgm.
	- voire sur plusieurs machines ? Cas distribué.
Contrainte principale :
- indexation rapide

## Une première idée : les Bases de Données
L'état de l'art en matière d'indexation est sûrement celle qu'on trouve sur les SGBD.
(Système de gestion des BDD)
Mais : on est dans un cas où ce que l'on veut stocker c'est des fichiers !
La question se complexifie.
Le consensus semble être que, si le stockage de fichiers binaires est possible dans une base de données classique, si ces fichiers sont gros et/ou nombreux, ça peut être une mauvaise idée.
(Mauvaise performance, obligé de convertir les fichiers en 'blob' à l'entrée et en sortie)...
Puisque nos fichiers sont assurément nombreux et certainement gros, on préfera éviter des SGBD.

## Protocol Buffer
Fait par Google, mais libre !
Protocol Buffers (a.k.a., protobuf) are Google's language-neutral, platform-neutral, extensible mechanism for serializing structured data. You can find protobuf's documentation on the Google Developers site.
Syntaxe propre pour décrire les données.

## Ion
Fait par Amazon :(
		"
		Amazon Ion is a richly-typed, self-describing, hierarchical data serialization format offering interchangeable binary and text representations.
		The text format (a superset of JSON) is easy to read and author, supporting rapid prototyping.
		The binary representation is efficient to store, transmit, and skip-scan parse.
		"

## Apache Kafka
Plus orienté streaming mais peut être contingent à notre cas d'utilisation.
Kafka is used for building real-time data pipelines and streaming apps. It is horizontally scalable, fault-tolerant, wicked fast, and runs in production in thousands of companies.
Agnostique du langage.

# Hierarchical Data Format
Ensemble de types de fichiers (hdf4, hdf5)
API officielles pour C, C++, FORTRAN et Java.
Binding tiers pour tous les langages possibles et imaginables.
Uniquement binaire.
Peut être plus adapté aux données pures qu'aux fichiers déjà existants.

## Misc
GDAL
https://gdal.org/
GDAL (Geospatial Data Abstraction Library) est une bibliothèque libre permettant de lire et de traiter un très grand nombre de format d'images géographiques

LEMON
Fait par des physiciens plus intelligents que nous.
https://github.com/etmc/lemon
"We introduce Lemon, an MPI parallel I/O library that is intended to allow for efficientparallel I/O of both binary and metadata on massively parallel architectures." 
Bibliothèque C/MPI donc utilisable en C et peut être C++ ?
Date d'aout 2019 !
Peut être fait pour des systèmes plus gros que le notre ? Testé avec 32 768 processeurs.
Utilise le format C-LIME/ LIME = Lattice QCD Interchange Message Encapsulation
"LIME is a simple packaging scheme for combining records containing ASCII and/or binary data. Its ancestors are the Unix cpio and tar formats and the Microsoft Corporation DIME (Direct Internet Message Encapsulation) format. It is simpler and allows record sizes up to $2^{63}$ bytes, making chunking unnecessary for the foreseeable future." 

Page wikipedia intéressante : Comparison of data-serialization formats
"https://en.wikipedia.org/wiki/Comparison_of_data-serialization_formats"
