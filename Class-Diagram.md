# The way we made our project:

We have made a few classes these next lines will explain them.

Node/Edge- are 2 low-key classes that know how to do the most basic functions.(Creating nodes/edges/getting their location values etc..)

DiGraph - this class is represting a graph = (V=group of vertexes,E=group of edges) and all the functions we can do on a graph(adding and removing edges/nodes, getting Iterators of the graph edges/nodes and more)

GraphAlgo - this class allows us to make alogrithems on graphs such as tsp(getting cities),calculating shortest path(through dijkstra algorithm), checking if a graph is connected(BFS on same vertes on a graph&the graph's opposite),Using matplotlib to show a graphic visual of the graph and more.

client - this is a class we will NOT touch, it allows us to speak with the server and draw information from it(new pokemons, agent's curret location and more).

myalgo - this is our main class that "combines" all the classes together, the class runs as a loop as long as the game runs (we get it from the client) and each time it allocates each agent a pokemon to catch while drawing the new "state of the game"

testAlocate/testDiGraph/testGraphAlgo - 3 classes that conatin all the tests of out project