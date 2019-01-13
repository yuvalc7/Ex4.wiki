
# The automatic algorithm steps:
- build Graph --> class Graph that contains vertexes and edges
- all the fruits and edges of the boxes and the player are vertexes 
- we added edges between 2 points If there is a straight line between them without a box  
- we send the Graph and the source (player) to Dijkstra's algorithm


# Dijkstra's algorithm
Dijkstra's algorithm to find the shortest path between a and b. It picks the unvisited vertex with the lowest distance, calculates the distance through it to each unvisited neighbor, and updates the neighbor's distance if smaller. -- > more info: https://en.wikipedia.org/wiki/Dijkstra's_algorithm

![dijkstra_animation](https://user-images.githubusercontent.com/44799500/51088696-9594b080-176b-11e9-8ce2-1d6be28c56fe.gif)

- finally, we have the shortest path from the player to any fruit While taking care the boxes throw out the all game 