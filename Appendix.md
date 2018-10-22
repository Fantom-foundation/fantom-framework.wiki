Appendix
========

Preliminaries
-------------

The history of a Lachesis protocol can be represented by a directed acyclic graph *G* = (*V*, *E*), where *V* is a set of vertices and *E* is a set of edges. Each vertex in a row (node) represents an event. Time flows left-to-right of the graph, so left vertices represent earlier events in history. A path *p* in *G* is a sequence of vertices (*v*<sub>1</sub>, *v*<sub>2</sub>, …, *v*<sub>*k*</sub>) by following the edges in *E*. Let *v*<sub>*c*</sub> be a vertex in *G*. A vertex *v*<sub>*p*</sub> is the *parent* of *v*<sub>*c*</sub> if there is an edge from *v*<sub>*p*</sub> to *v*<sub>*c*</sub>. A vertex *v*<sub>*a*</sub> is an *ancestor* of *v*<sub>*c*</sub> if there is a path from *v*<sub>*a*</sub> to *v*<sub>*c*</sub>.

Each machine that participates in the Lachesis protocol is called a node.

Let *n* denote the total number of nodes.

Each node can create event blocks, send (receive) messages to (from) other nodes.

An event block is a vertex of the OPERA chain.

Suppose a node *n*<sub>*i*</sub> creates an event *v*<sub>*c*</sub> after an event *v*<sub>*s*</sub> in *n*<sub>*i*</sub>. Each event block has exactly *k* references. One of the references is self-reference, and the other *k*-1 references point to the top events of *n*<sub>*i*</sub>’s *k*-1 peer nodes.

A node *n*<sub>*i*</sub> has *k* peer nodes.

An event *v* is a top event of a node *n*<sub>*i*</sub> if there is no other event in *n*<sub>*i*</sub> referencing *v*.

An event *v*<sub>*s*</sub> is called “self-ref" of event *v*<sub>*c*</sub>, if the self-ref hash of *v*<sub>*c*</sub> points to the event *v*<sub>*s*</sub>. Denoted by *v*<sub>*c*</sub>↪<sup>*s*</sup>*v*<sub>*s*</sub>.

An event *v*<sub>*r*</sub> is called “ref" of event *v*<sub>*c*</sub> if the reference hash of *v*<sub>*c*</sub> points to the event *v*<sub>*r*</sub>. Denoted by *v*<sub>*c*</sub>↪<sup>*r*</sup>*v*<sub>*r*</sub>.

For simplicity, we can use ↪ to denote a reference relationship (either ↪<sup>*r*</sup> or ↪<sup>*s*</sup>).

An event block *v*<sub>*a*</sub> is self-ancestor of an event block *v*<sub>*c*</sub> if there is a sequence of events such that *v*<sub>*c*</sub>↪<sup>*s*</sup>*v*<sub>1</sub>↪<sup>*s*</sup>…↪<sup>*s*</sup>*v*<sub>*m*</sub>↪<sup>*s*</sup>*v*<sub>*a*</sub>. Denoted by *v*<sub>*c*</sub>↪<sup>*s**a*</sup>*v*<sub>*a*</sub>.

An event block *v*<sub>*a*</sub> is an ancestor of an event block *v*<sub>*c*</sub> if there is a sequence of events such that *v*<sub>*c*</sub> ↪ *v*<sub>1</sub> ↪ … ↪ *v*<sub>*m*</sub> ↪ *v*<sub>*a*</sub>. Denoted by *v*<sub>*c*</sub>↪<sup>*a*</sup>*v*<sub>*a*</sub>.

For simplicity, we simply use *v*<sub>*c*</sub>↪<sup>*a*</sup>*v*<sub>*s*</sub> to refer both ancestor and self-ancestor relationship, unless we need to distinguish the two cases.

OPERA chain is a DAG graph *G* = (*V*, *E*) consisting of *V* vertices and *E* edges. Each vertex *v*<sub>*i*</sub> ∈ *V* is an event block. An edge (*v*<sub>*i*</sub>, *v*<sub>*j*</sub>)∈*E* refers to a hashing reference from *v*<sub>*i*</sub> to *v*<sub>*j*</sub>; that is, *v*<sub>*i*</sub> ↪ *v*<sub>*j*</sub>.

### Domination relation

Then we define the domination relation for event blocks. To begin with, we first introduce pseudo vertices, *top* and *bot*, of the DAG OPERA chain *G*.

A pseudo vertex, called top, is the parent of all top event blocks. Denoted by ⊤.

A pseudo vertex, called bottom, is the child of all leaf event blocks. Denoted by ⊥.

With the pseudo vertices, we have ⊥ happened before all event blocks. Also all event blocks happened before ⊤. That is, for all event *v*<sub>*i*</sub>, ⊥ → *v*<sub>*i*</sub> and *v*<sub>*i*</sub> → ⊤.

An event *v*<sub>*d*</sub> dominates an event *v*<sub>*x*</sub> if every path from ⊤ to *v*<sub>*x*</sub> must go through *v*<sub>*d*</sub>. Denoted by *v*<sub>*d*</sub> ≫ *v*<sub>*x*</sub>.

