Lachesis Protocol
=================

*loop*: A, B = *k*-node Selection algorithm() Request sync to node A and B Sync all known events by Lachesis protocol Event block creation (optional) Broadcast out the message Root selection Clotho selection Atropos time consensus *loop*: Request sync from a node Sync all known events by Lachesis protocol

Algorithm \[al:main\] shows the pseudo algorithm for the Lachesis core procedure. The algorithm consists of two parts and runs them in parallel.

- In part one, each node requests synchronization and creates event blocks. In line 3, a node runs the Node Selection Algorithm. The Node Selection Algorithm returns the *k* IDs of other nodes to communicate with. In line 4 and 5, the node synchronizes the OPERA chain (DAG) with the other nodes. Line 6 runs the Event block creation, at which step the node creates an event block and checks whether it is a root. The node then broadcasts the created event block to all other known nodes in line 7. The step in this line is optional. In line 8 and 9, Clotho selection and Atropos time consensus algorithms are invoked. The algorithms determines whether the specified root can be a Clotho, assign the consensus time, and then confirm the Atropos.

- The second part is to respond to synchronization requests. In line 10 and 11, the node receives a synchronization request and then sends its response about the OPERA chain.

Peer selection algorithm
------------------------

In order to create an event block, a node needs to select *k* other nodes. Lachesis protocols does not depend on how peer nodes are selected. One simple approach can use a random selection from the pool of *n* nodes. The other approach is to define some criteria or cost function to select other peers of a node.

Within distributed system, a node can select other nodes with low communication costs, low network latency, high bandwidth, high successful transaction throughputs.

Dynamic participants
--------------------

Our Lachesis protocol allows an arbitrary number of participants to dynamically join the system. The OPERA chain (DAG) can still operate with new participants. Computation on flag tables is set based and independent of which and how many participants have joined the system. Algorithms for selection of Roots, Clothos and Atroposes are flexible enough and not dependence on a fixed number of participants.

Peer synchronization
--------------------

We describe an algorithm that synchronizes events between the nodes.

Node *n*<sub>1</sub> selects random peer to synchronize with *n*<sub>1</sub> gets local known events (map\[int\]int) *n*<sub>1</sub> sends RPC request Sync request to peer *n*<sub>2</sub> receives RPC requestSync request *n*<sub>2</sub> does an EventDiff check on the known map (map\[int\]int)

*n*<sub>2</sub> returns unknown events, and map\[int\]int of known events to *n*<sub>1</sub>

The algorithm assumes that a node always needs the events in topological ordering (specifically in reference to the lamport timestamps), an alternative would be to use an inverse bloom lookup table (IBLT) for completely potential randomized events.
Alternatively, one can simply use a fixed incrementing index to keep track of the top event for each node.

Node Structure
--------------

This section gives an overview of the node structure in Lachesis.

Each node has a height vector, in-degree vector, flag table, frames, clotho check list, max-min value, main-chain (blockchain), and their own local view of the OPERA chain (DAG). The height vector is the number of event blocks created by the *i*<sup>*t**h*</sup> node. The in-degree vector refers to the number of edges from other event blocks created by other nodes to the top event block of this node. The top event block indicates the most recently created event block by this node. The flag table is a *n**x**k* matrix, where n is the number of nodes and k is the number of roots that an event block can reach. If an event block *e* created by *i*<sup>*t**h*</sup> node can reach *j*<sup>*t**h*</sup> root, then the flag table stores the hash value of the *j*<sup>*t**h*</sup> root. Each node maintains the flag table of each top event block.

Frames store the root set in each frame. Clotho check list has two types of check points; Clotho candidate (*C**C*) and Clotho (*C*). If a root in a frame is a *C**C*, a node check the *C**C* part and if a root becomes Clotho, a node check *C* part. Max-min value is timestamp that addresses for Atropos selection. The Main-chain is a data structure storing hash values of the Atropos blocks.

<embed src="Node_structure.pdf" />

Figure \[fig:node\] shows an example of the node structure component of a node *A*. In the figure, each value excluding self height in the height vector is 1 since the initial state is shared to all nodes. In the in-degree vector, node *A* stores the number of edges from other event blocks created by other nodes to the top event block. The in-degrees of node *A*, *B*, and *C* are 1. In flag table, node *A* knows other two root hashes since the top event block can reach those two roots. Node *A* also knows that other nodes know their own roots. In the example situation there is no clotho candidate and Clotho, and thus clotho check list is empty. The main-chain and max-min value are empty for the same reason as clotho check list.

Peer selection algorithm via Cost function
------------------------------------------

We define three versions of the Cost Function (*C*<sub>*F*</sub>). Version one is focused around updated information share and is discussed below. The other two versions are focused on root creation and consensus facilitation, these will be discussed in a following paper.

