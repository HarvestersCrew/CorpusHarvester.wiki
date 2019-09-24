## Search engine indexing

Search engine optimisation indexing collects, parses, and stores data to facilitate fast and accurate information retrieval
The purpose of storing an index is to **optimize speed and performance** in finding relevant documents for a search query. Without an index, the search engine would scan every document in the corpus, which would require considerable time and computing power.

### Index design factors

Major factors in designing a search engine's architecture include:

1. **Merge factors**  
    How data enters the index, or how words or subject features are added to the index during text corpus traversal, and whether multiple indexers can work asynchronously. The indexer must first check whether it is updating old content or adding new content. Traversal typically correlates to the data collection policy. Search engine index merging is similar in concept to the SQL Merge command and other merge algorithms.
2. **Storage techniques**  
    How to store the index data, that is, whether information should be data compressed or filtered.
3. **Index size**  
    How much computer storage is required to support the index.
4. **Lookup speed**  
    How quickly a word can be found in the inverted index. The speed of finding an entry in a data structure, compared with how quickly it can be updated or removed, is a central focus of computer science.
5. **Maintenance**  
    How the index is maintained over time.
6. **Fault tolerance**  
    How important it is for the service to be reliable. Issues include dealing with index corruption, determining whether bad data can be treated in isolation, dealing with bad hardware, partitioning, and schemes such as hash-based or composite partitioning,as well as replication.

### Index data structures

Search engine architectures vary in the way indexing is performed and in methods of index storage to meet the various design factors.

- Suffix tree  
    Figuratively structured like a tree, supports linear time lookup. Built by storing the suffixes of words. The suffix tree is a type of trie. Tries support extendible hashing, which is important for search engine indexing. Used for searching for patterns in DNA sequences and clustering. A major drawback is that storing a word in the tree may require space beyond that required to store the word itself. An alternate representation is a suffix array, which is considered to require less virtual memory and supports data compression such as the BWT algorithm.
- Inverted index   
    Stores a list of occurrences of each atomic search criterion, typically in the form of a hash table or binary tree.

- Citation index  
    Stores citations or hyperlinks between documents to support citation analysis, a subject of bibliometrics.
    
- Ngram index   
    Stores sequences of length of data to support other types of retrieval or text mining.
- Document-term matrix  
    Used in latent semantic analysis, stores the occurrences of words in documents in a two-dimensional sparse matrix.

### Compression

Generating or maintaining a large-scale search engine index represents a **significant storage and processing challenge**. Many search engines utilize a form of **compression** to reduce the size of the indices on disk. Consider the following scenario for a full text, Internet search engine.

It takes 8 bits (or 1 byte) to store a single character. Some encodings use 2 bytes per character
The average number of characters in any given word on a page may be estimated at 5

Given this scenario, an uncompressed index (assuming a non-conflated, simple, index) for 2 billion web pages would need to store 500 billion word entries. At 1 byte per character, or 5 bytes per word, this would require 2500 GB of storage space alone.


## Dublin Core meta data
The [Dublin Core](https://fr.wikipedia.org/wiki/Dublin_Core) an ISO norm providing a general meta data set to describe digital ressources. It is composed of 15 based descriptors (title, author, key word, description, date, language ...)

___

## Questions

One index by ressource type (video, text ...) or one index for all ressources ?

How high will be the size of our server(s) storage ?

What would be the best keys of the index to find back documents as faster as possible ?

## Sources

https://stph.scenari-community.org/doc/ind.pdf

https://fr.wikipedia.org/wiki/Indexation_automatique_de_documents
