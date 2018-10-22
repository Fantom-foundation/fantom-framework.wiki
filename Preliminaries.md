Preliminaries
=============

The protocol is run via nodes representing users’ machines which together create a network. The basic units of the protocol are called event blocks - a data structure created by a single node to share transaction and user information with the rest of the network. These event blocks reference previous event blocks that are known to the node. This flow or stream of information creates a sequence of history.

The history of the protocol can be represented by a directed acyclic graph *G* = (*V*, *E*), where *V* is a set of vertices and *E* is a set of edges. Each vertex in a row (node) represents an event. Time flows left-to-right of the graph, so left vertices represent earlier events in history.

For a graph *G*, a path *p* in *G* is a sequence of vertices (*v*<sub>1</sub>, *v*<sub>2</sub>, …, *v*<sub>*k*</sub>) by following the edges in *E*. Let *v*<sub>*c*</sub> be a vertex in *G*. A vertex *v*<sub>*p*</sub> is the *parent* of *v*<sub>*c*</sub> if there is an edge from *v*<sub>*p*</sub> to *v*<sub>*c*</sub>. A vertex *v*<sub>*a*</sub> is an *ancestor* of *v*<sub>*c*</sub> if there is a path from *v*<sub>*a*</sub> to *v*<sub>*c*</sub>.

<embed src="OPERA_chain.pdf" height="188" />

Figure \[fig:operachain\] shows an example of an OPERA chain (DAG) constructed through the Lachesis protocol. Event blocks are representated by circles. Blocks of the same frame have the same color.

Basic Definitions
-----------------

<span>  ***(Lachesis)*** <span>The set of *protocols*</span></span>

<span>  ***(Node)*** <span>Each machine that participates in the Lachesis protocol is called a *node*. Let *n* denote the total number of nodes.</span></span>

<span>  ***(*k*)*** <span>A *constant* defined in the system.</span></span>

<span>  ***(Peer node)*** <span>A node *n*<sub>*i*</sub> has *k* *peer nodes*.</span></span>

<span>  ***(Process)*** <span>A process *p*<sub>*i*</sub> represents a machine or a *node*. The process identifier of *p*<sub>*i*</sub> is *i*. A set *P* = {1,...,*n*} denotes the set of process identifiers.</span></span>

<span>  ***(Channel)*** <span>A process *i* can send messages to process *j* if there is a channel (*i*,*j*). Let *C* ⊆ {(*i*,*j*) s.t. *i*, *j* ∈ *P*} denote the set of channels.</span></span>

<span>  ***(Event block)*** <span>Each node can create event blocks, send (receive) messages to (from) other nodes.The structure of an event block includes the signature, generation time, transaction history, and hash information to references.</span></span>

All nodes can create event blocks. The information of the referenced event blocks can be copied by each node. The first event block of each node is called a *leaf event*.

Suppose a node *n*<sub>*i*</sub> creates an event *v*<sub>*c*</sub> after an event *v*<sub>*s*</sub> in *n*<sub>*i*</sub>. Each event block has exactly *k* references. One of the references is self-reference, and the other *k*-1 references point to the top events of *n*<sub>*i*</sub>’s *k*-1 peer nodes.

<span>  ***(Top event)*** <span>An event *v* is a top event of a node *n*<sub>*i*</sub> if there is no other event in *n*<sub>*i*</sub> referencing *v*.</span></span>

<span>  ***(Height Vector)*** <span>The height vector is the number of event blocks *created* by the *i*<sup>*t**h*</sup> node.</span></span>

<span>  ***(In-degree Vector)*** <span>The in-degree vector refers to the number of *edges* from other event blocks created by other nodes to the top event block of this node. The top event block indicates the most recently created event block by this node.</span></span>

<span>  ***(Ref)*** <span>An event *v*<sub>*r*</sub> is called “ref" of event *v*<sub>*c*</sub> if the reference hash of *v*<sub>*c*</sub> points to the event *v*<sub>*r*</sub>. Denoted by *v*<sub>*c*</sub>↪<sup>*r*</sup>*v*<sub>*r*</sub>. For simplicity, we can use ↪ to denote a reference relationship (either ↪<sup>*r*</sup> or ↪<sup>*s*</sup>).</span></span>

<span>  ***(Self-ref)*** <span>An event *v*<sub>*s*</sub> is called “self-ref" of event *v*<sub>*c*</sub>, if the self-ref hash of *v*<sub>*c*</sub> points to the event *v*<sub>*s*</sub>. Denoted by *v*<sub>*c*</sub>↪<sup>*s*</sup>*v*<sub>*s*</sub>.</span></span>