We define a Cost Function (*C*<sub>*F*</sub>) for preventing the creation of lazy nodes. A lazy node is a node that has a lower work portion in the OPERA chain (has created fewer event blocks). When a node creates an event block, the node selects other nodes with low value outputs from the cost function and refers to the top event blocks of the reference nodes. An equation (\[eq1\]) of *C*<sub>*F*</sub> is as follows,

*C*<sub>*F*</sub> = *I*/*H*

where *I* and *H* denote values of in-degree vector and height vector respectively. If the number of nodes with the lowest *C*<sub>*F*</sub> is more than *k*, one of the nodes is selected at random. The reason for selecting high *H* is that we can expect a high possibility to create a root because the high *H* indicates that the communication frequency of the node had more opportunities than others with low *H*. Otherwise, the nodes that have high *C*<sub>*F*</sub> (the case of *I* &gt; *H*) have generated fewer event blocks than the nodes that have low *C*<sub>*F*</sub>..

<embed src="costfunction_1.pdf" />

Figure \[fig:costfunction\_1\] shows an example of the node selection based on the cost function after the creation of leaf events by all nodes. In this example, there are five nodes and each node created leaf events. All nodes know other leaf events. Node *A* creates an event block *v*<sub>1</sub> and *A* calculates the cost functions. Step 2 in Figure \[fig:costfunction\_1\] shows the results of cost functions based on the height and in-degree vectors of node *A*. In the initial step, each value in the vectors are same because all nodes have only leaf events. Node *A* randomly selects *k* nodes and connects *v*<sub>1</sub> to the leaf events of selected nodes. In this example, we set *k*=3 and assume that node *A* selects node *B* and *C*.

<embed src="costfunction_2.pdf" />

Figure \[fig:costfunction\_2\] shows an example of the node selection after a few steps of the simulation in Figure \[fig:costfunction\_1\]. In Figure \[fig:costfunction\_2\], the recent event block is *v*<sub>5</sub> created by node *A*. Node *A* calculates the cost function and selects the other two nodes that have the lowest results of the cost function. In this example, node *B* has 0.5 as the result and other nodes have the same values. Because of this, node *A* first selects node *B* and randomly selects other nodes among nodes *C*, *D*, and *E*.

The height of node *D* in the example is 2 (leaf event and event block *v*<sub>4</sub>). On the other hand, the height of node *D* in node structure of *A* is 1. Node *A* is still not aware of the presence of the event block *v*<sub>4</sub>. It means that there is no path from the event blocks created by node *A* to the event block *v*<sub>4</sub>. Thus, node *A* has 1 as the height of node *D*.

**Input:** Height Vector *H*, In-degree Vector *I* **Output:** reference node *r**e**f* min\_cost ← *I**N**F* *s*<sub>*r**e**f*</sub> ← None *c*<sub>*f*</sub> ← $\\frac{I\_k}{H\_k}$ min\_cost ← *c*<sub>*f*</sub> *s*<sub>*r**e**f*</sub> ← <span>k</span> *s*<sub>*r**e**f*</sub> ← *s*<sub>*r**e**f*</sub> ∪ *k* *r**e**f* ← random select in *s*<sub>*r**e**f*</sub>

Algorithm \[al:ns\] shows the selecting algorithm for selecting reference nodes. The algorithm operates for each node to select a communication partner from other nodes. Line 4 and 5 set min\_cost and *S*<sub>*r**e**f*</sub> to initial state. Line 7 calculates the cost function *c*<sub>*f*</sub> for each node. In line 8, 9, and 10, we find the minimum value of the cost function and set min\_cost and *S*<sub>*r**e**f*</sub> to *c*<sub>*f*</sub> and the ID of each node respectively. Line 11 and 12 append the ID of each node to *S*<sub>*r**e**f*</sub> if min\_cost equals *c*<sub>*f*</sub>. Finally, line 13 selects randomly *k* node IDs from *S*<sub>*r**e**f*</sub> as communication partners. The time complexity of Algorithm 2 is *O*(*n*), where *n* is the number of nodes.

After the reference node is selected, each node communicates and shares information of all event blocks known by them. A node creates an event block by referring to the top event block of the reference node. The Lachesis protocol works and communicates asynchronously. This allows a node to create an event block asynchronously even when another node creates an event block. The communication between nodes does not allow simultaneous communication with the same node.

<embed src="node_selection.pdf" height="264" />

Figure \[fig:node\_selection\] shows an example of the node selection in Lachesis protocol. In this example, there are five nodes (*A*, *B*, *C*, *D*, and *E*) and each node generates the first event blocks, called leaf events. All nodes share other leaf events with each other. In the first step, node *A* generates new event block *a*<sub>1</sub>. Then node *A* calculates the cost function to connect other nodes. In this initial situation, all nodes have one event block called leaf event, thus the height vector and the in-degree vector in node *A* has same values. In other words, the heights of each node are 1 and in-degrees are 0. Node *A* randomly select the other two nodes and connects *a*<sub>1</sub> to the top two event blocks from the other two nodes. Step 2 shows the situation after connections. In this example, node *A* select node *B* and *C* to connect *a*<sub>1</sub> and the event block *a*<sub>1</sub> is connected to the top event blocks of node *B* and *C*. Node *A* only knows the situation of the step 2.

After that, in the example, node *B* generates a new event block *b*<sub>1</sub> and also calculates the cost function. *B* randomly select the other two nodes; *A*, and *D*, since *B* only has information of the leaf events. Node *B* requests to *A* and *D* to connect *b*<sub>1</sub>, then nodes *A* and *D* send information for their top event blocks to node *B* as response. The top event block of node *A* is *a*<sub>1</sub> and node *D* is the leaf event. The event block *b*<sub>1</sub> is connected to *a*<sub>1</sub> and leaf event from node *D*. Step 4 shows these connections.

Event block creation
--------------------

In the Lachesis protocol, every node can create an event block. Each event block refers to other *k* event blocks using their hash values. In the Lachesis protocol, a new event block refers to *k*-neighbor event blocks under the following conditions:

1.  Each of the *k* reference event blocks is the top event blocks of its own node.

2.  One reference should be made to a self-ref that references to an event block of the same node.

3.  The other *k*-1 reference refers to the other *k*-1 top event nodes on other nodes.

<embed src="Ex_eventblock.pdf" style="width:100.0%" />

Figure \[fig:ex\_ebc\] shows the example of an event block creation with a flag table. In this example the recent created event block is *b*<sub>1</sub> by node *B*. The figure shows the node structure of node *B*. We omit the other information such as height and in-degree vectors since we only focus on the change of the flag table with the event block creation in this example. The flag table of *b*<sub>1</sub> in Figure \[fig:ex\_ebc\] is updated with the information of the previous connected event blocks *a*<sub>1</sub>, *b*<sub>0</sub>, and *c*<sub>1</sub>. Thus, the set of the flag table is the results of OR operation among the three root sets for *a*1 (*a*<sub>0</sub>, *b*<sub>0</sub>, and *c*<sub>0</sub>), *b*<sub>0</sub> (*b*<sub>0</sub>), and *c*<sub>1</sub> (*b*<sub>0</sub>, *c*<sub>0</sub>, and *d*<sub>0</sub>).

<embed src="sync.pdf" height="226" />

Figure \[fig:communication process\], shows the communication process is divided into five steps for two nodes to create an event block. Simply, a node *A* requests to *B*. then, *B* responds to *A* directly.

Topological ordering of events using Lamport timestamps
-------------------------------------------------------

Every node has a physical clock and it needs physical time to create an event block. However, for consensus, Lachesis protocols relies on a logical clock for each node. For the purpose, we use *“Lamport timestamps”* to determine the time ordering between event blocks in a asynchronous distributed system.

<embed src="Lamport_timestamps.pdf" style="width:70.0%" />

The Lamport timestamps algorithm is as follows:

1.  Each node increments its count value before creating an event block.

2.  When sending a message include its count value, receiver should consider which sender’s message is received and increments its count value.

3.  If current counter is less than or equal to the received count value from another node, then the count value of the recipient is updated.

4.  If current counter is greater than the received count value from another node, then the current count value is updated.

We use the Lamport’s algorithm to enforce a topological ordering of event blocks and use it in the Atropos selection algorithm.

Since an event block is created based on logical time, the sequence between each event blocks is immediately determined. Because the Lamport timestamps algorithm gives a partial order of all events, the whole time ordering process can be used for Byzantine fault tolerance.

Domination Relation
-------------------

Here, we introduce a new idea that extends the concept of domination.
For a vertex *v* in a DAG *G*, let *G*\[*v*\]=(*V*<sub>*v*</sub>, *E*<sub>*v*</sub>) denote an induced-subgraph of *G* such that *V*<sub>*v*</sub> consists of all ancestors of *v* including *v*, and *E*<sub>*v*</sub> is the induced edges of *V*<sub>*v*</sub> in *G*.
For a set *S* of vertices, an event *v*<sub>*d*</sub> $\\frac{2}{3}$-dominates *S* if there are more than 2/3 of vertices *v*<sub>*x*</sub> in *S* such that *v*<sub>*d*</sub> dominates *v*<sub>*x*</sub>. Recall that *R*<sub>1</sub> is the set of all leaf vertices in *G*. The $\\frac{2}{3}$-dom set *D*<sub>0</sub> is the same as the set *R*<sub>1</sub>.The $\\frac{2}{3}$-dom set *D*<sub>*i*</sub> is defined as follows:
A vertex *v*<sub>*d*</sub> belongs to a $\\frac{2}{3}$-dom set within the graph *G*\[*v*<sub>*d*</sub>\], if *v*<sub>*d*</sub> $\\frac{2}{3}$-dominates *R*<sub>1</sub>. The $\\frac{2}{3}$-dom set *D*<sub>*k*</sub> consists of all roots *d*<sub>*i*</sub> such that *d*<sub>*i*</sub> ∉ *D*<sub>*i*</sub>, ∀ *i* = 1..(*k*-1), and *d*<sub>*i*</sub> $\\frac{2}{3}$-dominates *D*<sub>*i* − 1</sub>.
The $\\frac{2}{3}$-dom set *D*<sub>*i*</sub> is the same with the root set *R*<sub>*i*</sub>, for all nodes.

Examples of domination relation in DAGs
---------------------------------------

This section gives several examples of DAGs and the domination relation between their event blocks.

(a)<img src="domtrees" title="fig:" alt="Examples of OPERA chain and dominator tree" />
(b)<img src="domtrees_add1event" title="fig:" alt="Examples of OPERA chain and dominator tree" />

Figure \[fig:domtrees1\] shows an examples of a DAG and dominator trees.

<img src="domset" alt="An example of OPERA chain and its 2/3 domination graph. The \frac{2}{3}-dom sets are shown in grey." />

Figure \[fig:domset1\] depicts an example of a DAG and 2/3 dom sets.

(a) <img src="deptrees" title="fig:" alt="An example of dependency graphs on individual nodes. From (a)-(c) there is one new event block appended. There is no fork, the simplified dependency graphs become trees." />
(b) <img src="deptrees_mod_add1event" title="fig:" alt="An example of dependency graphs on individual nodes. From (a)-(c) there is one new event block appended. There is no fork, the simplified dependency graphs become trees." />
(c) <img src="deptrees_mod_add2event" title="fig:" alt="An example of dependency graphs on individual nodes. From (a)-(c) there is one new event block appended. There is no fork, the simplified dependency graphs become trees." />

Figure \[fig:deptreesmod1\] shows an example an dependency graphs. On each row, the left most figure shows the latest OPERA chain. The left figures on each row depict the dependency graphs of each node, which are in their compact form. When no fork presents, each of the compact dependency graphs is a tree.

(a)<img src="deptrees_fork" title="fig:" alt="An example of a pair of fork events in an OPERA chain. The fork events are shown in red and green. The OPERA chains from (a) to (d) are different by adding one single event at a time." />
(b)<img src="deptrees_fork_add1event" title="fig:" alt="An example of a pair of fork events in an OPERA chain. The fork events are shown in red and green. The OPERA chains from (a) to (d) are different by adding one single event at a time." />
(c)<img src="deptrees_fork_add2event" title="fig:" alt="An example of a pair of fork events in an OPERA chain. The fork events are shown in red and green. The OPERA chains from (a) to (d) are different by adding one single event at a time." />

Figure \[fig:deptreesfork1\] shows an example of a pair of fork events. Each row shows an OPERA chain (left most) and the compact dependency graphs on each node (right). The fork events are shown in red and green vertices

Root Selection
--------------

All nodes can create event blocks and an event block can be a root when satisfying specific conditions. Not all event blocks can be roots. First, the first created event blocks are themselves roots. These leaf event blocks form the first root set *R*<sub>*S*<sub>1</sub></sub> of the first frame *f*<sub>1</sub>. If there are total *n* nodes and these nodes create the event blocks, then the cardinality of the first root set |*R*<sub>*S*<sub>1</sub></sub>| is *n*. Second, if an event block *e* can reach at least 2n/3 roots, then *e* is called a root. This event *e* does not belong to *R*<sub>*S*1</sub>, but the next root set *R*<sub>*S*<sub>2</sub></sub> of the next frame *f*<sub>2</sub>. Thus, excluding the first root set, the range of cardinality of root set *R*<sub>*S*<sub>*k*</sub></sub> is 2*n*/3 &lt; |*R*<sub>*S*<sub>*k*</sub></sub>|≤*n*. The event blocks including *R*<sub>*S*<sub>*k*</sub></sub> before *R*<sub>*S*<sub>*k* + 1</sub></sub> is in the frame *f*<sub>*k*</sub>. The roots in *R*<sub>*S*<sub>*k* + 1</sub></sub> does not belong to the frame *f*<sub>*k*</sub>. Those are included in the frame *f*<sub>*k* + 1</sub> when a root belonging to *R*<sub>*S*<sub>*k* + 2</sub></sub> occurs.