An event *v*<sub>*d*</sub> strictly dominates an event *v*<sub>*x*</sub> if *v*<sub>*d*</sub> ≫ *v*<sub>*x*</sub> and *v*<sub>*d*</sub> does not equal *v*<sub>*x*</sub>. Denoted by *v*<sub>*d*</sub>≫<sup>*s*</sup>*v*<sub>*x*</sub>.

A vertex *v*<sub>*d*</sub> is said “domfront” a vertex *v*<sub>*x*</sub> if *v*<sub>*d*</sub> dominates an immediate predecessor of *v*<sub>*x*</sub>, but *v*<sub>*d*</sub> does not strictly dominate *v*<sub>*x*</sub>. Denoted by *v*<sub>*d*</sub>≫<sup>*f*</sup>*v*<sub>*x*</sub>.

The dominance frontier of a vertex *v*<sub>*d*</sub> is the set of all nodes *v*<sub>*x*</sub> such that *v*<sub>*d*</sub>≫<sup>*f*</sup>*v*<sub>*x*</sub>. Denoted by *D**F*(*v*<sub>*d*</sub>).

From the above definitions of domfront and dominance frontier, the following holds. If *v*<sub>*d*</sub>≫<sup>*f*</sup>*v*<sub>*x*</sub>, then *v*<sub>*x*</sub> ∈ *D**F*(*v*<sub>*d*</sub>).

Here, we introduce a new idea that extends the concept domination.

For a vertex *v* in a DAG *G*, let *G*\[*v*\]=(*V*<sub>*v*</sub>, *E*<sub>*v*</sub>) denote an induced-subgraph of *G* such that *V*<sub>*v*</sub> consists of all ancestors of *v* including *v*, and *E*<sub>*v*</sub> is the induced edges of *V*<sub>*v*</sub> in *G*.

For a set *S* of vertices, an event *v*<sub>*d*</sub> $\\frac{2}{3}$-dominates *S* if there are more than 2/3 of vertices *v*<sub>*x*</sub> in *S* such that *v*<sub>*d*</sub> dominates *v*<sub>*x*</sub>. Recall that *R*<sub>1</sub> is the set of all leaf vertices in *G*. The $\\frac{2}{3}$-dom set *D*<sub>0</sub> is the same as the set *R*<sub>1</sub>.The $\\frac{2}{3}$-dom set *D*<sub>*i*</sub> is defined as follows:

A vertex *v*<sub>*d*</sub> belongs to a $\\frac{2}{3}$-dom set within the graph *G*\[*v*<sub>*d*</sub>\], if *v*<sub>*d*</sub> $\\frac{2}{3}$-dominates *R*<sub>1</sub>. The $\\frac{2}{3}$-dom set *D*<sub>*k*</sub> consists of all roots *d*<sub>*i*</sub> such that *d*<sub>*i*</sub> ∉ *D*<sub>*i*</sub>, ∀ *i* = 1..(*k*-1), and *d*<sub>*i*</sub> $\\frac{2}{3}$-dominates *D*<sub>*i* − 1</sub>.

The $\\frac{2}{3}$-dom set *D*<sub>*i*</sub> is the same with the root set *R*<sub>*i*</sub>, for all nodes.

Proof of Lachesis Consensus Algorithm
-------------------------------------

This section presents a proof of liveness and safety of our Lachesis protocols. We aim to show that our consensus is Byzantine fault tolerant with a presumption that more than two-thirds of participants are reliable nodes. We first provide some definitions, lemmas and theorems. Then we validate the Byzantine fault tolerance.

### Proof of Byzantine Fault Tolerance for Lachesis Consensus Algorithm

An event block *v*<sub>*x*</sub> is said Happened-Immediate-Before an event block *v*<sub>*y*</sub> if *v*<sub>*x*</sub> is a (self-) ref of *v*<sub>*y*</sub>. Denoted by *v*<sub>*x*</sub> ↦ *v*<sub>*y*</sub>.

An event block *v*<sub>*x*</sub> is said Happened-Before an event block *v*<sub>*y*</sub> if *v*<sub>*x*</sub> is a (self-) ancestor of *v*<sub>*y*</sub>. Denoted by *v*<sub>*x*</sub> → *v*<sub>*y*</sub>.

The happens-before relation is the transitive closure of happens-immediately-before. Thus, an event *v*<sub>*x*</sub> happened before an event *v*<sub>*y*</sub> if one of the followings happens: (a) *v*<sub>*y*</sub>↪<sup>*s*</sup>*v*<sub>*x*</sub>, (b) *v*<sub>*y*</sub>↪<sup>*r*</sup>*v*<sub>*x*</sub>, or (c) *v*<sub>*y*</sub>↪<sup>*a*</sup>*v*<sub>*x*</sub>. We come up with the following proposition:

*v*<sub>*x*</sub> ↦ *v*<sub>*y*</sub> iff *v*<sub>*y*</sub> ↪ *v*<sub>*x*</sub> iff edge (*v*<sub>*y*</sub>, *v*<sub>*x*</sub>) ∈*E* of OPERA chain.

*v*<sub>*x*</sub> → *v*<sub>*y*</sub> iff *v*<sub>*y*</sub>↪<sup>*a*</sup>*v*<sub>*x*</sub>.

