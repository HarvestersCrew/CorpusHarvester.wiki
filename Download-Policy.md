In order to download files, we need to think about our system and deal with different possible issues. When we want to download a file, we need to assign to a process a task. Several practices exist. 

## Manage the bandwidth

First of all, we can allow to only one process to **download file one by one**. This solution allows us to give to this process **all the bandwidth** of our computer. However, when we download a file, the server can have a limited bandwidth. Therefore, we couldn't take all the benefit of our bandwidth.
In order to maximize our bandwidth, one of the solution is to use multiple processes which download a specific file for each of them. This allow us to **parallelize all the download**.

## Policy of errors

When we download a file, we could have an error and we need to manage this one. Indeed, the resource could be available but an error of network happen. We need to think of how we can manage this possibility. One of the solution could be to **download again this resource**. Indeed, this error could be just an transfer error. However, when we did a download, we need to check the integrity of our data in order to avoid corruption of our file. In the policy of download again the resource, we need to not block our process. Indeed, we can imagine that a resource couldn't be download, due to a file corruption or an error from the server. When this occur, we need to inform the user that we receive an error and this can maybe indicate to the user that the next download from the same website will not be available. This leads us to a policy of **ignoring the file not available**. 


In a single process architecture, we could have an important issue in case of an error. Indeed, this **can block us** to download any other file in a **policy of retry to download**. Thus, in this case, the policy of ignoring the file could be more interesting. Indeed, if we manage an error, we can lose in speed of download files.

## Multiple process architecture

In a multiple process architecture, each process can manage his own error. Indeed, it's possible that one or multiple download have an issue. Then, each process can manage this one and do a different process according the issue. This allow us to download continuously and to manage errors. In this case, we should have a **policy of manage error**. 

## Multiple process download issues

However the drawback of this architecture is that if we create too much process, we can have some difficulties from our system, because there are too much process. And, we can have some issue from our bandwidth. Indeed, we need to manage the number of process that we created. Because, if we create too much processes none of them could have enough traffic attribute for their downloads.

## Storage bandwidth

If the bandwidth is not an issue, we could have a problem with the storage of our data. Here, I don't speak about the size of our disk, but in term of storage bandwidth. Indeed, if the speed of download is too important, but the storage rate isn't enough, we can have a bottleneck. In this situation, we need to take care of the download rate. For this purpose, we need to configure our system based on the architecture available. 

To avoid this issue, we could possibly have a setting menu available for the user in order to configure the available architecture. Moreover, in order to simplify the user's process, we could imagine a process which look at the current architecture and check the bandwidth available. This process allows us to have a control of our system and do a regulation of our system. Indeed, we could imagine that the user want to use less bandwidth, or less process in his current application. Thanks to this process, we could manage all of that.


## Final Architecture

In order to answer the different constraintes, we will use a parallelize architecture couple with a module which manage the different download's process. With that, we can manage the bandwidth and the computation needs. Moreover, if a process has an error, it sends a signal to the manager module. If 1/4 of the process has an error, we could imagine that the bandwidth of the source is not enought. In the worst case, it could be the source server which is not available. This allows us to inform the user of this issue.

## Library

- CURL library - libcurl (C++)


## Source 
- https://en.wikipedia.org/wiki/Bandwidth_management
- https://en.wikipedia.org/wiki/Network_congestion