We introduce the use of a flag table to quickly determine whether a new event block becomes a root. Each node maintains a flag table of the top event block. Every event block that is newly created is assigned *k* hashes for its *k* referenced event blocks. We apply an *O**R* operation on each set in the flag table of the referenced event blocks.

\[H\] <embed src="Root_selection.pdf" title="fig:" height="226" />

Figure \[fig:ex\_ft\] shows an example of how to use flag tables to determine a root. In this example, *b*<sub>1</sub> is the most recently created event block. We apply an *O**R* operation on each set of the flag tables for *b*<sub>1</sub>’s *k* referenced event blocks. The result is the flag table of *b*<sub>1</sub>. If the cardinality of the root set in *b*<sub>1</sub>’s flag table is more than 2*n*/3, *b*<sub>1</sub> is a root. In this example, the cardinality of the root set in *b*<sub>1</sub> is 4, which is greater than 2*n*/3 (*n*=5). Thus, *b*<sub>1</sub> becomes root. In this example, *b*<sub>1</sub> is added to frame *f*<sub>2</sub> since *b*<sub>1</sub> becomes new root.

The root selection algorithm is as follows:

1.  The first event blocks are considered as roots.

2.  When a new event block is added in the OPERA chain (DAG), we check whether the event block is a root by applying an *O**R* operation on each set of the flag tables connected to the new event block. If the cardinality of the root set in the flag table for the new event block is more than 2n/3, the new event block becomes a root.