<span>  ***(*k* references)*** <span>Each event block has at least *k* references. One of the references is self-reference, and the other *k*-1 references point to the top events of *n*<sub>*i*</sub>’s *k*-1 peer nodes.</span></span>

<span>  ***(Self-ancestor)*** <span>An event block *v*<sub>*a*</sub> is self-ancestor of an event block *v*<sub>*c*</sub> if there is a sequence of events such that *v*<sub>*c*</sub>↪<sup>*s*</sup>*v*<sub>1</sub>↪<sup>*s*</sup>…↪<sup>*s*</sup>*v*<sub>*m*</sub>↪<sup>*s*</sup>*v*<sub>*a*</sub>. Denoted by *v*<sub>*c*</sub>↪<sup>*s**a*</sup>*v*<sub>*a*</sub>.</span></span>

<span>  ***(Ancestor)*** <span>An event block *v*<sub>*a*</sub> is an ancestor of an event block *v*<sub>*c*</sub> if there is a sequence of events such that *v*<sub>*c*</sub> ↪ *v*<sub>1</sub> ↪ … ↪ *v*<sub>*m*</sub> ↪ *v*<sub>*a*</sub>. Denoted by *v*<sub>*c*</sub>↪<sup>*a*</sup>*v*<sub>*a*</sub>.</span></span>

For simplicity, we simply use *v*<sub>*c*</sub>↪<sup>*a*</sup>*v*<sub>*s*</sub> to refer both ancestor and self-ancestor relationship, unless we need to distinguish the two cases.

<span>  ***(Flag Table)*** <span>The flag table is a *n**x**k* matrix, where n is the number of nodes and k is the number of roots that an event block can reach. If an event block *e* created by *i*<sup>*t**h*</sup> node can reach *j*<sup>*t**h*</sup> root, then the flag table stores the hash value of the *j*<sup>*t**h*</sup> root.</span></span>

Lamport timestamps
------------------

Our Lachesis protocols relies on Lamport timestamps to define a topological ordering of event blocks in OPERA chain. By using Lamport timestamps, we do not rely on physical clocks to determine a partial ordering of events.

The “happened before“ relation, denoted by →, gives a partial ordering of events from a distributed system of nodes. Each node *n*<sub>*i*</sub> (also called a process) is identified by its process identifier *i*. For a pair of event blocks *v* and *v*′, the relation ”→" satisfies: (1) If *v* and *v*′ are events of process *P*<sub>*i*</sub>, and *v* comes before *v*′, then *b* → *v*′. (2) If *v* is the send(*m*) by one process and *v*′ is the receive(*m*) by another process, then *v* → *v*′. (3) If *v* → *v*′ and *v*′→*v*″ then *v* → *v*″. Two distinct events *v* and *v*′ are said to be concurrent if *v* ↛ *v*′ and *v*′↛*v*.

For an arbitrary total ordering ≺ of the processes, a relation ⇒ is defined as follows: if *v* is an event in process *P*<sub>*i*</sub> and *v*′ is an event in process *P*<sub>*j*</sub>, then *v* ⇒ *v*′ if and only if either (i) *C*<sub>*i*</sub>(*v*)&lt;*C*<sub>*j*</sub>(*v*′) or (ii) *C*(*v*)=*C*<sub>*j*</sub>(*v*′) and *P*<sub>*i*</sub> ≺ *P*<sub>*j*</sub>. This defines a total ordering, and that the Clock Condition implies that if *v* → *v*′ then *v* ⇒ *v*′.

We use this total ordering in our Lachesis protocol. This ordering is used to determine consensus time, as described in Section \[se:lca\].

<span>  ***(Happened-Immediate-Before)*** <span>An event block *v*<sub>*x*</sub> is said Happened-Immediate-Before an event block *v*<sub>*y*</sub> if *v*<sub>*x*</sub> is a (self-) ref of *v*<sub>*y*</sub>. Denoted by *v*<sub>*x*</sub> ↦ *v*<sub>*y*</sub>.</span></span>

<span>  ***(Happened-before)*** <span>An event block *v*<sub>*x*</sub> is said Happened-Before an event block *v*<sub>*y*</sub> if *v*<sub>*x*</sub> is a (self-) ancestor of *v*<sub>*y*</sub>. Denoted by *v*<sub>*x*</sub> → *v*<sub>*y*</sub>.</span></span>

