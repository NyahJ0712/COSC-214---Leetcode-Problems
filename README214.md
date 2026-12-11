Lab 8

Section 1.1: There are 6 vertices (U, V, W, X, Y, Z) and 9 labeled edges. s on the 8 edges connecting distinct vertices.

Edge a connects U and V

Edge b connects V and Z

Edge c connects V to V (self-loop)

Edge d connects W and Z

Edge e connects X and Z

Edge f connects W and X

Edge g connects U and W

Edge h connects W and Y

Edge j connects U and Y

Section 1.2:

Node U: Neighbors are [V, W, Y] — Degree: 3

Node V: Neighbors are [U, Z] — Degree: 2

Node W: Neighbors are [U, X, Y, Z] — Degree: 4

Node X: Neighbors are [W, Z] — Degree: 2

Node Y: Neighbors are [U, W] — Degree: 2

Node Z: Neighbors are [V, W, X] — Degree: 3

Reflection: The space complexity of an adjacency list is O(V + E) because we store a list reference for each of the vertices and a total of 2E neighbor entries across all lists. Each edge appears twice in an undirected adjacency list because undirected edges represent a two-way connection.

Section 1.3:

Row U (0): 0  1  1  0  1  0
Row V (1): 1  0  0  0  0  1
Row W (2): 1  0  0  1  1  1
Row X (3): 0  0  1  0  0  1
Row Y (4): 1  0  1  0  0  0
Row Z (5): 0  1  1  1  0  0

Reflection: the adjacency matrix has 36 total cells, and 16 of those cells contain non-zero values. The remaining 20 cells are just zeros taking up space. This shows that an adjacency matrix wastes memory whenever a graph does not have many edges.

Section 1.4:
Space: Adjacency list is O(V + E) | Adjacency matrix is O(V^2)
List all neighbors of u: Adjacency list is O({degree}(u))

Reflection 1.4:
For a graph with V vertices and E edges, checking one edge costs O(degree(u)) on the list and O(1) on the matrix. I would choose an adjacency list for a sparse graph because it only uses O(V + E) space.

Section 1.5:
(edges = {{0,1}, {0,2}, {1,3}, {2,3}, {4,5}})
0: Neighbors: [1, 2] | Degree: 2

1: Neighbors: [0, 3] | Degree: 2

2: Neighbors: [0, 3] | Degree: 2

3: Neighbors: [1, 2] | Degree: 2

4: Neighbors: [5] | Degree: 1

5: Neighbors: [4] | Degree: 1

buildGraph() Attempt:

public static Map<Integer, List<Integer>> buildGraph(int[][] edges) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    for (int[] edge : edges) {
        int u = edge[0];
        int v = edge[1];
        graph.putIfAbsent(u, new ArrayList<>());
        graph.putIfAbsent(v, new ArrayList<>());
        graph.get(u).add(v);
        graph.get(v).add(u);
    }
    return graph;
}

Why use putIfAbsent instead of put? Because put would overwrite an existing node's neighbor list with a brand new empty list every time that node shows up in another edge. putIfAbsent only creates a list if the node isn't in the map yet.

What exception would graph.get(node).add(x) throw if the node was never inserted? It throws a NullPointerException because graph.get(node) returns null, and you can't call .add() on null.

Why can't getOrDefault(node, new ArrayList<>()) replace putIfAbsent in the build step? Because getOrDefault just returns a temporary ArrayList without actually saving it into the map. So the neighbor gets added to that temporary list, and then the list disappears instead of staying stored in graph.

Section 2.2:

Starting from node 1: 1, 2, 3, 4 (or 1, 2, 4, 3 depending on which neighbor of 2 is listed first).

Degrees: Node 1 = 1, Node 2 = 3, Node 3 = 1, Node 4 = 1. Node 2 has the highest degree (3).

Starting from node 3: 3, 2, 1, 4 (or 3, 2, 4, 1). Yes, it's different because BFS visits nodes level-by-level based on distance from the start node. Starting at 3 puts 3 at distance 0 and 2 at distance 1, whereas before 1 was at distance 0.

Section 2.3:

Trace 1 (Graph: 1-2-3 with 4 attached to 2, start at 1):

Init: Dequeue: - | Neighbors enqueued: - | Queue after step: [1]