3.  When a new root appears on the OPERA chain, nodes update their frames. If one of the new event blocks becomes a root, all nodes that share the new event block add the hash value of the event block to their frames.

4.  The new root set is created if the cardinality of the previous root set *R*<sub>*S*<sub>*p*</sub></sub> is more than 2n/3 and the new event block can reach 2*n*/3 roots in *R*<sub>*S*<sub>*p*</sub></sub>.

5.  When the new root set *R*<sub>*S*<sub>*k* + 1</sub></sub> is created, the event blocks from the previous root set *R*<sub>*S*<sub>*k*</sub></sub> to before *R*<sub>*S*<sub>*k* + 1</sub></sub> belong to the frame *f*<sub>*k*</sub>.

Clotho Selection
----------------

A Clotho is a root that satisfies the Clotho creation conditions. Clotho creation conditions are that more than 2n/3 nodes know the root and a root knows this information.

In order for a root *r* in frame *f*<sub>*i*</sub> to become a Clotho, *r* must be reached by more than n/3 roots in the frame *f*<sub>*i* + 1</sub>. Based on the definition of the root, each root reaches more than 2n/3 roots in previous frames. If more than n/3 roots in the frame *f*<sub>*i* + 1</sub> can reach *r*, then *r* is spread to all roots in the frame *f*<sub>*i* + 2</sub>. It means that all nodes know the existence of *r*. If we have any root in the frame *f*<sub>*i* + 3</sub>, a root knows that *r* is spread to more than 2n/3 nodes. It satisfies Clotho creation conditions.