Two event blocks *v*<sub>*x*</sub> and *v*<sub>*y*</sub> are said concurrent if neither of them happened before the other. Denoted by *v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub>.

Given two vertices *v*<sub>*x*</sub> and *v*<sub>*y*</sub> both contained in two OPERA chains *G*<sub>1</sub> and *G*<sub>2</sub> on two nodes. We have the following: (1) *v*<sub>*x*</sub> → *v*<sub>*y*</sub> in *G*<sub>1</sub> iff *v*<sub>*x*</sub> → *v*<sub>*y*</sub> in *G*<sub>2</sub>; (2) *v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub> in *G*<sub>1</sub> iff *v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub> in *G*<sub>2</sub>.

Below is some main definitions in Lachesis protocol.

The first created event block of a node is called a leaf event block.

\[def:root\] The leaf event block of a node is a root. When an event block *v* can reach more than 2*n*/3 of the roots in the previous frames, *v* becomes a root.

The set of all first event blocks (leaf events) of all nodes form the first root set *R*<sub>1</sub> (|*R*<sub>1</sub>| = *n*). The root set *R*<sub>*k*</sub> consists of all roots *r*<sub>*i*</sub> such that *r*<sub>*i*</sub> ∉ *R*<sub>*i*</sub>, ∀ *i* = 1..(*k*-1) and *r*<sub>*i*</sub> can reach more than 2n/3 other roots in the current frame, *i* = 1..(*k*-1).

Frame *f*<sub>*i*</sub> is a natural number that separates Root sets.

The root set at frame *f*<sub>*i*</sub> is denoted by *R*<sub>*i*</sub>.

\[dfn:conchains\] OPERA chains *G*<sub>1</sub> and *G*<sub>2</sub> are consistent iff for any event *v* contained in both chains, *G*<sub>1</sub>\[*v*\]=*G*<sub>2</sub>\[*v*\]. Denoted by *G*<sub>1</sub> ∼ *G*<sub>2</sub>.

When two consistent chains contain the same event *v*, both chains contain the same set of ancestors for *v*, with the same reference and self-ref edges between those ancestors:

\[thm:conchains\] All nodes have consistent OPERA chains.

If two nodes have OPERA chains containing event *v*, then they have the same *k* hashes contained within *v*. A node will not accept an event during a sync unless that node already has *k* references for that event, so both OPERA chains must contain *k* references for *v*. The cryptographic hashes are assumed to be secure, therefore the references must be the same. By induction, all ancestors of *v* must be the same. Therefore, the two OPERA chains are consistent.

If a node *n*<sub>*x*</sub> creates an event block *v*, then the creator of *v*, denoted by *c**r*(*v*), is *n*<sub>*x*</sub>.

The pair of events (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>) is a fork if *v*<sub>*x*</sub> and *v*<sub>*y*</sub> have the same creator, but neither is a self-ancestor of the other. Denoted by *v*<sub>*x*</sub> ⋔ *v*<sub>*y*</sub>.

For example, let *v*<sub>*z*</sub> be an event in node *n*<sub>1</sub> and two child events *v*<sub>*x*</sub> and *v*<sub>*y*</sub> of *v*<sub>*z*</sub>. if *v*<sub>*x*</sub>↪<sup>*s*</sup>*v*<sub>*z*</sub>, *v*<sub>*y*</sub>↪<sup>*s*</sup>*v*<sub>*z*</sub>, $v\_x \\not {\\hookrightarrow^{s}}v\_y$, $v\_y \\not {\\hookrightarrow^{s}}v\_z$, then (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>) is a fork. The fork relation is symmetric; that is *v*<sub>*x*</sub> ⋔ *v*<sub>*y*</sub> iff *v*<sub>*y*</sub> ⋔ *v*<sub>*x*</sub>.

*v*<sub>*x*</sub> ⋔ *v*<sub>*y*</sub> iff *c**r*(*v*<sub>*x*</sub>)=*c**r*(*v*<sub>*y*</sub>) and *v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub>.

By definition, (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>) is a fork if *c**r*(*v*<sub>*x*</sub>)=*c**r*(*v*<sub>*y*</sub>), $v\_x \\not {\\hookrightarrow^{a}}v\_y$ and $v\_y \\not {\\hookrightarrow^{a}}v\_x$. Using Happened-Before, the second part means $v\_x \\not \\rightarrow v\_y$ and $v\_y \\not \\rightarrow v\_x$. By definition of concurrent, we get *v*<sub>*x*</sub> ∥ *v*<sub>*y*</sub>.

(fork detection). If there is a fork *v*<sub>*x*</sub> ⋔ *v*<sub>*y*</sub>, then *v*<sub>*x*</sub> and *v*<sub>*y*</sub> cannot both be roots on honest nodes.

