In order to download files, we need to think about our system and deal with different issues. 

When we want to download a file, we need to assign to a process a task. Several practices exist. The first one consist of given only one process to download file one by one. This solution allows us to give to this process all the bandwidth of our computer. However, when we download a file, the server can have a limited bandwidth. Therefore, we couldn't take all the benefit of our bandwidth. Moreover, when we download a file, we could have an error and we need to manage this one. Indeed, the ressource could be available but we had an error of network. Then, we can reload the download but it will take the process of download.

In order to maximize our bandwidth and deal with errors, one of the solution is to use multiple processes which download a specific file for each of them. This allow us to parallelize all the download. 
Besides each process can manage his own error. Indeed, it's possible that one or multiple download have an issue. Then, each process can manage this one and do a different process. This allow us to continue to download and to manage error. 
However the drawback of this architecture is that if we create too much process, we can have some difficulties from our system, because there are too much process. And, we can have some issue from our bandwidth. Indeed, we need to manage the number of process that we created, because if we create too much process no one can have enought traffic to download.


## Library

- libcurl (C++)