\[H\] <embed src="frame4.pdf" title="fig:" style="width:50.0%" />

In the example in Figure \[fig:frame4\], n is 5 and each circle indicates a root in a frame. Each arrow means one root can reach (happened-before) to the previous root. Each root has 4 or 5 arrows (out-degree) since n is 5 (more than 2n/3 ≥ 4). *b*<sub>1</sub> and *c*<sub>2</sub> in frame *f*<sub>2</sub> are roots that can reach *c*<sub>0</sub> in frame *f*<sub>1</sub>. *d*<sub>1</sub> and *e*<sub>1</sub> also can reach *c*<sub>0</sub>, but we only marked *b*<sub>1</sub> and *c*<sub>2</sub> (when n is 5, more than n/3 ≥ 2) since we show at least more than n/3 conditions in this example. And it was marked with a blue bold arrow (Namely, the roots that can reach root *c*<sub>0</sub> have the blue bold arrow). In this situation, an event block must be able to reach *b*<sub>1</sub> or *c*<sub>2</sub> in order to become a root in frame *f*<sub>3</sub> (In our example, n=5, more than n/3 ≥ 2, and more than 2n/3 ≥ 4. Thus, to be a root, either must be reached). All roots in frame *f*<sub>3</sub> reach *c*<sub>0</sub> in frame *f*<sub>1</sub>.

To be a root in frame *f*<sub>4</sub>, an event block must reach more than 2n/3 roots in frame *f*<sub>3</sub> that can reach *c*<sub>0</sub>. Therefore, if any of the root in frame *f*<sub>4</sub> exists, the root must have happened-before more than 2n/3 roots in frame *f*<sub>3</sub>. Thus, the root of *f*<sub>4</sub> knows that *c*<sub>0</sub> is spread over more than 2n/3 of the entire nodes. Thus, we can select *c*<sub>0</sub> as Clotho.

<embed src="Clotho_fig1.pdf" style="width:80.0%" />