Here, we show a proof by contradiction. Any honest node cannot accept a fork so *v*<sub>*x*</sub> and *v*<sub>*y*</sub> cannot be roots on the same honest node. Now we prove a more general case. Suppose that both *v*<sub>*x*</sub> is a root of *n*<sub>*x*</sub> and *v*<sub>*y*</sub> is root of *n*<sub>*y*</sub>, where *n*<sub>*x*</sub> and *n*<sub>*y*</sub> are honest nodes. Since *v*<sub>*x*</sub> is a root, it reached events created by more than 2/3 of member nodes. Similary, *v*<sub>*y*</sub> is a root, it reached events created by more than 2/3 of member nodes. Thus, there must be an overlap of more than *n*/3 members of those events in both sets. Since we assume less than *n*/3 members are not honest, so there must be at least one honest member in the overlap set. Let *n*<sub>*m*</sub> be such an honest member. Because *n*<sub>*m*</sub> is honest, *n*<sub>*m*</sub> does not allow the fork. This contradicts the assumption. Thus, the lemma is proved.

Each node *n*<sub>*i*</sub> has an OPERA chain *G*<sub>*i*</sub>. We define a consistent chain from a sequence of OPERA chain *G*<sub>*i*</sub>.

A global consistent chain *G*<sup>*C*</sup> is a chain if *G*<sup>*C*</sup> ∼ *G*<sub>*i*</sub> for all *G*<sub>*i*</sub>.

We denote *G* ⊑ *G*′ to stand for *G* is a subgraph of *G*′.

∀*G*<sub>*i*</sub> (*G*<sup>*C*</sup> ⊑ *G*<sub>*i*</sub>).

∀*v* ∈ *G*<sup>*C*</sup> ∀*G*<sub>*i*</sub> (*G*<sup>*C*</sup>\[*v*\]⊑*G*<sub>*i*</sub>\[*v*\]).

(∀*v*<sub>*c*</sub> ∈ *G*<sup>*C*</sup>) (∀*v*<sub>*p*</sub> ∈ *G*<sub>*i*</sub>) ((*v*<sub>*p*</sub> → *v*<sub>*c*</sub>)⇒*v*<sub>*p*</sub> ∈ *G*<sup>*C*</sup>).

Now we state the following important propositions.

Two chains *G*<sub>1</sub> and *G*<sub>2</sub> are root consistent, if for every *v* contained in both chains, and *v* is a root of *j*-th frame in *G*<sub>1</sub>, then *v* is a root of *j*-th frame in *G*<sub>2</sub>.

If *G*<sub>1</sub> ∼ *G*<sub>2</sub>, then *G*<sub>1</sub> and *G*<sub>2</sub> are root consistent.

By consistent chains, if *G*<sub>1</sub> ∼ *G*<sub>2</sub> and *v* belongs to both chains, then *G*<sub>1</sub>\[*v*\] = *G*<sub>2</sub>\[*v*\]. We can prove the proposition by induction. For *j* = 0, the first root set is the same in both *G*<sub>1</sub> and *G*<sub>2</sub>. Hence, it holds for *j* = 0. Suppose that the proposition holds for every *j* from 0 to *k*. We prove that it also holds for *j*= *k* + 1. Suppose that *v* is a root of frame *f*<sub>*k* + 1</sub> in *G*<sub>1</sub>. Then there exists a set *S* reaching 2/3 of members in *G*<sub>1</sub> of frame *f*<sub>*k*</sub> such that ∀*u* ∈ *S* (*u* → *v*). As *G*<sub>1</sub> ∼ *G*<sub>2</sub>, and *v* in *G*<sub>2</sub>, then ∀*u* ∈ *S* (*u* ∈ *G*<sub>2</sub>). Since the proposition holds for *j*=*k*, As *u* is a root of frame *f*<sub>*k*</sub> in *G*<sub>1</sub>, *u* is a root of frame *f*<sub>*k*</sub> in *G*<sub>2</sub>. Hence, the set *S* of 2/3 members *u* happens before *v* in *G*<sub>2</sub>. So *v* belongs to *f*<sub>*k* + 1</sub> in *G*<sub>2</sub>. The proposition is proved.

From the above proposition, one can deduce the following:

*G*<sup>*C*</sup> is root consistent with *G*<sub>*i*</sub> for all nodes.

Thus, all nodes have the same consistent root sets, which are the root sets in *G*<sup>*C*</sup>. Frame numbers are consistent for all nodes.

For any top event *v* in both OPERA chains *G*<sub>1</sub> and *G*<sub>2</sub>, and *G*<sub>1</sub> ∼ *G*<sub>2</sub>, then the flag tables of *v* are consistent iff they are the same in both chains.

From the above lemmas, the root sets of *G*<sub>1</sub> and *G*<sub>2</sub> are consistent. If *v* contained in *G*<sub>1</sub>, and *v* is a root of *j*-th frame in *G*<sup>1</sup>, then *v* is a root of *j*-th frame in *G*<sub>*i*</sub>. Since *G*<sub>1</sub> ∼ *G*<sub>2</sub>, *G*<sub>1</sub>\[*v*\]=*G*<sub>2</sub>\[*v*\]. The reference event blocks of *v* are the same in both chains. Thus the flag tables of *v* of both chains are the same.

Thus, all nodes have consistent flag tables.

