# Welcome to the Directed Weighted Graph implementation wiki!

![image](https://user-images.githubusercontent.com/73400995/104363671-3581a200-551e-11eb-9d05-5441a4baac79.png)


This project is made of two classes. at the first class called DiGraph we've implemented a directed weighted graph, and at the second class 
we've created an special objects the loads into itself a DiGraph object and let's us 'manipulate' it with some algorithms.

## Directories

* [DiGraph](#DiGraph)
* [GraphAlgo](#GraphAlgo)
* [Sources](#sources)

## DiGraph
* DiGraph- this class represents the graph and it has an inner class "Node".
this class contains the following methods:
"get_node"- a method that returns a specific node according to a given id, "get_edge"- methods that returns an edge(if exsists) to a given source and destination, "add_node- "a method to add a new node to the graph(if not exists already), "add_edge"- a method to connect two nodes with given weight(or just update an exist edge with new weight),"get_all_v"- a method to get a collection of all nodes in the graph, "all_out_edges_of_node"- method to get all edges that goes out from  a specific node and "all_in_edges_of_node" to get the incoming edges into a node,"remove_node"- method for removing a node from the graph(and all edges goes in/out of him),"remove_edge"- remove an edge from the graph,and methods to get general details about the graph- "v_size"- number of nodes,"e_size"- number of edges and "get_mc"- modification counter, unique 'toString' and 'equals' methods.

* Node - this class represents the nodes in the graph.
every node have a key, weight, info, tag, location(position), dictionary for incoming edges to the node and another one for outgoing edges. Node contains the following methods:
simple constructor with a given key or and location, method that returns True/False if there's an edge going to given key, 'equals' and 'toString' unique methods to the Node class.

* GraphAlgo - this class allows you to conduct several algorithms on the graph, you can init a DiGraph to this object and run some functions like:


      Connected Component - checks if the graph is strongly connected around the given node id(returns a list containing all the nodes that connected- 
      means that you can go from each node to the other node) using an iterative DFS algorithm, then 
      reversing the graph and run again the DFS from the same node on the reversed graph.

      ShortestPath - returns a list of nodes of the shortest path between two nodes in the graph(if exists of course). 

      Save to json - exporting the graph in a JSon text form.

      Load from json - load a saved Json file and create a new graph from it.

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


## gameClient

* CL_Agent - this class represents and agent, including id, score, location on the graph, speed, current edge and current node. the agent also contains a DWGraph_DS which represents the graph of the game.
the agent contains following methods:
'update' to load the details for the agent from a json file, and 'tostring' & 'toJSON' to do the opposite. 
getters/setters to most of the variables(curr/next node, speed, value, location, money).

* CL_Pokemon - this class represents a pokemon object, including info such as location, value and specific edge where it lyies on.
the pokemon contains the following methods:
get/set current edge, get location, get type(indicates the specific edge the pokemon lyies on), get value of the pokemon.

* Arena - This class represents a multi Agents Arena which move on a graph - grabs Pokemons and. including list's that represents the current pokemons, agents and current graph. this is basically where the game happens. 
this class contains following methods:
setters/getters for each list, agents, pokemons, graph info.
Also contains some static methods:
getAgents- turns a JSON string of agents into a list of CL_Agent.
json2Pokemons- turns a JSON string of pokemons into a list of CL_Pokemon.
UpdateEdge&isOnEdge- calculating for a pokemon his edge according to his Geo Location object.
Range2D & Range2Range - calcultaing the graph's range(helps to determine the graph size).

* Login - this class represents the Login screen at the beginning of the game, where client can enter id and level number.

![image](https://user-images.githubusercontent.com/73400995/102615673-f63e7c00-413e-11eb-9869-609eac02b420.png)

_Login screen example_

the login screen will continue to the game **only after** it made sure that the ID entered is correct(9 digits, numbers only, not 000000000)

![image](https://user-images.githubusercontent.com/73400995/102615810-3140af80-413f-11eb-8480-91b70a44a393.png)

_invalid id message_


* MyFrame - This class represents GUI class to present the pokemons game on a graph, with countdown & agents scores shown on the screen.
the frame contains the Arena on which the game runs all the time, and a Range2Range object in order to let the window the abillity to be resizable, also contains a countdown that gets from the server which shows how much more time left to the game's end.
this class contains the following methods:
builder, update-keeps the frame updated with current info from the game server, update frame- which refreshs the window along the game, paint & paint components which calls the other methods such as draw info, draw agents, draw pokemons, draw clock, draw node and draw edge at every 'move' of the game.

* Ex2 - this class represents the main program which takes details from the client (id and level number), initializes and run the game using Thread.
this class contains 5 objects such as level number, id of the player, a 'window' to show the game runnig, an 'Arena' to put into the game and a HashMap to be used by the algorithms that calculates the best itinerary for each agent.

![image](https://user-images.githubusercontent.com/73400995/102698421-badaa500-4245-11eb-9a82-48beaa5d3186.png)

_Exapmle: the game running level 22 with id 123456789_

## Sources

Dijkstra's algorithm: https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-using-priority_queue-stl/

BFS algorithm: https://stackabuse.com/graphs-in-java-breadth-first-search-bfs/ 