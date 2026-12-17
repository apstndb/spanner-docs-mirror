---
name: documents/docs.cloud.google.com/spanner/docs/reference/graph-algorithms/traversal/yens-top-k-shortest-paths
uri: https://docs.cloud.google.com/spanner/docs/reference/graph-algorithms/traversal/yens-top-k-shortest-paths
title: Yen's top-k shortest paths
description: Learn about Yen's top-k shortest paths algorithm. Compute up to k shortest loopless paths between a source node and a target node in weighted directed graphs.
data_source: docs.cloud.google.com
---

Given a [directed graph](https://docs.cloud.google.com/spanner/docs/reference/graph-algorithms/glossary#directed_graph) with non-negative [edge weights](https://docs.cloud.google.com/spanner/docs/reference/graph-algorithms/glossary#edge_weights) , this algorithm computes up to \\(k\\) shortest *loopless paths* from a supplied *source node* \\(s\\) to a supplied *target node* \\(t\\). A loopless path visits each node at most once, and its cost is the sum of the weights of its edges. The algorithm returns the paths in non-decreasing order of cost.

If fewer than \\(k\\) loopless paths exist from \\(s\\) to \\(t\\), the algorithm returns all of them. When several paths have the same cost, their relative order is implementation-defined. If a tie spans the \\(k\\)-th position, which tied paths are returned is also implementation-defined. However, tie-breaking is deterministic. Repeated calls on the same graph, endpoints, and value of \\(k\\) return the same paths in the same order, regardless of edge order in the input graph.

## Interface specifications

The following list summarizes the expectations on the graph passed as input to this algorithm. These expectations complement the ones listed in [General assumptions on input graphs](https://docs.cloud.google.com/spanner/docs/reference/graph-algorithms/input-graph-assumptions) .

> - [Directed graph](https://docs.cloud.google.com/spanner/docs/reference/graph-algorithms/glossary#directed_graph) (an undirected graph can be converted into a directed graph by replacing each undirected edge \\(xy\\) with two directed edges \\(xy\\) and \\(yx\\), both with the same weight as the original edge).
> - [Edge weights](https://docs.cloud.google.com/spanner/docs/reference/graph-algorithms/glossary#edge_weights) : Must be finite and non-negative. Zero weights are allowed.

[Self-loops](https://docs.cloud.google.com/spanner/docs/reference/graph-algorithms/glossary#self_loop) are always ignored because a loopless path never repeats a node. If parallel edges exist between two nodes, paths are identified by their sequence of nodes and use the minimum edge weight between consecutive nodes.

Edge weights are stored as single-precision floating-point values, and path costs are summed in double precision. Because the algorithm sums weights in different orders, a returned cost can differ slightly from the sum of the path's edge weights in path order. The returned costs are still non-decreasing.

The algorithm takes as input a source node ID \\(s\\) and a target node ID \\(t\\). Both must be valid node IDs, that is, integers between 0 (inclusive) and the number of nodes in the graph (exclusive). When invoked across sets of source nodes \\(S\\) and target nodes \\(T\\), the algorithm runs independently for each source-target pair \\((s, t)\\).

The output is a list of up to \\(k\\) loopless paths from \\(s\\) to \\(t\\) in non-decreasing order of cost. Each path contains the full sequence of node IDs from \\(s\\) to \\(t\\) (inclusive) and its total cost.

The following edge cases apply:

- If \\(s = t\\), the algorithm returns a single zero-edge path \\(\[s\]\\) with cost 0.0.
- If no path exists from \\(s\\) to \\(t\\), the algorithm returns an empty list.

The following parameter configures the algorithm:

| Name | Type    | Description                                                                                                       |
|------|---------|-------------------------------------------------------------------------------------------------------------------|
| `k`  | integer | Maximum number of shortest loopless paths to return. Must be a positive integer (\\(\geq 1\\)). Defaults to `1` . |

## Algorithm

The algorithm implements *Yen's algorithm* (1971) with *Lawler's improvement* (1972), combined with reverse shortest-path tree node classification (Feng, 2014) and lazy subproblem evaluation (Al Zoobi, Coudert, and Nisse, 2023).

### Subproblem partitioning

Yen's algorithm partitions the set of unreturned loopless paths from \\(s\\) to \\(t\\) into disjoint *subproblems* . Each subproblem is defined by:

- A *root path* \\(R = (u_0, \dots, u_i)\\) with \\(u_0 = s\\). The nodes in \\(R\\) are *banned* from appearing later in the path, \\(u_i\\) is the *spur node* , and \\(i\\) is the *spur index* .
- A set \\(F\\) of *forbidden* next nodes from \\(u_i\\).

A path belongs to the subproblem if it consists of \\(R\\) followed by a *spur path* —a loopless path from \\(u_i\\) to \\(t\\) whose second node isn't in \\(F\\) and whose nodes after \\(u_i\\) aren't in \\(R\\). The best path of a subproblem is \\(R\\) followed by a shortest valid spur path.

Initially, a single subproblem with \\(R = (s)\\) and \\(F = \emptyset\\) covers all loopless paths from \\(s\\) to \\(t\\). Whenever the algorithm returns the best path \\(P = (v_0, \dots, v\_\ell)\\) of a subproblem with spur index \\(j\\) and forbidden set \\(F\\), Lawler's improvement replaces that subproblem with new subproblems for spur indices \\(i = j, \dots, \ell - 1\\). The subproblem at index \\(i\\) has root path \\((v_0, \dots, v_i)\\) and forbids \\(v\_{i+1}\\) (and also all nodes in \\(F\\) when \\(i = j\\)). Because every remaining loopless path in the replaced subproblem falls into exactly one new subproblem, the algorithm never returns duplicate paths.

### Incremental reverse shortest-path tree and node classification

To accelerate spur-path computation, the algorithm maintains a shortest-path tree directed toward \\(t\\) by running a resumable Dijkstra search backward from \\(t\\) on reversed edges. For every settled node \\(v\\), the exact [shortest-path distance](https://docs.cloud.google.com/spanner/docs/reference/graph-algorithms/glossary#shortest_path_distance) \\(d(v)\\) from \\(v\\) to \\(t\\) is a lower bound on the distance from \\(v\\) to \\(t\\) that avoids banned nodes, because removing nodes can't shorten a path. For every unsettled node, the current search radius is a lower bound on \\(d(v)\\). The algorithm defines \\(\mathrm{LB}(v)\\) as \\(d(v)\\) for settled nodes and as the radius for unsettled nodes. These bounds are *consistent* : \\(\mathrm{LB}(u) \leq w(u, v) + \mathrm{LB}(v)\\) for every edge \\((u, v)\\). The algorithm grows this tree incrementally as candidate costs increase.

Given a subproblem's banned nodes, a settled tree node is classified as *green* if its tree path to \\(t\\) avoids all banned nodes. For a spur node \\(u\\), the algorithm evaluates \\(w(u, v) + \mathrm{LB}(v)\\) across all outgoing edges \\((u, v)\\) where \\(v\\) isn't banned, isn't forbidden, and can reach \\(t\\):

- If the minimizing neighbor \\(v\\) is green, then \\((u, v)\\) followed by \\(v\\)'s tree path is immediately a shortest loopless spur path. The algorithm inserts the resulting complete *path candidate* into the priority queue without running a shortest-path search.
- If the minimizing neighbor isn't green, the algorithm doesn't search immediately. Instead, it inserts a *lower-bound candidate* with cost \\(\mathrm{cost}(R) + w(u, v) + \mathrm{LB}(v)\\) into the priority queue.

### Lazy A\* search and pruning

In each iteration of the main loop, the algorithm pops the lowest-cost candidate from the priority queue:

- If the popped entry is a path candidate, it is guaranteed to be a shortest remaining loopless path. The algorithm outputs it and generates replacement subproblems.
- If the popped entry is a lower-bound candidate, the algorithm runs an A\* search from the spur node \\(u\\) using \\(\mathrm{LB}\\) as consistent potentials, ignoring banned nodes and forbidden edges from \\(u\\). The search terminates as soon as it settles a green node \\(z\\) and appends \\(z\\)'s tree path to form the optimal spur path.

If the banned nodes disconnect \\(u\\) from \\(t\\), a forward A\* search alone can traverse most of the graph before it fails. To bound failed searches, the algorithm interleaves the A\* search step-for-step with a backward breadth-first search (BFS) from \\(t\\) avoiding the banned nodes. After the backward BFS finishes, the A\* search ignores all nodes that can't reach \\(t\\).

After the algorithm finds at least \\(k\\) distinct complete paths (returned or queued), the \\(k\\)-th smallest cost serves as an upper bound. The algorithm discards candidates and stops searches whose cost exceeds this bound. It terminates after returning \\(k\\) paths or when the priority queue becomes empty.

## Computational complexity

This algorithm is sequential. For a single source-target pair \\((s, t)\\) on a graph with \\(n\\) nodes and \\(m\\) edges, the worst-case time complexity is \\(O(k \cdot n \cdot (n + m) \log n)\\), matching standard Yen's algorithm when all \\(O(k \cdot n)\\) subproblems require a shortest-path search. On road and fiber networks, green-node shortcuts, lazy subproblem evaluation, and cost-bound pruning typically restrict searches to a small fraction of subproblems.

When invoked across a set of source nodes \\(S\\) and a set of target nodes \\(T\\), the algorithm runs once per \\((s, t)\\) pair, multiplying the worst-case running time by \\(\|S\| \cdot \|T\|\\).

The graph representation stores both outgoing and incoming edges in \\(O(n + m)\\) memory. Each query uses \\(O(n + m)\\) working memory for the reverse shortest-path tree and search state, plus space for the returned paths and queued candidates (each stored compactly as a detour up to the first green node).

## Example

Consider this weighted directed graph consisting of six nodes labeled \\(a\\) through \\(f\\) (representing the integer node IDs 0 through 5 in order), where node \\(a\\) (yellow) is the source node and node \\(f\\) (blue) is the target node:

![Weighted directed graph with six nodes (a through f) highlighting source node a and target node f for top-k shortest paths.](https://docs.cloud.google.com/static/spanner/docs/reference/graph-algorithms/traversal/images/yens-top-k-shortest-paths/input_graph.svg)

The graph has the following weighted edges: \\(a \rightarrow b\\) (4.0), \\(a \rightarrow c\\) (1.5), \\(c \rightarrow b\\) (1.0), \\(b \rightarrow d\\) (2.0), \\(c \rightarrow d\\) (2.5), \\(c \rightarrow e\\) (2.0), \\(d \rightarrow e\\) (0.5), \\(e \rightarrow d\\) (1.0), \\(d \rightarrow f\\) (1.0), and \\(e \rightarrow f\\) (3.0).

Running the algorithm from source node \\(a\\) to target node \\(f\\) with `k = 5` returns the following five loopless paths in non-decreasing order of cost:

1.  \\(\[a, c, d, f\]\\): cost = 5.0
2.  \\(\[a, c, b, d, f\]\\): cost = 5.5
3.  \\(\[a, c, e, d, f\]\\): cost = 5.5
4.  \\(\[a, c, e, f\]\\): cost = 6.5
5.  \\(\[a, b, d, f\]\\): cost = 7.0

This example illustrates the following behaviors:

- **Only loopless paths are returned.** The walk \\(\[a, c, d, e, d, f\]\\) traverses the cycle \\(d \rightarrow e \rightarrow d\\) and has total weight \\( 1.5 + 2.5 + 0.5 + 1.0 + 1.0 = 6.5 \\), which is less than the cost of the fifth path \\(\[a, b, d, f\]\\) (7.0). Because it visits node \\(d\\) twice, the algorithm excludes it.
- **Paths are ranked by total edge weight, not edge count.** Both four-edge paths \\(\[a, c, b, d, f\]\\) and \\(\[a, c, e, d, f\]\\) (cost 5.5) rank ahead of the three-edge paths \\(\[a, c, e, f\]\\) (cost 6.5) and \\(\[a, b, d, f\]\\) (cost 7.0).
- **Ties are broken deterministically.** Paths \\(\[a, c, b, d, f\]\\) and \\(\[a, c, e, d, f\]\\) both have cost 5.5. Their relative order—and which one appears if you set `k = 2` —is implementation-defined, but remains identical across runs on the same input.
- **All available paths are returned when fewer than \\(k\\) exist.** This graph contains eight loopless paths from \\(a\\) to \\(f\\) in total (the remaining three are \\(\[a, c, d, e, f\]\\) with cost 7.5, \\(\[a, c, b, d, e, f\]\\) with cost 8.0, and \\(\[a, b, d, e, f\]\\) with cost 9.5). If you set `k = 10` , the algorithm returns all eight paths.
- **Same-node and unreachable pairs are handled directly.** Querying from a node to itself (for example, \\(a\\) to \\(a\\)) returns the single zero-edge path \\(\[a\]\\) with cost 0.0. Querying an unreachable pair (for example, \\(f\\) to \\(a\\), because \\(f\\) has no outgoing edges) returns an empty list.

## External references

- Yen's algorithm was introduced in [Finding the K Shortest Loopless Paths in a Network](https://doi.org/10.1287/mnsc.17.11.712) (J. Y. Yen, *Management Science* , 1971).
- Lawler's subproblem partitioning improvement was introduced in [A Procedure for Computing the K Best Solutions to Discrete Optimization Problems and Its Application to the Shortest Path Problem](https://doi.org/10.1287/mnsc.18.7.401) (E. L. Lawler, *Management Science* , 1972).
- The reverse shortest-path tree and node classification optimization was introduced in [Finding k shortest simple paths in directed graphs: A node classification algorithm](https://doi.org/10.1002/net.21552) (G. Feng, *Networks* , 2014).
- Lazy subproblem evaluation and time-space trade-offs were introduced in [Finding the k Shortest Simple Paths: Time and Space Trade-offs](https://doi.org/10.1145/3626567) (A. Al Zoobi, D. Coudert, and N. Nisse, *ACM Journal of Experimental Algorithmics* , 2023).