A root *r*<sub>*k*</sub> in the frame *f*<sub>*a* + 3</sub> can nominate a root *r*<sub>*a*</sub> as Clotho if more than 2n/3 roots in the frame *f*<sub>*a* + 1</sub> Happened-Before *r*<sub>*a*</sub> and *r*<sub>*k*</sub> Happened-Before the roots in the frame *f*<sub>*a* + 1</sub>.

\[lem:root\] For any root set *R*, all nodes nominate same root into Clotho.

Based on Theorem \[thm:same\], each node nominates a root into Clotho via the flag table. If all nodes have an OPERA chain with same shape, the values in flag table should be equal to each other in OPERA chain. Thus, all nodes nominate the same root into Clotho since the OPERA chain of all nodes has same shape.

\[lem:resel\] In the Reselection algorithm, for any Clotho, a root in OPERA chain selects the same consensus time candidate.

Based on Theorem \[thm:same\], if all nodes have an OPERA chain with the same partial shape, a root in OPERA chain selects the same consensus time candidate by the Reselection algorithm.

\[lem:fork\] If the pair of event blocks (x,y) is fork and a root has Happened-before the fork, this fork is detected in the Clotho selection process.

We show a proof by contradiction. Assume that no node can detect the fork in the Clotho selection process.

Assume that there is a root *r*<sub>*i*</sub> that becomes Clotho in *f*<sub>*i*</sub>, which was selected as Clotho by n/3 of the roots in *f*<sub>*i* + 1</sub>. More than 2n/3 roots in *f*<sub>*i* + 1</sub> should have happened-before by a root in *f*<sub>*i* + 2</sub>. If a pair (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>) is fork, There are two cases: (1) assume that *r*<sub>*i*</sub> is one of *v*<sub>*x*</sub> and *v*<sub>*y*</sub>, (2) assume that *r*<sub>*i*</sub> can reach both *v*<sub>*x*</sub> and *v*<sub>*y*</sub>.

Our proof for both two cases is as follows.

Let *k* denote that the number of roots in *f*<sub>*i* + 1</sub> that can reach *r*<sub>*i*</sub> in *f*<sub>*i*</sub> (∴ n/3 &lt; *k*).

In order to select root in *f*<sub>*i* + 2</sub>, the root in *f*<sub>*i* + 2</sub> should reach more than 2n/3 of roots in *f*<sub>*i* + 1</sub> by Definition \[def:root\]. At the moment, assume that *l* is the number of roots in *f*<sub>*i* + 1</sub> that can be reached by the root in *f*<sub>*i* + 2</sub> (∴ 2n/3 &lt; *l*).

At this time, n &lt; k + l (∵ n/3 + 2n/3 &lt; *k* + *l*), there are (n - *k* + *l*) roots in frame *f*<sub>*i* + 1</sub> that should reach *r*<sub>*i*</sub> in *f*<sub>*i*</sub> and all roots in *f*<sub>*i* + 2</sub> should reach at least n – *k* + *l* of roots in *f*<sub>*i* + 1</sub>. It means that all roots in *f*<sub>*i* + 2</sub> know the existence of *r*<sub>*i*</sub>. Therefore, the node that generated all the roots of *f*<sub>*i* + 2</sub> detect the fork in the Clotho selection of *r*<sub>*i*</sub>, which contradicts the assumption.

It can be covered two cases. If *r*<sub>*i*</sub> is part of the fork, we can detect in *f*<sub>*i* + 2</sub>. If there is fork (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>) that can be reached by *r*<sub>*i*</sub>, it also can be detected in *f*<sub>*i* + 2</sub> since we can detect the fork in the Clotho selection of *r*<sub>*i*</sub> and it indicates that all event blocks that can be reached by *r*<sub>*i*</sub> are detected by the roots in *f*<sub>*i* + 2</sub>.

For a root *v* happened-before a fork in OPERA chain, *v* must see the fork before becoming Clotho.

Suppose that a node creates two event blocks (*v*<sub>*x*</sub>, *v*<sub>*y*</sub>), which forms a fork. To create two Clothos that can reach both events, the event blocks should reach by more than 2n/3 nodes. Therefore, the OPERA chain can structurally detect the fork before roots become Clotho.

\[thm:same\] All nodes grows up into same consistent OPERA chain *G*<sup>*C*</sup>, which contains no fork.

Suppose that there are two event blocks *v*<sub>*x*</sub> and *v*<sub>*y*</sub> contained in both *G*<sub>1</sub> and *G*<sub>2</sub>, and their path between *v*<sub>*x*</sub> and *v*<sub>*y*</sub> in *G*<sub>1</sub> is not equal to that in *G*<sub>2</sub>. We can consider that the path difference between the nodes is a kind of fork attack. Based on Lemma \[lem:fork\], if an attacker forks an event block, each chain of *G*<sub>*i*</sub> and *G*<sub>2</sub> can detect and remove the fork before the Clotho is generated. Thus, any two nodes have consistent OPERA chain.

If the consensus time of Clotho is validated, the Clotho become an Atropos.

\[thm:ct\] Lachesis consensus algorithm guarantees to reach agreement for the consensus time.