Figure \[fig:Clotho\] shows an example of a Clotho. In this example, all roots in the frame *f*<sub>1</sub> have happened-before more than n/3 roots in the frame *f*<sub>2</sub>. We can select all roots in the frame *f*<sub>1</sub> as Clotho since the recent frame is *f*<sub>4</sub>.

\[H\]

**Input**: a root *r* *c*.*i**s*\_*c**l**o**t**h**o* ← *n**i**l* *c*.*y**e**s* ← 0 c.yes ← c.yes + 1 *c*.*i**s*\_*c**l**o**t**h**o* ← *y**e**s*

Algorithm \[al:acs\] shows the pseudo code for Clotho selection. The algorithm takes a root *r* as input. Line 4 and 5 set *c*.*i**s*\_*c**l**o**t**h**o* and *c*.*y**e**s* to *n**i**l* and 0 respectively. Line 6-8 checks whether any root *c*′ in *f**r**a**m**e*(*i* − 3, *r*) has happened-before with the 2n/3 condition *c* where *i* is the current frame. In line 9-10, if the number of roots in *f**r**a**m**e*(*i* − 2, *r*) which happened-before *c* is more than 2*n*/3, the root *c* is set as a Clotho. The time complexity of Algorithm 3 is *O*(*n*<sup>2</sup>), where *n* is the number of nodes.

<embed src="Clotho_fig2.pdf" />

Figure \[fig:ClothoNodeA\] shows the state of node *A* when a Clotho is selected. In this example, node *A* knows all roots in the frame *f*<sub>1</sub> become Clotho’s. Node *A* prunes unnecessary information on its own structure. In this case, node *A* prunes the root set in the frame *f*<sub>1</sub> since all roots in the frame *f*<sub>1</sub> become Clotho and the Clotho Check list stores the Clotho information.

Atropos Selection
-----------------

Atropos selection algorithm is the process in which the candidate time generated from Clotho selection is shared with other nodes, and each root re-selects candidate time repeatedly until all nodes have same candidate time for a Clotho.

After a Clotho is nominated, each node then computes a candidate time of the Clotho. If there are more than two-thirds of the nodes that compute the same value for candidate time, that time value is recorded. Otherwise, each node reselects candidate time. By the reselection process, each node reaches time consensus for candidate time of Clotho as the OPERA chain (DAG) grows. The candidate time reaching the consensus is called Atropos consensus time. After Atropos consensus time is computed, the Clotho is nominated to Atropos and each node stores the hash value of Atropos and Atropos consensus time in Main-Chain (blockchain). The Main-chain is used for time order between event blocks. The proof of Atropos consensus time selection is shown in the section \[se:proof\].

<embed src="Atropos_fig1.pdf" height="302" />

Figure \[fig:Atropos\] shows the example of Atropos selection. In Figure \[fig:Clotho\], all roots in the frame *f*<sub>1</sub> are selected as Clotho through the existence of roots in the frame *f*<sub>4</sub>. Each root in the frame *f*<sub>5</sub> computes candidate time using timestamps of reachable roots in the frame *f*<sub>4</sub>. Each root in the frame *f*<sub>5</sub> stores the candidate time to min-max value space. The root *r*<sub>6</sub> in the frame *f*<sub>6</sub> can reach more than 2n/3 roots in *f*<sub>5</sub> and *r*<sub>6</sub> can know the candidate time of the reachable roots that *f*<sub>5</sub> takes. If *r*<sub>6</sub> knows the same candidate time than more than 2n/3, we select the candidate time as Atropos consensus time. Then all Clotho in the frame *f*<sub>1</sub> become Atropos.

<embed src="Atropos_fig2.pdf" />

Figure \[fig:Atropos\_Node\] shows the state of node *B* when Atropos is selected. In this example, node *B* knows all roots in the frame *f*<sub>1</sub> become Atropos. Then node *B* prunes information of the frame *f*<sub>1</sub> in clotho check list since all roots in the frame *f*<sub>1</sub> become Atropos and main chain stores Atropos information.

\[H\]

**Input**: *c*.*C**l**o**t**h**o* in frame *f*<sub>*i*</sub> *c*.*c**o**n**s**e**n**s**u**s*\_*t**i**m**e* ← *n**i**l* *m* ← the index of the last frame *f*<sub>*m*</sub> *R* ← be the Root set *R*<sub>*S*<sub>*i* + *d*</sub></sub> in frame *f*<sub>*i* + *d*</sub> *r*.*t**i**m**e*(*c*) ← *r*.*l**a**m**p**o**r**t*\_*t**i**m**e* s ← the set of Root in *f*<sub>*j* − 1</sub> that *r* can be happened-before with 2n/3 condition t ← RESELECTION(s, *c*) k ← the number of root having *t* in *s* *c*.*c**o**n**s**e**n**s**u**s*\_*t**i**m**e* ← *t* *r*.*t**i**m**e*(*c*) ← *t* *r*.*t**i**m**e*(*c*) ← *t* *r*.*t**i**m**e*(*c*) ← the minimum value in *s*

