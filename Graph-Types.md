If the highest performance is not required, it is easy to use NGT. However, to obtain the highest performance, it is necessary to know the difference between the two graph types of NGT.

* ANNG (Approximate k-Nearest Neighbor Graph): An undirected and connected graph. An undirected graph consists of undirected (bidirectional) edges. A connected graph is one in which there is a path between two arbitrary nodes. The numbers of outgoing and incoming edges are the same for each node. An ANNG is a basic NGT graph type.

* ONNG (Optimized Nearest Neighbors Graph): A directed graph. A directed graph consists of directed edges. Since the edges in the graph are optimized to obtain high search performance, its search performance is higher than that of an ANNG.

In addition to the two types of graphs, a tree-based index is also used to search.

## ANNG
Below is an example of constructing an ANNG.

```
ngt create -d 300 -D c -E 10 anng vecs.tsv
```
Here, _-E_ specifies the number of edges for each appended node. Since an ANNG is constructed by incrementally appending a node with the same number of edges to the graph, the numbers of edges for existing nodes gradually increase, as more nodes are appended. Below is the flow of ANNG construction.

![graph construction](assets/ngt_movie2.gif)

As the number of edges increases, construction time increases and search accuracy improves. Since search time increases at the same time, an appropriate number of edges should be set to obtain better performance. However, not all edges are always used to explore the graph. By default, 40 edges are used to balance search accuracy and time relatively for most datasets. _-S_ specifies the number of edges to explore instead of the default value of 40 as follows.

```
ngt create -d 300 -D c -E 20 -S 50 anng
```
The number of edges specified with _-S_ is a fixed value. However, it can be automatically and adequately calculated from *search_range_coefficient* of [search](https://ghe.corp.yahoo.co.jp/NGT/NGT/wiki/Command-Reference#search) when -2 is specified with _-S_ as follows or _-E_ is specified in the search command.
```
ngt create -d 300 -D c -E 50 -S -2 anng
```
Although the coefficients of the formula to calculate the number of edges are set by default, they should be updated by executing the command _adjust-edge-size_ below. Since this command optimizes the coefficients by measuring real search times, the command should be run on a real platform. 

```
ngt adjust-edge-size anng
```

## ONNG
Next is ONNG construction. As described above, an ONNG can be converted from an ANNG by using the following command.

```
ngt reconstruct-graph -m S -o 10 -i 100 anng onng
```
This command performs the following three steps.

1. Graph construction  
First, an initial ONNG without edges is a graph in which the only nodes are extracted from the specified ANNG. In the example above, 10 outgoing edges that are extracted for each node in the ANNG are added to the ONNG, and 100 outgoing edges extracted in the same way are reversed in direction and added to the ONNG. The following figure shows the graph construction.

![graph reconstruction](assets/techblog4-ONNG-creation.gif)

2. Pass adjustment  
Unnecessary (short cut) paths are removed to decrease edges (see [this paper](https://arxiv.org/abs/1810.07355) for details).

3. Search coefficient optimization  
The process, which is the same as the command *adjust-edge-size*, is performed to optimize search coefficients to calculate the number of edges to explore.

ONNG construction is completed with the above steps.