For any root set *R* in the frame *f*<sub>*i*</sub>, time consensus algorithm checks whether more than 2n/3 roots in the frame *f*<sub>*i* − 1</sub> selects the same value. However, each node selects one of the values collected from the root set in the previous frame by the time consensus algorithm and Reselection process. Based on the Reselection process, the time consensus algorithm can reach agreement. However, there is a possibility that consensus time candidate does not reach agreement . To solve this problem, time consensus algorithm includes minimal selection frame per next *h* frame. In minimal value selection algorithm, each root selects minimum value among values collected from previous root set. Thus, the consensus time reaches consensus by time consensus algorithm.

\[thm:bft\] If the number of reliable nodes is more than 2*n*/3, event blocks created by reliable nodes must be assigned to consensus order.

In OPERA chain, since reliable nodes try to create event blocks by communicating with every other nodes continuously, reliable nodes will share the event block *x* with each other. If a root *y* in the frame *f*<sub>*i*</sub> Happened-Before event block *x* and more than n/3 roots in the frame *f*<sub>*i* + 1</sub> Happened-Before the root *y*, the root *y* will be nominated as Clotho and Atropos. Thus, event block *x* and root *y* will be assigned consensus time *t*.

For an event block, assigning consensus time means that the validated event block is shared by more than 2n/3 nodes. Therefore, malicious node cannot try to attack after the event blocks are assigned consensus time. When the event block *x* has consensus time *t*, it cannot occur to discover new event blocks with earlier consensus time than *t*. There are two conditions to be assigned consensus time earlier than *t* for new event blocks. First, a root *r* in the frame *f*<sub>*i*</sub> should be able to share new event blocks. Second, the more than 2n/3 roots in the frame *f*<sub>*i* + 1</sub> should be able to share *r*. Even if the first condition is satisfied by malicious nodes (e.g., parasite chain), the second condition cannot be satisfied since at least 2n/3 roots in the frame *f*<sub>*i* + 1</sub> are already created and cannot be changed. Therefore, after an event block is validated, new event blocks should not be participate earlier consensus time to OPERA chain.

Semantics of Lachesis protocol
------------------------------

This section gives the formal semantics of Lachesis consensus protocol. We use CCK model of an asynchronous system as the base of the semantics of our Lachesis protocol. Events are ordered based on Lamport’s happens-before relation. In particular, we use Lamport’s theory to describe global states of an asynchronous system.

We present notations and concepts, which are important for Lachesis protocol. In several places, we adapt the notations and concepts of CCK paper to suit our Lachesis protocol.

An asynchronous system consists of the following:

A process *p*<sub>*i*</sub> represents a machine or a node. The process identifier of *p*<sub>*i*</sub> is *i*. A set *P* = {1,...,*n*} denotes the set of process identifiers.

A process *i* can send messages to process *j* if there is a channel (*i*,*j*). Let *C* ⊆ {(*i*,*j*) s.t. *i*, *j* ∈ *P*} denote the set of channels.

A local state of a process *i* is denoted by *s*<sub>*j*</sub><sup>*i*</sup>.

A local state consists of a sequence of event blocks *s*<sub>*j*</sub><sup>*i*</sup> = *v*<sub>0</sub><sup>*i*</sup>, *v*<sub>1</sub><sup>*i*</sup>, …, *v*<sub>*j*</sub><sup>*i*</sup>.

In a DAG-based protocol, each *v*<sub>*j*</sub><sup>*i*</sup> event block is valid only the reference blocks exist exist before it. From a local state *s*<sub>*j*</sub><sup>*i*</sup>, one can reconstruct a unique DAG. That is, the mapping from a local state *s*<sub>*j*</sub><sup>*i*</sup> into a DAG is *injective* or one-to-one. Thus, for Lachesis, we can simply denote the *j*-th local state of a process *i* by the OPERA chain *g*<sub>*j*</sub><sup>*i*</sup> (often we simply use *G*<sub>*i*</sub> to denote the current local state of a process *i*).

An action is a function from one local state to another local state.

Generally speaking, an action can be either: a *s**e**n**d*(*m*) action where *m* is a message, a *r**e**c**e**i**v**e*(*m*) action, and an internal action. A message *m* is a triple ⟨*i*, *j*, *B*⟩ where *i* ∈ *P* is the sender of the message, *j* ∈ *P* is the message recipient, and *B* is the body of the message. Let *M* denote the set of messages. In Lachesis protocol, *B* consists of the content of an event block *v*. Semantics-wise, in Lachesis, there are two actions that can change a process’s local state: creating a new event and receiving an event from another process.

An event is a tuple ⟨*s*, *α*, *s*′⟩ consisting of a state, an action, and a state.

Sometimes, the event can be represented by the end state *s*′. The *j*-th event in history *h*<sub>*i*</sub> of process *i* is ⟨*s*<sub>*j* − 1</sub><sup>*i*</sup>, *α*, *s*<sub>*j*</sub><sup>*i*</sup>⟩, denoted by *v*<sub>*j*</sub><sup>*i*</sup>.

A local history *h*<sub>*i*</sub> of process *i* is a (possibly infinite) sequence of alternating local states — beginning with a distinguished initial state. A set *H*<sub>*i*</sub> of possible local histories for each process *i* in *P*.

