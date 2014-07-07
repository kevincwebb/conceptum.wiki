# Stage 1 of CI Development

Before a concept inventory can be made, we need to develop a model that organizes concepts, topics, and modules into a hierarchy that highlight similarities and incorporate possible learning dependencies. 

This document represents an initial process that we will use in Conceptum. It ensures that all researchers contribute ideas, and strives to be democratic throughout (with possible administrative override).

### A Single Tree

The idea behind Stage 1 is to collaboratively construct a "master tree" that represents the concept inventory. Each level of the tree can be labeled (i.e. topics/modules/concepts), and there can be as many levels as desired. Nodes are added to the tree using a ranking process (explained later). The master tree maintains an approval rating at all stages; everyone must "approve" or "deny" the tree whenever it changes. 

At any point, someone can propose an edit to the tree. Possible edits could be:
+ Re-labeling sections/Changing node names
+ Add/Remove Nodes
+ Changing dependencies -- moving nodes around

Once an edit is opened, all contributors can vote on whether or not they like it. If the votes pass a certain threshold, the edited tree will become the new master.

### Adding Nodes to the Tree

We propose the following process to add nodes to the tree. We believe it is democratic, and emulates the Delphi process highlighted in the paper by *Adams, et al.*

1. Contributors freely enters ideas
2. Admin prunes complete list into a final set
3. Contributors rank the final set according to a ranking process
4. Algorithm determines the optimal choice based on ranking values, master tree is updated accordingly.

For instance, we might start with a single root node: "CS2 CI". The prompt might be to choose 10 potential modules. The master tree will only update after this process has been completed. Once the optimal modules are added to the tree, contributors are free to propose edits. 

They cannot, however, edit levels that do not exist yet. For instance, if a CI tree has 10 modules, and only 6 of those modules have child concepts, an edit may not add concept nodes to the 4 nodes that have not passed a voting process yet.

*** 

##### Free Entry

When contributors first enter the voting process, they can enter ideas freely. For instance, a prompt may be "write down important concepts for a Binary Tree Module". They must enter something, though we don't plan to be very restrictive. It could be single words, or even sentences. We will probably add some kind of options that an admin may enable to limit the type of input (perhaps number of ideas, or character length).

##### Pruning

Once everyone has entered their initial thoughts, the admin receives the entire consolidated set. They can prune it however they like. They can add ideas directly to a final set, edit them, or even add new ones.

##### Ranking

Once the admin has determined the final set, all contributors will have to rank it. We plan to make ranking modular. An admin can choose different ranking processes. For instance, we could have:

+ Pick *n* items
+ Rank items on a numeric scale
+ Rank items by multiple qualities (i.e. difficulty and importance)

We could add in new ranking systems as seen fit. Another possibility (though this one is a future goal) would be to implement an interface so that an admin could create their own desired ranking system.

##### Optimal Choices

Once each contributor has ranked the final set by whatever ranking criteria is specified by the admin, an algorithm would compute the optimal selection. The algorithm would be packaged with the ranking scheme; it might be as simple as an additive tally, or something more involved.

Optimal choices are pushed to the master tree as new nodes, which prompts contributors to update their approval rating. At this point, these new nodes become editable, and can only be changed by proposing tree-wide edits.