Happened-before is the relationship between nodes which have event blocks. If there is a path from an event block *v*<sub>*x*</sub> to *v*<sub>*y*</sub>, then *v*<sub>*x*</sub> Happened-before *v*<sub>*y*</sub>. “*v*<sub>*x*</sub> Happened-before *v*<sub>*y*</sub>" means that the node creating *v*<sub>*y*</sub> knows event block *v*<sub>*x*</sub>. This relation is the transitive closure of happens-immediately-before. Thus, an event *v*<sub>*x*</sub> happened before an event *v*<sub>*y*</sub> if one of the followings happens: (a) *v*<sub>*y*</sub>↪<sup>*s*</sup>*v*<sub>*x*</sub>, (b) *v*<sub>*y*</sub>↪<sup>*r*</sup>*v*<sub>*x*</sub>, or (c) *v*<sub>*y*</sub>↪<sup>*a*</sup>*v*<sub>*x*</sub>. The happened-before relation of events form an acyclic directed graph *G*′=(*V*, *E*′) such that an edge (*v*<sub>*i*</sub>, *v*<sub>*j*</sub>)∈*E*′ has a reverse direction of the same edge in *E*.

<span>  ***(Concurrent)*** <span>Two event blocks *v*<sub>*x*</sub> and *v*<sub>*y*</sub> are said concurrent if neither of them happened before the other. Denoted by *v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub>.</span></span>

Given two vertices *v*<sub>*x*</sub> and *v*<sub>*y*</sub> both contained in two OPERA chains (DAGs) *G*<sub>1</sub> and *G*<sub>2</sub> on two nodes. We have the following:
(1) *v*<sub>*x*</sub> → *v*<sub>*y*</sub> in *G*<sub>1</sub> if *v*<sub>*x*</sub> → *v*<sub>*y*</sub> in *G*<sub>2</sub>;
(2)*v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub> in *G*<sub>1</sub> if *v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub> in *G*<sub>2</sub>.

State Definitions
-----------------

Each node has a local state, a collection of histories, messages, event blocks, and peer information, we describe the components of each.

<span>  ***(State)*** <span>A state of a process *i* is denoted by *s*<sub>*j*</sub><sup>*i*</sup>.</span></span>

<span>  ***(Local State)*** <span>A local state consists of a sequence of event blocks *s*<sub>*j*</sub><sup>*i*</sup> = *v*<sub>0</sub><sup>*i*</sup>, *v*<sub>1</sub><sup>*i*</sup>, …, *v*<sub>*j*</sub><sup>*i*</sup>.</span></span>

In a DAG-based protocol, each *v*<sub>*j*</sub><sup>*i*</sup> event block is valid only if the reference blocks exist before it. From a local state *s*<sub>*j*</sub><sup>*i*</sup>, one can reconstruct a unique DAG. That is, the mapping from a local state *s*<sub>*j*</sub><sup>*i*</sup> into a DAG is *injective* or one-to-one. Thus, for Fantom, we can simply denote the *j*-th local state of a process *i* by the DAG *g*<sub>*j*</sub><sup>*i*</sup> (often we simply use *G*<sub>*i*</sub> to denote the current local state of a process *i*).

<span>  ***(Action)*** <span>An action is a function from one local state to another local state.</span></span>

Generally speaking, an action can be one of: a *s**e**n**d*(*m*) action where *m* is a message, a *r**e**c**e**i**v**e*(*m*) action, and an internal action. A message *m* is a triple ⟨*i*, *j*, *B*⟩ where *i* ∈ *P* is the sender of the message, *j* ∈ *P* is the message recipient, and *B* is the body of the message. Let *M* denote the set of messages. In the Lachesis protocol, *B* consists of the content of an event block *v*.
Semantics-wise, in Lachesis, there are two actions that can change a process’s local state: creating a new event and receiving an event from another process.
<span>  ***(Event)*** <span>An event is a tuple ⟨*s*, *α*, *s*′⟩ consisting of a state, an action, and a state. Sometimes, the event can be represented by the end state *s*′.</span></span>

The *j*-th event in history *h*<sub>*i*</sub> of process *i* is ⟨*s*<sub>*j* − 1</sub><sup>*i*</sup>, *α*, *s*<sub>*j*</sub><sup>*i*</sup>⟩, denoted by *v*<sub>*j*</sub><sup>*i*</sup>.

<span>  ***(Local history)*** <span>A local history *h*<sub>*i*</sub> of process *i* is a (possibly infinite) sequence of alternating local states — beginning with a distinguished initial state. A set *H*<sub>*i*</sub> of possible local histories for each process *i* in *P*.</span></span>

