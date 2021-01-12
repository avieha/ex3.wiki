# Welcome to the Directed Weighted Graph implementation wiki!

![image](https://user-images.githubusercontent.com/73400995/104363671-3581a200-551e-11eb-9d05-5441a4baac79.png)


This project is made of two classes. at the first class called DiGraph we've implemented a directed weighted graph, and at the second class 
we've created an special objects the loads into itself a DiGraph object and let's us 'manipulate' it with some algorithms.

## Game Directories
* [API](#api)
* [Algorithms](#algorithms)
* [gameClient](#gameClient)
* [Sources](#sources)

## API
* NodeData- this class implements the interface of "node_data" and it represent the nodes in the graph.
every node have a key, weight, info, tag and a location. NodeData contains the following methods:
simple constructor with a given key,method that returns given node's key, methods to set\get the node's location,tag(used in algorithms),info and weight, 'equals' and 'toString' unique methods to the NodeData.

* GeoLocation (inner class in NodeData) - this inner class implements the interface "geo_location" that represents a 3D location object, which contains x,y,z values, and also can build an empty new location object or create one with given values, class also contains an option to calculate the *distance* between given different locatin to ours.

* DWGraph_DS- this class represents the graph and it has an inner class "EdgeData".
this class contains the following methods:
a method that returns a specific node according to a given id, a methods that returns and edge(if exsists) to a given source and destination, a method to add a new node to the graph(if not exists already), a method to connect two nodes with given weight(or just update an exist edge with new weight),method to get a collection of all nodes in the graph, method to get all edges that goes out from  a specific node, method for removing a node from the graph(and all edges goes in/out of him), remove an edge from the graph,and methods to get general details about the graph- number of nodes, number of edges and modification counter, unique 'toString' and 'equals' methods.

* EdgeData -  (inner class in DWGraph_DS) implements the interface "edge_data" and represents the edges which connect the nodes, every edge have a positive weight, a source- the node the edge came from, a destination- the node the edge goes to, info and tag(used basically for algorithms).

* DWGraph_Algo - this class allows you to conduct several algorithms on the graph, you can init a directed weighted graph to this object and run some functions like:

      Copy - make a deep copy of the graph

      isConnected - check if the graph is strongly connected(you can go from every node to every node) using a BFS algorithm and the reversing alll 
       the graph and run agaim the BFS from the same node.

      ShortestPathDist - return the shortest path (by the edges weight) between 2 nodes.

      ShortestPath - return a list of nodes of the shortest path. 

      Save - save a file of the graph in a Json form. in this method we used the GSON library of google

      Load - load a saved Json file and create a new graph. in this method we used the GSON library of google

* Vertex - (inner class in DWGraph_Algo) an inner class that attaches a node with a double weight value to make easy the use of the dijkstra algorithm in the methods, useful for maintaining the shortest path from src to this node.

## Algorithms
Dijkstra's algorithm, BFS traversal, Kosaraju's- BFS based simple algorithm that does two BFS traversals of graph.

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

* BFS traversal:
Let's examine the BFS algorithm on the following undirected graph:
Node 0 has neighbors: 1, 3, 2
Node 1 has neighbors: 0
Node 2 has neighbors: 3, 0
Node 3 has neighbors: 2, 0
We can pick any node to start from, so let's start with 1. We repeat the process of adding and removing nodes from the queue until the queue is empty.
Since they are added to the queue before any nodes "further" away from the starting node are added to the queue, we know the closer ones will be processed first.
1) We start off by having a queue that contains only node 1
2) Remove the first element from the queue, in this case 1, mark it as visited
3) Add all 1's unvisited neighbors to the queue (only 0)
4) Remove the first element from the queue, in this case 0, mark it as visited
5) Add all 0's unvisited neighbors to the queue (nodes 3 and 2, 1 has been marked as visited already)
6) Remove the first element from the queue, in this case 3, mark it as visited
7) Add all 3's unvisited neighbors to the queue (there are none)
8) Remove the first element from the queue, in this case 2, mark it as visited
9) Add all 2's unvisited neighbors to the queue (again, there are none)
10) The queue is now empty, BFS has finished

Time Complexity: O(V+E) where V is number of vertices in the graph and E is number of edges in the graph.

* Kosaraju's algorithm:
1) Initialize all vertices as not visited.
2) Do a BFS traversal of graph starting from 
   any arbitrary vertex v. If BFS traversal 
   doesn’t visit all vertices, then return false.
3) Reverse all edges (or find transpose or reverse 
   of graph)
4) Mark all vertices as not visited in reversed graph.
5) Again do a BFS traversal of reversed graph starting
   from same vertex v (Same as step 2). If BFS traversal
   doesn’t visit all vertices, then return false. 
   Otherwise, return true.

Two times BFS(2*(V+E))+O(n)= O(V+E)

* nextNodeDist algorithm (self-made algorithm used in Ex2 class)
this algorithm runs when the program finds that a certain agent has no destination to go to(-1), then the method is called by 'moveAgents' method with a game_service, agent id and src(represents the current node of the agent). using a HashMap, the algorithm is iterating over the pokemons and finds if one of them is already at another agent's destination, if so it moves to the next pokemon, otherwise it starts calculating if this pokemon is the closest from all the other pokemons, and saves the pokemon's edge. after the iteration has ended, we call the 'shortestpath' (List) from src to the pokemon's edge dest, and returns back the second object on the way-list to the 'moveAgents'.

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