\[H\]

<span> ALG@cmd@@L @Function @currentfunction<span>Reselection</span></span> <span> bsphack @writeauxout<span> </span> esphack </span> **Input**: Root set *R*, and Clotho *c* **Output**: candidate time *t* *τ* ← set of all *t*<sub>*i*</sub> = *r*.*t**i**m**e*(*c*) for all *r* in *R* *D* ← set of tuples (*t*<sub>*i*</sub>, *c*<sub>*i*</sub>) computed from *τ*, where *c*<sub>*i*</sub> = *c**o**u**n**t*(*t*<sub>*i*</sub>) *m**a**x*\_*c**o**u**n**t* ← *m**a**x*(*c*<sub>*i*</sub>) *t* ← *i**n**f**i**n**i**t**e* *t* ← *t*<sub>*i*</sub> **return** *t*

Algorithm \[al:atc\] and \[al:resel\] show pseudo code of Atropos consensus time selection and Consensus time reselection. In Algorithm \[al:atc\], at line 6, *d* saves the deference of relationship between root set of *c* and *w*. Thus, line 8 means that *w* is one of the elements in root set of the frame *f*<sub>*i* + 3</sub>, where the frame *f*<sub>*i*</sub> includes *c*. Line 10, each root in the frame *f*<sub>*j*</sub> selects own Lamport timestamp as candidate time of *c* when they confirm root *c* as Cltoho. In line 12, 13, and 14, *s*, *t*, and *k* save the set of root that *w* can be happened-before with 2n/3 condition *c*, the result of *R**E**S**E**L**E**C**T**I**O**N* function, and the number of root in *s* having *t*. Line 15 is checking whether there is a difference as much as *h* between *i* and *j* where *h* is a constant value for minimum selection frame. Line 16-20 is checking whether more than two-thirds of root in the frame *f*<sub>*j* − 1</sub> nominate the same candidate time. If two-thirds of root in the frame *f*<sub>*j* − 1</sub> nominate the same candidate time, the root *c* is assigned consensus time as *t*. Line 22 is minimum selection frame. In minimum selection frame, minimum value of candidate time is selected to reach byzantine agreement. Algorithm \[al:resel\] operates in the middle of Algorithm \[al:atc\]. In Algorithm \[al:resel\], input is a root set *W* and output is a reselected candidate time. Line 4-5 computes the frequencies of each candidate time from all the roots in *W*. In line 6-11, a candidate time which is smallest time that is the most nomitated. The time complexity of Algorithm \[al:resel\] is *O*(*n*) where *n* is the number of nodes. Since Algorithm \[al:atc\] includes Algorithm \[al:resel\], the time complexity of Algorithm \[al:atc\] is *O*(*n*<sup>2</sup>) where *n* is the number of nodes.

In the Atropos Consensus Time Selection algorithm, nodes reach consensus agreement about candidate time of a Clotho without additional communication (i.e., exchanging candidate time) with each other. Each node communicates with each other through the Lachesis protocol, the OPERA chain of all nodes grows up into same shape. This allows each node to know the candidate time of other nodes based on its OPERA chain and reach a consensus agreement. The proof that the agreement based on OPERA chain become agreement in action is shown in the section \[se:proof\].

Atropos can be determined by the consensus time of each Clotho. It is an event block that is determined by finality and is non-modifiable. Furthermore, all event blocks can be reached from Atropos guarantee finality.

Lachesis Consensus
------------------

<img src="pBFTtoPath" alt="Consensus Method in a DAG (combines chain with consensus process of pBFT)" height="264" />

Figure \[fig:pBFTtoPath\] illustrates how consensus is reached through the domination relation in the OPERA chain. In the figure, leaf set, denoted by *R*<sub>*s*0</sub>, consists of the first event blocks created by individual participant nodes. *V* is the set of event blocks that do not belong neither in *R*<sub>*s*0</sub> nor in any root set *R*<sub>*s**i*</sub>. Given a vertex *v* in *V* ∪ *R*<sub>*s**i*</sub>, there exists a path from *v* that can reach a leaf vertex *u* in *R*<sub>*s*0</sub>. Let *r*<sub>1</sub> and *r*<sub>2</sub> be root event blocks in root set *R*<sub>*s*1</sub> and *R*<sub>*s*2</sub>, respectively. *r*<sub>1</sub> is the block where a quorum or more blocks exist on a path that reaches a leaf event block. Every path from *r*<sub>1</sub> to a leaf vertex will contain a vertex in *V*<sub>1</sub>. Thus, if there exists a vertex *r* in *V*<sub>1</sub> such that *r* is created by more than a quorum of participants, then *r* is already included in *R*<sub>*s*1</sub>. Likewise, *r*<sub>2</sub> is a block that can be reached for *R*<sub>*s*1</sub> including *r*<sub>1</sub> through blocks made by a quorum of participants. For all leaf event blocks that could be reached by *r*<sub>1</sub>, they are connected with more than quorum participants through the presence of *r*<sub>1</sub>. The existence of the root *r*<sub>2</sub> shows that information of *r*<sub>1</sub> is connected with more than a quorum. This kind of a path search allows the chain to reach consensus in a similar manner as the pBFT consensus processes. It is essential to keep track of the blocks satisfying the pBFT consensus process for quicker path search; our OPERA chain and Main-chain keep track of these blocks.