The state of a process can be obtained from its initial state and the sequence of actions or events that have occurred up to the current state. In the Lachesis protocol, we use append-only semantics. The local history may be equivalently described as either of the following:
*h*<sub>*i*</sub> = *s*<sub>0</sub><sup>*i*</sup>, *α*<sub>1</sub><sup>*i*</sup>, *α*<sub>2</sub><sup>*i*</sup>, *α*<sub>3</sub><sup>*i*</sup>…
*h*<sub>*i*</sub> = *s*<sub>0</sub><sup>*i*</sup>, *v*<sub>1</sub><sup>*i*</sup>, *v*<sub>2</sub><sup>*i*</sup>, *v*<sub>3</sub><sup>*i*</sup>…
*h*<sub>*i*</sub> = *s*<sub>0</sub><sup>*i*</sup>, *s*<sub>1</sub><sup>*i*</sup>, *s*<sub>2</sub><sup>*i*</sup>, *s*<sub>3</sub><sup>*i*</sup>, …

In Lachesis, a local history is equivalently expressed as:
*h*<sub>*i*</sub> = *g*<sub>0</sub><sup>*i*</sup>, *g*<sub>1</sub><sup>*i*</sup>, *g*<sub>2</sub><sup>*i*</sup>, *g*<sub>3</sub><sup>*i*</sup>, …
 where *g*<sub>*j*</sub><sup>*i*</sup> is the *j*-th local DAG (local state) of the process *i*. <span>  ***(Run)*** <span>Each asynchronous run is a vector of local histories. Denoted by *σ* = ⟨*h*<sub>1</sub>, *h*<sub>2</sub>, *h*<sub>3</sub>, ...*h*<sub>*N*</sub>⟩.</span></span>

Let *Σ* denote the set of asynchronous runs. We can now use Lamport’s theory to talk about global states of an asynchronous system. A global state of run *σ* is an *n*-vector of prefixes of local histories of *σ*, one prefix per process. The happens-before relation can be used to define a consistent global state, often termed a consistent cut, as follows.

Consistent Cut
--------------

Consistent cuts represent the concept of scalar time in distributed computation, it is possible to distinguish between a “before" and an “after"

In the Lachesis protocol, an OPERA chain *G* = (*V*, *E*) is a directed acyclic graph (DAG). *V* is a set of vertices and *E* is a set of edges. DAG is a directed graph with no cycle. There is no path that has source and destination at the same vertex. A path is a sequence of vertices (*v*<sub>1</sub>, *v*<sub>2</sub>, ..., *v*<sub>*k* − 1</sub>, *v*<sub>*k*</sub>) that uses no edge more than once.

An asynchronous system consists of the following sets: a set *P* of process identifiers; a set *C* of channels; a set *H*<sub>*i*</sub> is the set of possible local histories for each process *i*; a set *A* of asynchronous runs; a set *M* of all messages.

Each process / node in Lachesis selects *k* other nodes as peers. For certain gossip protocol, nodes may be constrained to gossip with its *k* peers. In such a case, the set of channels *C* can be modelled as follows. If node *i* selects node *j* as a peer, then (*i*, *j*)∈*C*. In general, one can express the history of each node in DAG-based protocol in general or in Lachesis protocol in particular, in the same manner as in the CCK paper .

<span>  ***(Consistent cut)*** <span>A consistent cut of a run *σ* is any global state such that if *v*<sub>*x*</sub><sup>*i*</sup> → *v*<sub>*y*</sub><sup>*j*</sup> and *v*<sub>*y*</sub><sup>*j*</sup> is in the global state, then *v*<sub>*x*</sub><sup>*i*</sup> is also in the global state. Denoted by **c**(*σ*).</span></span>

The concept of consistent cut formalizes such a global state of a run. A consistent cut consists of all consistent DAG chains. A received event block exists in the global state implies the existence of the original event block. Note that a consistent cut is simply a vector of local states; we will use the notation **c**(*σ*)\[*i*\] to indicate the local state of *i* in cut **c** of run *σ*.

A message chain of an asynchronous run is a sequence of messages *m*<sub>1</sub>, *m*<sub>2</sub>, *m*<sub>3</sub>, …, such that, for all *i*, *r**e**c**e**i**v**e*(*m*<sub>*i*</sub>) → *s**e**n**d*(*m*<sub>*i* + 1</sub>). Consequently, *s**e**n**d*(*m*<sub>1</sub>) → *r**e**c**e**i**v**e*(*m*<sub>1</sub>) → *s**e**n**d*(*m*<sub>2</sub>) → *r**e**c**e**i**v**e*(*m*<sub>2</sub>) → *s**e**n**d*(*m*<sub>3</sub>) ….

The formal semantics of an asynchronous system is given via the satisfaction relation ⊢. Intuitively **c**(*σ*)⊢*ϕ*, “**c**(*σ*) satisfies *ϕ*,” if fact *ϕ* is true in cut **c** of run *σ*.

