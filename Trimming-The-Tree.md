# Trimming The Tree

Decision trees tend to grow exponentially if they are not carefully managed. Decision trees can be trimmed by linking two or more choices in the tree to the same outcome. Consider this decision tree:

<a href="https://ibb.co/60H53tR"><img src="https://i.ibb.co/fdk7hNY/trimmed-Decision-Tree.png" alt="trimmed-Decision-Tree" border="0"></a>


Notice how Choice A and Choice B both lead to the same Result A.

Another example:

<a href="https://ibb.co/S7v69ZD"><img src="https://i.ibb.co/2YKFfp0/trimmed-Decision-Tree-B.png" alt="trimmed-Decision-Tree-B" border="0"></a>

In this tree, Choice B leads to Result A, which is also Choice A; regardless of the choice path taken, Choice A will always be visited when traversing the tree.

By linking multiple nodes to the same result, exponential growth of the tree can be inhibited which ultimately makes
the tree much more managable.