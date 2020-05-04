# Context and motivation
Most Java graph libraries like JGraphT, Jung, and Google Guava graphs are biased toward using plenty of object-oriented programming features. As Java provokes and encourages it by design, resulting APIs are no doubts elegant and full of ingenious solutions. 

With JGraphT being a perfect example, these libraries feature user-defined `Vertex` and `Edge` classes, graph type builders, graph algorithm abstractions, event listeners, traversal iterators, and so on.

As delightful and neat as they seem, these features come at the cost of performance degradation. For most practical applications like package dependencies management or online shopping product hierarchy it’s not a problem at all. However, it is crucial when dealing with algorithmic challenges of competitive programming, social network or search engine internals, scientific tools, and so forth. 

Despite the abundance of Java graph libraries, one can often see developers writing their own code. Performance considerations may be one of the reasons behind reinventing the wheel, but it’s hardly the main one. Graphs are seldom fundamental in applications — and it is uncommon to invest significant amount of time in secondary tools as every tool has a learning curve. 
Also, chances are you already know how to implement your own graphs in a matter of minutes without extra 15 Mb jar footprint and studying docs for half an hour.  
Probably, a substantial portion of JGraphT users are in the middle ground: graphs are important for them, but performance worries them only asymptotically. That is the case for chemistry research software such as CDK, for many network theory researchers, developers of graph algorithms, and so on. 

Some may also argue that “blending” business-specific logics and graph theory is a violation of separation of concerns and orthogonality principle. For example, user-defined vertices and edges are just an extra layer that is tightly coupled with graph API instead of being encapsulated in a separate Mapper entity.

# Implementation and design considerations

In general, **simplicity and performance are the basic guidelines for graph module**. 
Here are some selected requirements:
- Graphs fall into four types: each one can be weighted/unweighted and directed/undirected. No multigraphs and hypergraphs.
- Vertices are just numbers and shouldn’t carry domain logic: they are purely for identification and enumeration purposes.
- Edges denote if two vertices are connected and nothing else.
- Weights are double or integer numbers linked to edges. Although custom edge classes are handy for handling bizarre weights, it’s a rare case. 
- If both useful and lightweight, abstraction should be implemented: Graph Paths, graph type builders, Traversal Iterators for DFS and BFS, and etc.
- Performance of algorithms on dense/sparse graphs depends on representation, so options should be available. Incidence matrices are generally impractical, but adjacency lists, adjacency matrices, and their optimized varieties are essential.
- Primitive types are preferred. Over data structures with similar time and space complexity, preferred implementations are based on primitive types and should provide decent cache locality.

Ideas of how to compensate for lack of abstraction and universality:
- Graph module should provide proxy/wrapper classes that map domain logic and data to graphs. For example, a proxied graph may provide the same API while allowing custom `Vertex` and `Edge` classes. It is then proxy’s responsibility to map domain objects to numbers and vice versa. 
- It may be useful for user to specify in proxies (or directly as algorithm parameters) custom tables for graph algorithms: object-based weighing matrixes, coloring matrices and so on.