The state of a process can be obtained from its initial state and the sequence of actions or events that have occurred up to the current state. In Lachesis protocol, we use append-only sematics. The local history may be equivalently described as either of the following:
*h*<sub>*i*</sub> = *s*<sub>0</sub><sup>*i*</sup>, *α*<sub>1</sub><sup>*i*</sup>, *α*<sub>2</sub><sup>*i*</sup>, *α*<sub>3</sub><sup>*i*</sup>…
*h*<sub>*i*</sub> = *s*<sub>0</sub><sup>*i*</sup>, *v*<sub>1</sub><sup>*i*</sup>, *v*<sub>2</sub><sup>*i*</sup>, *v*<sub>3</sub><sup>*i*</sup>…
*h*<sub>*i*</sub> = *s*<sub>0</sub><sup>*i*</sup>, *s*<sub>1</sub><sup>*i*</sup>, *s*<sub>2</sub><sup>*i*</sup>, *s*<sub>3</sub><sup>*i*</sup>, …

In Lachesis, a local history is equivalently expressed as:
*h*<sub>*i*</sub> = *g*<sub>0</sub><sup>*i*</sup>, *g*<sub>1</sub><sup>*i*</sup>, *g*<sub>2</sub><sup>*i*</sup>, *g*<sub>3</sub><sup>*i*</sup>, …
 where *g*<sub>*j*</sub><sup>*i*</sup> is the *j*-th local OPERA chain (local state) of the process *i*.

Each asynchronous run is a vector of local histories. Denoted by *σ* = ⟨*h*<sub>1</sub>, *h*<sub>2</sub>, *h*<sub>3</sub>, ...*h*<sub>*N*</sub>⟩.

Let *Σ* denote the set of asynchronous runs.

We can now use Lamport’s theory to talk about global states of an asynchronous system. A global state of run *σ* is an *n*-vector of prefixes of local histories of *σ*, one prefix per process. The happens-before relation can be used to define a consistent global state, often termed a consistent cut, as follows.

A consistent cut of a run *σ* is any global state such that if *v*<sub>*x*</sub><sup>*i*</sup> → *v*<sub>*y*</sub><sup>*j*</sup> and *v*<sub>*y*</sub><sup>*j*</sup> is in the global state, then *v*<sub>*x*</sub><sup>*i*</sup> is also in the global state. Denoted by **c**(*σ*).

By Theorem \[thm:conchains\], all nodes have consistent local OPERA chains. The concept of consistent cut formalizes such a global state of a run. A consistent cut consists of all consistent OPERA chains. A received event block exists in the global state implies the existence of the original event block. Note that a consistent cut is simply a vector of local states; we will use the notation **c**(*σ*)\[*i*\] to indicate the local state of *i* in cut **c** of run *σ*.

The formal semantics of an asynchronous system is given via the satisfaction relation ⊢. Intuitively **c**(*σ*)⊢*ϕ*, “**c**(*σ*) satisfies *ϕ*,” if fact *ϕ* is true in cut **c** of run *σ*. We assume that we are given a function *π* that assigns a truth value to each primitive proposition *p*. The truth of a primitive proposition *p* in **c**(*σ*) is determined by *π* and **c**. This defines **c**(*σ*)⊢*p*.

Two cuts **c**(*σ*) and **c****′**(*σ*′) are equivalent with respect to *i* if:
**c**(*σ*)∼<sub>*i*</sub>**c****′**(*σ*′) ⇔ **c**(*σ*)\[*i*\]=**c****′**(*σ*′)\[*i*\]

We introduce two families of modal operators, denoted by *K*<sub>*i*</sub> and *P*<sub>*i*</sub>, respectively. Each family indexed by process identifiers. Given a fact *ϕ*, the modal operators are defined as follows:

*K*<sub>*i*</sub>(*ϕ*) represents the statement “*ϕ* is true in all possible consistent global states that include *i*’s local state”.
**c**(*σ*)⊢*K*<sub>*i*</sub>(*ϕ*)⇔∀**c****′**(*σ*′)(**c****′**(*σ*′)∼<sub>*i*</sub>**c**(*σ*)  ⇒  **c****′**(*σ*′) ⊢ *ϕ*)

*P*<sub>*i*</sub>(*ϕ*) represents the statement “there is some consistent global state in this run that includes *i*’s local state, in which *ϕ* is true.”
**c**(*σ*)⊢*P*<sub>*i*</sub>(*ϕ*)⇔∃**c****′**(*σ*)(**c****′**(*σ*)∼<sub>*i*</sub>**c**(*σ*)  ∧  **c****′**(*σ*)⊢*ϕ*)

The next modal operator is written *M*<sup>*C*</sup> and stands for “majority concurrently knows.” This is adapted from the “everyone concurrently knows” in CCK paper . The definition of *M*<sup>*C*</sup>(*ϕ*) is as follows.

*M*<sup>*C*</sup>(*ϕ*)=<sub>*d**e**f*</sub>⋀<sub>*i* ∈ *S*</sub>*K*<sub>*i*</sub>*P*<sub>*i*</sub>(*ϕ*),
 where *S* ⊆ *P* and |*S*|&gt;2*n*/3.