We assume that we are given a function *π* that assigns a truth value to each primitive proposition *p*. The truth of a primitive proposition *p* in **c**(*σ*) is determined by *π* and **c**. This defines **c**(*σ*)⊢*p*.
<span>  ***(Equivalent cuts)*** <span>Two cuts **c**(*σ*) and **c****′**(*σ*′) are equivalent with respect to *i* if:
**c**(*σ*)∼<sub>*i*</sub>**c****′**(*σ*′) ⇔ **c**(*σ*)\[*i*\]=**c****′**(*σ*′)\[*i*\]
.</span></span>

<span>  ***(*i* knows *ϕ*)*** <span>*K*<sub>*i*</sub>(*ϕ*) represents the statement “*ϕ* is true in all possible consistent global states that include *i*’s local state”.
**c**(*σ*)⊢*K*<sub>*i*</sub>(*ϕ*)⇔∀**c****′**(*σ*′)(**c****′**(*σ*′)∼<sub>*i*</sub>**c**(*σ*)  ⇒  **c****′**(*σ*′) ⊢ *ϕ*)
</span></span>

<span>  ***(*i* partially knows *ϕ*)*** <span>*P*<sub>*i*</sub>(*ϕ*) represents the statement “there is some consistent global state in this run that includes *i*’s local state, in which *ϕ* is true.”
**c**(*σ*)⊢*P*<sub>*i*</sub>(*ϕ*)⇔∃**c****′**(*σ*)(**c****′**(*σ*)∼<sub>*i*</sub>**c**(*σ*)  ∧  **c****′**(*σ*)⊢*ϕ*)
</span></span>

  ***(Majority concurrently knows)***

The next modal operator is written *M*<sup>*C*</sup> and stands for “majority concurrently knows.” The definition of *M*<sup>*C*</sup>(*ϕ*) is as follows.

*M*<sup>*C*</sup>(*ϕ*)=<sub>*d**e**f*</sub>⋀<sub>*i* ∈ *S*</sub>*K*<sub>*i*</sub>*P*<sub>*i*</sub>(*ϕ*),
 where *S* ⊆ *P* and |*S*|&gt;2*n*/3.

This is adapted from the “everyone concurrently knows” in CCK paper . In the presence of one-third of faulty nodes, the original operator “everyone concurrently knows” is sometimes not feasible. Our modal operator *M*<sup>*C*</sup>(*ϕ*) fits precisely the semantics for BFT systems, in which unreliable processes may exist.
<span>  ***(Concurrent common knowledge)*** <span>The last modal operator is concurrent common knowledge (CCK), denoted by *C*<sup>*C*</sup>. *C*<sup>*C*</sup>(*ϕ*) is defined as a fixed point of *M*<sup>*C*</sup>(*ϕ* ∧ *X*).</span></span>

CCK defines a state of process knowledge that implies that all processes are in that same state of knowledge, with respect to *ϕ*, along some cut of the run. In other words, we want a state of knowledge *X* satisfying: *X* = *M*<sup>*C*</sup>(*ϕ* ∧ *X*). *C*<sup>*C*</sup> will be defined semantically as the weakest such fixed point, namely as the greatest fixed-point of *M*<sup>*C*</sup>(*ϕ* ∧ *X*).It therefore satisfies:

*C*<sup>*C*</sup>(*ϕ*)⇔*M*<sup>*C*</sup>(*ϕ* ∧ *C*<sup>*C*</sup>(*ϕ*))

Thus, *P*<sub>*i*</sub>(*ϕ*) states that there is some cut in the same asynchronous run *σ* including *i*’s local state, such that *ϕ* is true in that cut.
Note that *ϕ* implies *P*<sub>*i*</sub>(*ϕ*). But it is not the case, in general, that *P*<sub>*i*</sub>(*ϕ*) implies *ϕ* or even that *M*<sup>*C*</sup>(*ϕ*) implies *ϕ*. The truth of *M*<sup>*C*</sup>(*ϕ*) is determined with respect to some cut **c**(*σ*). A process cannot distinguish which cut, of the perhaps many cuts that are in the run and consistent with its local state, satisfies *ϕ*; it can only know the existence of such a cut.
<span>  ***(Global fact)*** <span>Fact *ϕ* is valid in system *Σ*, denoted by *Σ* ⊢ *ϕ*, if *ϕ* is true in all cuts of all runs of *Σ*.
*Σ* ⊢ *ϕ* ⇔ (∀*σ* ∈ *Σ*)(∀**c**)(**c**(*a*)⊢*ϕ*)
</span></span>

Fact *ϕ* is valid, denoted ⊢*ϕ*, if *ϕ* is valid in all systems, i.e. (∀*Σ*)(*Σ* ⊢ *ϕ*).
<span>  ***(Local fact)*** <span>A fact *ϕ* is local to process *i* in system *Σ* if *Σ* ⊢ (*ϕ* ⇒ *K*<sub>*i*</sub>*ϕ*).</span></span>

