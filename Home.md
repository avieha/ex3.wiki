# Welcome to the Directed Weighted Graph implementation wiki!

![image](https://user-images.githubusercontent.com/73400995/104363671-3581a200-551e-11eb-9d05-5441a4baac79.png)


This project is made of two classes. at the first class called DiGraph we've implemented a directed weighted graph, and at the second class 
we've created an special objects the loads into itself a DiGraph object and let's us 'manipulate' it with some algorithms.

## Directories

* [DiGraph](#DiGraph)
* [GraphAlgo](#GraphAlgo)
* [Runtime_Comparison](#Runtime_Comparison)
* [Sources](#sources)

![pack](https://user-images.githubusercontent.com/73400995/104573144-3c62fe80-565d-11eb-83fe-10b7b491af14.jpg)
_Classes and Interfaces inheritance_

## DiGraph
* DiGraph- this class represents the graph and it has an inner class "Node".
this class contains the following methods:
"get_node"- a method that returns a specific node according to a given id, "get_edge"- methods that returns an edge(if exsists) to a given source and destination, "add_node- "a method to add a new node to the graph(if not exists already), "add_edge"- a method to connect two nodes with given weight(or just update an exist edge with new weight),"get_all_v"- a method to get a collection of all nodes in the graph, "all_out_edges_of_node"- method to get all edges that goes out from  a specific node and "all_in_edges_of_node" to get the incoming edges into a node,"remove_node"- method for removing a node from the graph(and all edges goes in/out of him),"remove_edge"- remove an edge from the graph,and methods to get general details about the graph- "v_size"- number of nodes,"e_size"- number of edges and "get_mc"- modification counter, unique 'toString' and 'equals' methods.

* Node - this class represents the nodes in the graph.
every node have a key, weight, info, tag, location(position), dictionary for incoming edges to the node and another one for outgoing edges. Node contains the following methods:
simple constructor with a given key or and location, method that returns True/False if there's an edge going to given key, 'equals' and 'toString' unique methods to the Node class.

## GraphAlgo
* GraphAlgo - this class allows you to conduct several algorithms on the graph, you can init a DiGraph to this object and run some functions like:

      Connected Component - checks if the graph is strongly connected around the given node id(returns a list containing all the nodes that connected- 
      means that you can go from each node to the other node) using an iterative DFS algorithm, then 
      reversing the graph and run again the DFS from the same node on the reversed graph.

      Connected Components- by using the above method(connected component(id)) this method returns all SCC in the graph, not specifically around some 
      node.

      ShortestPath - returns a list of nodes of the shortest path between two nodes in the graph(if exists of course). 

      Save to json - exporting the graph in a JSon text form.

      Load from json - load a saved Json file and create a new graph from it.

      Plot - this method visualizes the graph using matplot library in python, allowing us to see the given graph with arrows, direction and node numbers.

## Algorithms
Dijkstra's algorithm- for finding the shortest path in a graph, Naive SCC Algorithm- DFS based simple algorithm that does two DFS traversals of graph.

* Dijkstra's algorithm:
1) Initialize distances of all vertices as infinite.
2) Create an empty priority_queue pq.  Every item
   of pq is a pair (weight, vertex). Weight (or 
   distance) is used used as first item  of pair
   as first item is by default used to compare
   two pairs
3) Insert source vertex into pq and make its
   distance as 0.
4) While either pq doesn't become empty
    a) Extract minimum distance vertex from pq. 
       Let the extracted vertex be u.
    b) Loop through all adjacent of u and do 
       following for every vertex v.
           // If there is a shorter path to v
           // through u. 
           If dist[v] > dist[u] + weight(u, v)
               (i) Update distance of v, i.e., do
                     dist[v] = dist[u] + weight(u, v)
               (ii) Insert v into the pq (Even if v is
                    already there)      
5) Print distance array dist[] to print all shortest
   paths.

The algorithm uses a min-priority queue and runs in time O((|V|+|E|)log |V|) (where |V| is the number of nodes and |E| is the number of edges).

* DFS 'Naive SCC' algorithm:
1) Initialize all vertices as not visited.
2) Do a DFS traversal of graph starting from 
   any arbitrary vertex v, marking each node as 'visited'.
3) create a copy of Reversed graph (all edges, or find transpose or reverse 
   of graph)
4) Mark all vertices as not visited in reversed graph.
5) Again do a DFS traversal of reversed graph starting
   from same vertex v (Same as step 2).
6) Comparing both lists we got from the graph&reversed version, finding overlapping lists and adding them to the final list which represents all of the CC in the graph.
   Otherwise, return true.

Two times DFS(2*(V+E))+O(n)= O(V+E)

## Runtime_Comparison
* Runtime Comparison between diffrent implementations - Java, Python and NetworkX library on Python.
the Tests were done on a PC with Intel i7 processor, with 4 cores.
10X80 - graph with 10 nodes and 80 edges
100X800 - graph with 100 nodes and 800 edges
1000X8000 - graph with 1000 nodes and 8000 edges
10000X80000 - graph with 10000 nodes and 80000 edges
20000X160000 - graph with 20,000 nodes and 160,000 edges
30000X240000 - graph with 30,000 nodes and 240,000 edges

<img width="625" alt="Runtime comparison" src="https://user-images.githubusercontent.com/73400995/104447057-f007b800-55a3-11eb-8c67-0b07e205c486.png">

_the shown time is in seconds, test were taken on 6 different size graphs_


## Sources

Dijkstra's algorithm: https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-using-priority_queue-stl/

DFS algorithm(recursive, we've modified it to an iterative one): https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/ 