In the presence of one-third of faulty nodes, the original operator “everyone concurrently knows” is sometimes not feasible. Our modal operator *M*<sup>*C*</sup>(*ϕ*) fits precisely the semantics for BFT systems, in which unreliable processes may exist.

The last modal operator is concurrent common knowledge (CCK), denoted by *C*<sup>*C*</sup>.

*C*<sup>*C*</sup>(*ϕ*) is defined as a fixed point of *M*<sup>*C*</sup>(*ϕ* ∧ *X*)

CCK defines a state of process knowledge that implies that all processes are in that same state of knowledge, with respect to *ϕ*, along some cut of the run. In other words, we want a state of knowledge *X* satisfying: *X* = *M*<sup>*C*</sup>(*ϕ* ∧ *X*). *C*<sup>*C*</sup> will be defined semantically as the weakest such fixed point, namely as the greatest fixed-point of *M*<sup>*C*</sup>(*ϕ* ∧ *X*). It therefore satisfies:
*C*<sup>*C*</sup>(*ϕ*)⇔*M*<sup>*C*</sup>(*ϕ* ∧ *C*<sup>*C*</sup>(*ϕ*))

Thus, *P*<sub>*i*</sub>(*ϕ*) states that there is some cut in the same asynchronous run *σ* including *i*’s local state, such that *ϕ* is true in that cut.

Note that *ϕ* implies *P*<sub>*i*</sub>(*ϕ*). But it is not the case, in general, that *P*<sub>*i*</sub>(*ϕ*) implies *ϕ* or even that *M*<sup>*C*</sup>(*ϕ*) implies *ϕ*. The truth of *M*<sup>*C*</sup>(*ϕ*) is determined with respect to some cut **c**(*σ*). A process cannot distinguish which cut, of the perhaps many cuts that are in the run and consistent with its local state, satisfies *ϕ*; it can only know the existence of such a cut.

Fact *ϕ* is valid in system *Σ*, denoted by *Σ* ⊢ *ϕ*, if *ϕ* is true in all cuts of all runs of *Σ*.
*Σ* ⊢ *ϕ* ⇔ (∀*σ* ∈ *Σ*)(∀**c**)(**c**(*a*)⊢*ϕ*)

Fact *ϕ* is valid, denoted ⊢*ϕ*, if *ϕ* is valid in all systems, i.e. (∀*Σ*)(*Σ* ⊢ *ϕ*).

A fact *ϕ* is local to process *i* in system *Σ* if *Σ* ⊢ (*ϕ* ⇒ *K*<sub>*i*</sub>*ϕ*)

If *ϕ* is local to process *i* in system *Σ*, then *Σ* ⊢ (*P*<sub>*i*</sub>(*ϕ*)⇒*ϕ*).

If fact *ϕ* is local to 2/3 of the processes in a system *Σ*, then *Σ* ⊢ (*M*<sup>*C*</sup>(*ϕ*)⇒*ϕ*) and furthermore *Σ* ⊢ (*C*<sup>*C*</sup>(*ϕ*)⇒*ϕ*).

A fact *ϕ* is attained in run *σ* if ∃**c**(*σ*)(**c**(*σ*)⊢*ϕ*).

Often, we refer to “knowing” a fact *ϕ* in a state rather than in a consistent cut, since knowledge is dependent only on the local state of a process. Formally, *i* knows *ϕ* in state *s* is shorthand for
∀**c**(*σ*)(**c**(*σ*)\[*i*\]=*s* ⇒ **c**(*σ*)⊢*ϕ*)

For example, if a process in Lachesis protocol knows a fork exists (i.e., *ϕ* is the exsistenc of fork) in its local state *s* (i.e., *g*<sub>*j*</sub><sup>*i*</sup>), then a consistent cut contains the state *s* will know the existence of that fork.

Process *i* learns *ϕ* in state *s*<sub>*j*</sub><sup>*i*</sup> of run *σ* if *i* knows *ϕ* in *s*<sub>*j*</sub><sup>*i*</sup> and, for all previous states *s*<sub>*k*</sub><sup>*i*</sup> in run *σ*, *k* &lt; *j*, *i* does not know *ϕ*.

The following theorem says that if *C*<sub>*C*</sub>(*ϕ* is attained in a run then all processes *i* learn *P*<sub>*i*</sub>*C*<sup>*C*</sup>(*ϕ*) along a single consistent cut.

If *C*<sup>*C*</sup>(*ϕ*) is attained in a run *σ*, then the set of states in which all processes learn *P*<sub>*i*</sub>*C*<sup>*C*</sup>(*ϕ*) forms a consistent cut in *σ*.

We have presented a formal semantics of Lachesis protocol based on the concepts and notations of concurrent common knowledge . For a proof of the above theorems and lemmas in this Section, we can use similar proofs as described in the original CCK paper.

With the formal semantics of Lachesis, the theorems and lemmas described in Section \[se:proof\] can be expressed in term of CCK. For example, one can study a fact *ϕ* (or some primitive proposition *p*) in the following forms: ‘is there any existence of fork?’. One can make Lachesis-specific questions like ’is event block *v* a root?’, ’is *v* a clotho?’, or ’is *v* a atropos?’. This is a remarkable result, since we are the first that define such a formal semantics for DAG-based protocol.