Dominator (graph theory)
------------------------

In a graph *G* = (*V*, *E*, *r*) a dominator is the relation between two vertices. A vertex *v* is dominated by another vertex *w*, if every path in the graph from the root *r* to *v* have to go through *w*. Furthermore, the immediate dominator for a vertex *v* is the last of *v*’s dominators, which every path in the graph have to go through to reach *v*.

<span>  ***(Pseudo top)*** <span>A pseudo vertex, called top, is the parent of all top event blocks. Denoted by ⊤.</span></span>

<span>  ***(Pseudo bottom)*** <span>A pseudo vertex, called bottom, is the child of all leaf event blocks. Denoted by ⊥.</span></span> With the pseudo vertices, we have ⊥ happened-before all event blocks. Also all event blocks happened-before ⊤. That is, for all event *v*<sub>*i*</sub>, ⊥ → *v*<sub>*i*</sub> and *v*<sub>*i*</sub> → ⊤.

<span>  ***(Dom)*** <span>An event *v*<sub>*d*</sub> dominates an event *v*<sub>*x*</sub> if every path from ⊤ to *v*<sub>*x*</sub> must go through *v*<sub>*d*</sub>. Denoted by *v*<sub>*d*</sub> ≫ *v*<sub>*x*</sub>.</span></span>

<span>  ***(Strict dom)*** <span>An event *v*<sub>*d*</sub> strictly dominates an event *v*<sub>*x*</sub> if *v*<sub>*d*</sub> ≫ *v*<sub>*x*</sub> and *v*<sub>*d*</sub> does not equal *v*<sub>*x*</sub>. Denoted by *v*<sub>*d*</sub>≫<sup>*s*</sup>*v*<sub>*x*</sub>.</span></span>

<span>  ***(Domfront)*** <span>A vertex *v*<sub>*d*</sub> is said “domfront” a vertex *v*<sub>*x*</sub> if *v*<sub>*d*</sub> dominates an immediate predecessor of *v*<sub>*x*</sub>, but *v*<sub>*d*</sub> does not strictly dominate *v*<sub>*x*</sub>. Denoted by *v*<sub>*d*</sub>≫<sup>*f*</sup>*v*<sub>*x*</sub>.</span></span>

<span>  ***(Dominance frontier)*** <span>The dominance frontier of a vertex *v*<sub>*d*</sub> is the set of all nodes *v*<sub>*x*</sub> such that *v*<sub>*d*</sub>≫<sup>*f*</sup>*v*<sub>*x*</sub>. Denoted by *D**F*(*v*<sub>*d*</sub>).</span></span>

From the above definitions of domfront and dominance frontier, the following holds. If *v*<sub>*d*</sub>≫<sup>*f*</sup>*v*<sub>*x*</sub>, then *v*<sub>*x*</sub> ∈ *D**F*(*v*<sub>*d*</sub>).

OPERA chain (DAG)
-----------------

The core idea of the Lachesis protocol is to use a DAG-based structure, called the OPERA chain for our consensus algorithm. In the Lachesis protocol, a (participant) node is a server (machine) of the distributed system. Each node can create messages, send messages to, and receive messages from, other nodes. The communication between nodes is asynchronous.

Let *n* be the number of participant nodes. For consensus, the algorithm examines whether an event block is *dominated* by 2*n*/3 nodes, where *n* is the number of all nodes. The Happen-before relation of event blocks with 2*n*/3 nodes means that more than two-thirds of all nodes in the OPERA chain know the event block.

The OPERA chain (DAG) is the local view of the DAG held by each node, this local view is used to identify topological ordering, select Clotho, and create time consensus through Atropos selection. OPERA chain is a DAG graph *G* = (*V*, *E*) consisting of *V* vertices and *E* edges. Each vertex *v*<sub>*i*</sub> ∈ *V* is an event block. An edge (*v*<sub>*i*</sub>, *v*<sub>*j*</sub>)∈*E* refers to a hashing reference from *v*<sub>*i*</sub> to *v*<sub>*j*</sub>; that is, *v*<sub>*i*</sub> ↪ *v*<sub>*j*</sub>.

<span>  ***(Leaf)*** <span>The first created event block of a node is called a leaf event block.</span></span>

<span>  ***(Root)*** <span>The leaf event block of a node is a root. When an event block *v* can reach more than 2*n*/3 of the roots in the previous frames, *v* becomes a root.</span></span>