The sequential order of each event block is an important aspect for Byzantine fault tolerance. In order to determine the pre-and-post sequence between all event blocks, we use Atropos consensus time, Lamport timestamp algorithm and the hash value of the event block.

<embed src="topological_ordering_rule.pdf" style="width:100.0%" />

First, when each node creates event blocks, they have a logical timestamp based on Lamport timestamp. This means that they have a partial ordering between the relevant event blocks. Each Clotho has consensus time to the Atropos. This consensus time is computed based on the logical time nominated from other nodes at the time of the 2n/3 agreement.

Each event block is based on the following three rules to reach an agreement:

1.  If there are more than one Atropos with different times on the same frame, the event block with smaller consensus time has higher priority.

2.  If there are more than one Atropos having any of the same consensus time on the same frame, determine the order based on the own logical time from Lamport timestamp.

3.  When there are more than one Atropos having the same consensus time, if the local logical time is same, a smaller hash value is given priority through hash function.

<embed src="topological_ordering.pdf" style="width:90.0%" />

Figure \[fig:sequence of operachain\] shows the part of OPERA chain in which the final consensus order is determined based on these 3 rules. The number represented by each event block is a logical time based on Lamport timestamp. Final topological consensus order containing the event blocks are based on agreement from the apropos. Based on each Atropos, they will have different colors depending on their range.

Detecting Forks
---------------

<span>  ***(Fork)*** <span>A pair of events (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>) is a fork if *v*<sub>*x*</sub> and *v*<sub>*y*</sub> have the same creator, but neither is a self-ancestor of the other. Denoted by *v*<sub>*x*</sub> ⋔ *v*<sub>*y*</sub>.</span></span>

For example, let *v*<sub>*z*</sub> be an event in node *n*<sub>1</sub> and two child events *v*<sub>*x*</sub> and *v*<sub>*y*</sub> of *v*<sub>*z*</sub>. if *v*<sub>*x*</sub>↪<sup>*s*</sup>*v*<sub>*z*</sub>, *v*<sub>*y*</sub>↪<sup>*s*</sup>*v*<sub>*z*</sub>, $v\_x \\not {\\hookrightarrow^{s}}v\_y$, $v\_y \\not {\\hookrightarrow^{s}}v\_z$, then (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>) is a fork. The fork relation is symmetric; that is *v*<sub>*x*</sub> ⋔ *v*<sub>*y*</sub> iff *v*<sub>*y*</sub> ⋔ *v*<sub>*x*</sub>.

By definition, (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>) is a fork if *c**r*(*v*<sub>*x*</sub>)=*c**r*(*v*<sub>*y*</sub>), $v\_x \\not {\\hookrightarrow^{a}}v\_y$ and $v\_y \\not {\\hookrightarrow^{a}}v\_x$. Using Happened-Before, the second part means $v\_x \\not \\rightarrow v\_y$ and $v\_y \\not \\rightarrow v\_x$. By definition of concurrent, we get *v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub>.

If there is a fork *v*<sub>*x*</sub> ⋔ *v*<sub>*y*</sub>, then *v*<sub>*x*</sub> and *v*<sub>*y*</sub> cannot both be roots on honest nodes.

Here, we show a proof by contradiction. Any honest node cannot accept a fork so *v*<sub>*x*</sub> and *v*<sub>*y*</sub> cannot be roots on the same honest node. Now we prove a more general case. Suppose that both *v*<sub>*x*</sub> is a root of *n*<sub>*x*</sub> and *v*<sub>*y*</sub> is root of *n*<sub>*y*</sub>, where *n*<sub>*x*</sub> and *n*<sub>*y*</sub> are honest nodes. Since *v*<sub>*x*</sub> is a root, it reached events created by more than 2/3 of member nodes. Similarly, *v*<sub>*y*</sub> is a root, it reached events created by more than 2/3 of member nodes. Thus, there must be an overlap of more than *n*/3 members of those events in both sets. Since we assume less than *n*/3 members are not honest, so there must be at least one honest member in the overlap set. Let *n*<sub>*m*</sub> be such an honest member. Because *n*<sub>*m*</sub> is honest, *n*<sub>*m*</sub> does not allow the fork.