Step 1: Dequeue: 1 | Neighbors enqueued: 2 | Queue after step: [2]

Step 2: Dequeue: 2 | Neighbors enqueued: 3, 4 | Queue after step: [3, 4]

Step 3: Dequeue: 3 | Neighbors enqueued: none | Queue after step: [4]

Step 4: Dequeue: 4 | Neighbors enqueued: none | Queue after step: []

Traversal order: 1, 2, 3, 4

Trace 2 (Section 1.5 graph, start at 0):

Init: Dequeue: - | Neighbors enqueued: - | Queue after step: [0]

Step 1: Dequeue: 0 | Neighbors enqueued: 1, 2 | Queue after step: [1, 2]

Step 2: Dequeue: 1 | Neighbors enqueued: 3 | Queue after step: [2, 3]

Step 3: Dequeue: 2 | Neighbors enqueued: none (3 is already visited) | Queue after step: [3]

Step 4: Dequeue: 3 | Neighbors enqueued: none | Queue after step: []

Traversal order: 0, 1, 2, 3

Never visited: Nodes 4 and 5 are never visited because they are in a separate disconnected component with no edges connecting them to {0, 1, 2, 3}.

Section 2.4:

public static void bfs(Map<Integer, List<Integer>> graph, int start) {
    if (!graph.containsKey(start)) return;
    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();
    visited.add(start);
    queue.add(start);

    while (!queue.isEmpty()) {
        int current = queue.poll();
        System.out.print(current + " ");
        for (int neighbor : graph.getOrDefault(current, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                queue.add(neighbor);
            }
        }
    }
}

Section 2.5:

Bug 1: There is no visited set tracking which nodes have already been seen. On a graph with a cycle, BFS will bounce back and forth between the same nodes forever in an infinite loop.

Bug 2: graph.get(current) throws a NullPointerException if start (or current) isn't a key in the map (for example, an isolated node that was never added to graph, or an invalid start node).

public static void bfs(Map<Integer, List<Integer>> graph, int start) {
    if (!graph.containsKey(start)) return;
    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();
    visited.add(start);
    queue.add(start);

    while (!queue.isEmpty()) {
        int current = queue.poll();
        for (int neighbor : graph.getOrDefault(current, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                queue.add(neighbor);
            }
        }
    }
}

Section 2.6:
Adjacency list: Loops directly through graph.get(current) | Total BFS time: O(V + E) Adjacency matrix: Loops through all columns j = 0 to V - 1 and checks if (matrix[current][j] == 1) | Total BFS time: O(V^2).

Section 2.7:
Time (O(V + E)): Every vertex is enqueued and dequeued at most once (O(V)), and each edge is checked at most twice when scanning neighbors (O(E)). Space (O(V)): Both the visited set and the queue hold at most V vertices at any point in time.

Reflection:
BFS marks nodes as visited when enqueuing so they don't get added to the queue multiple times before they ever get dequeued. If you wait until dequeue to mark them visited, multiple neighbors at the current level can discover and enqueue the exact same unvisited node at the next level, causing duplicate entries in the queue and extra redundant work.

Q1 Adjacency Matrix:
public static int[][] buildMatrix(int[][] edges, int n) {
    int[][] matrix = new int[n][n];
    for (int[] edge : edges) {
        int u = edge[0];
        int v = edge[1];
        matrix[u][v] = 1;
        matrix[v][u] = 1;
    }
    return matrix;
}

public static int degree(int[][] matrix, int node) {
    int count = 0;
    for (int j = 0; j < matrix.length; j++) {
        if (matrix[node][j] == 1) {
            count++;
        }
    }
    return count;
}

Running time of degree: O(V), because it has to scan across the entire row of V columns for that node to count all the 1s.

Q2 Adjacency List:

public static Map<Integer, List<Integer>> matrixToList(int[][] matrix) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    for (int i = 0; i < matrix.length; i++) {
        graph.put(i, new ArrayList<>());
        for (int j = 0; j < matrix[i].length; j++) {
            if (matrix[i][j] == 1) {
                graph.get(i).add(j);
            }
        }
    }

    Running time of matrixToList: O(V^2), and it can't be faster than O(V^2) because an adjacency matrix doesn't store pointers to edges—you are forced to check every single cell in the $V \times V$ grid just to find where the 1s are.
    return graph;
}