<span>  ***(Root set)*** <span>The set of all first event blocks (leaf events) of all nodes form the first root set *R*<sub>1</sub> (|*R*<sub>1</sub>| = *n*). The root set *R*<sub>*k*</sub> consists of all roots *r*<sub>*i*</sub> such that *r*<sub>*i*</sub> ∉ *R*<sub>*i*</sub>, ∀ *i* = 1..(*k*-1) and *r*<sub>*i*</sub> can reach more than 2n/3 other roots in the current frame, *i* = 1..(*k*-1).</span></span>

<span>  ***(Frame)*** <span>Frame *f*<sub>*i*</sub> is a natural number that separates Root sets. The root set at frame *f*<sub>*i*</sub> is denoted by *R*<sub>*i*</sub>.</span></span>

<span>  ***(Consistent chains)*** <span>OPERA chains *G*<sub>1</sub> and *G*<sub>2</sub> are consistent if for any event *v* contained in both chains, *G*<sub>1</sub>\[*v*\]=*G*<sub>2</sub>\[*v*\]. Denoted by *G*<sub>1</sub> ∼ *G*<sub>2</sub>.</span></span>

When two consistent chains contain the same event *v*, both chains contain the same set of ancestors for *v*, with the same reference and self-ref edges between those ancestors.

If two nodes have OPERA chains containing event *v*, then they have the same *k* hashes contained within *v*. A node will not accept an event during a sync unless that node already has *k* references for that event, so both OPERA chains must contain *k* references for *v*. The cryptographic hashes are assumed to be secure, therefore the references must be the same. By induction, all ancestors of *v* must be the same. Therefore, the two OPERA chains are consistent.
<span>  ***(Creator)*** <span>If a node *n*<sub>*x*</sub> creates an event block *v*, then the creator of *v*, denoted by *c**r*(*v*), is *n*<sub>*x*</sub>.</span></span>

<span>  ***(Consistent chain)*** <span>A global consistent chain *G*<sup>*C*</sup> is a chain if *G*<sup>*C*</sup> ∼ *G*<sub>*i*</sub> for all *G*<sub>*i*</sub>.</span></span>

We denote *G* ⊑ *G*′ to stand for *G* is a subgraph of *G*′. Some properties of *G*<sup>*C*</sup> are given as follows:

1.  ∀*G*<sub>*i*</sub> (*G*<sup>*C*</sup> ⊑ *G*<sub>*i*</sub>).

2.  ∀*v* ∈ *G*<sup>*C*</sup> ∀*G*<sub>*i*</sub> (*G*<sup>*C*</sup>\[*v*\]⊑*G*<sub>*i*</sub>\[*v*\]).

3.  (∀*v*<sub>*c*</sub> ∈ *G*<sup>*C*</sup>) (∀*v*<sub>*p*</sub> ∈ *G*<sub>*i*</sub>) ((*v*<sub>*p*</sub> → *v*<sub>*c*</sub>)⇒*v*<sub>*p*</sub> ∈ *G*<sup>*C*</sup>).

<span>  ***(Consistent root)*** <span>Two chains *G*<sub>1</sub> and *G*<sub>2</sub> are root consistent, if for every *v* contained in both chains, *v* is a root of *j*-th frame in *G*<sub>1</sub>, then *v* is a root of *j*-th frame in *G*<sub>2</sub>.</span></span>

By consistent chains, if *G*<sub>1</sub> ∼ *G*<sub>2</sub> and *v* belongs to both chains, then *G*<sub>1</sub>\[*v*\] = *G*<sub>2</sub>\[*v*\]. We can prove the proposition by induction. For *j* = 0, the first root set is the same in both *G*<sub>1</sub> and *G*<sub>2</sub>. Hence, it holds for *j* = 0. Suppose that the proposition holds for every *j* from 0 to *k*. We prove that it also holds for *j*= *k* + 1. Suppose that *v* is a root of frame *f*<sub>*k* + 1</sub> in *G*<sub>1</sub>. Then there exists a set *S* reaching 2/3 of members in *G*<sub>1</sub> of frame *f*<sub>*k*</sub> such that ∀*u* ∈ *S* (*u* → *v*). As *G*<sub>1</sub> ∼ *G*<sub>2</sub>, and *v* in *G*<sub>2</sub>, then ∀*u* ∈ *S* (*u* ∈ *G*<sub>2</sub>). Since the proposition holds for *j*=*k*, As *u* is a root of frame *f*<sub>*k*</sub> in *G*<sub>1</sub>, *u* is a root of frame *f*<sub>*k*</sub> in *G*<sub>2</sub>. Hence, the set *S* of 2/3 members *u* happens before *v* in *G*<sub>2</sub>. So *v* belongs to *f*<sub>*k* + 1</sub> in *G*<sub>2</sub>.

Thus, all nodes have the same consistent root sets, which are the root sets in *G*<sup>*C*</sup>. Frame numbers are consistent for all nodes.
<span>  ***(Flag table)*** <span>A flag table stores reachability from an event block to another root. The sum of all reachabilities, namely all values in flag table, indicates the number of reachabilities from an event block to other roots.</span></span>

<span>  ***(Consistent flag table)*** <span>For any top event *v* in both OPERA chains *G*<sub>1</sub> and *G*<sub>2</sub>, and *G*<sub>1</sub> ∼ *G*<sub>2</sub>, then the flag tables of *v* are consistent if they are the same in both chains.</span></span>

From the above, the root sets of *G*<sub>1</sub> and *G*<sub>2</sub> are consistent. If *v* contained in *G*<sub>1</sub>, and *v* is a root of *j*-th frame in *G*<sub>1</sub>, then *v* is a root of *j*-th frame in *G*<sub>*i*</sub>. Since *G*<sub>1</sub> ∼ *G*<sub>2</sub>, *G*<sub>1</sub>\[*v*\]=*G*<sub>2</sub>\[*v*\]. The reference event blocks of *v* are the same in both chains. Thus the flag tables of *v* of both chains are the same.
<span>  ***(Clotho)*** <span>A root *r*<sub>*k*</sub> in the frame *f*<sub>*a* + 3</sub> can nominate a root *r*<sub>*a*</sub> as Clotho if more than 2n/3 roots in the frame *f*<sub>*a* + 1</sub> dominate *r*<sub>*a*</sub> and *r*<sub>*k*</sub> dominates the roots in the frame *f*<sub>*a* + 1</sub>.</span></span>

Each node nominates a root into Clotho via the flag table. If all nodes have an OPERA chain with same shape, the values in flag table will be equal to each other in OPERA chain. Thus, all nodes nominate the same root into Clotho since the OPERA chain of all nodes has same shape.

<span>  ***(Atropos)*** <span>An Atropos is assigned consensus time through the Lachesis consensus algorithm and is utilized for determining the order between event blocks. Atropos blocks form a Main-chain, which allows time consensus ordering and responses to attacks.</span></span>

For any root set *R* in the frame *f*<sub>*i*</sub>, the time consensus algorithm checks whether more than 2n/3 roots in the frame *f*<sub>*i* − 1</sub> selects the same value. However, each node selects one of the values collected from the root set in the previous frame by the time consensus algorithm and Reselection process. Based on the Reselection process, the time consensus algorithm can reach agreement. However, there is a possibility that consensus time candidate does not reach agreement . To solve this problem, time consensus algorithm includes minimal selection frame per next *h* frame. In minimal value selection algorithm, each root selects minimum value among values collected from previous root set. Thus, the consensus time reaches consensus by time consensus algorithm.

<span>  ***(Main-chain (Blockchain))*** <span>For faster consensus, *Main-chain* is a special sub-graph of the OPERA chain (DAG).</span></span>

The Main chain — a core subgraph of OPERA chain, plays the important role of ordering the event blocks. The Main chain stores shortcuts to connect between the Atropos. After the topological ordering is computed over all event blocks through the Lachesis protocol, Atropos blocks are determined and form the Main chain. To improve path searching, we use a flag table — a local hash table structure as a cache that is used to quickly determine the closest root to a event block.

In the OPERA chain, an event block is called a *root* if the event block is linked to more than two-thirds of previous roots. A leaf vertex is also a root itself. With root event blocks, we can keep track of “vital” blocks that 2*n*/3 of the network agree on.

\[H\] <embed src="Mainchain.pdf" title="fig:" height="302" />

Figure \[fig:mainchain\] shows an example of the Main chain composed of Atropos event blocks. In particular, the Main chain consists of Atropos blocks that are derived from root blocks and so are agreed by 2*n*/3 of the network nodes. Thus, this guarantees that at least 2*n*/3 of nodes have come to consensus on this Main chain.

Each participant node has a copy of the Main chain and can search consensus position of its own event blocks. Each event block can compute its own consensus position by checking the nearest Atropos event block. Assigning and searching consensus position are introduced in the consensus time selection section.

The Main chain provides quick access to the previous transaction history to efficiently process new incoming event blocks. From the Main chain, information about unknown participants or attackers can be easily viewed. The Main chain can be used efficiently in transaction information management by providing quick access to new event blocks that have been agreed on by the majority of nodes. In short, the Main-chain gives the following advantages:

- All event blocks or nodes do not need to store all information. It is efficient for data management.

- Access to previous information is efficient and fast.

Based on these advantages, OPERA chain can respond strongly to efficient transaction treatment and attacks through its Main-chain.