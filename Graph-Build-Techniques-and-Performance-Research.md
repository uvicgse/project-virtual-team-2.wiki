# Current Technique
* Setup graph nodes, edges, etc.
* Add all the listeners of every node.
* Larger trees are taking so long to load because they have so many clustering layers.
# Possible Solution
## Description
A more efficient solution is to discard clustering and do a git flow graph based on commits over-time. This way instead of loading n-dimensions, like what is done in clustering, the app is only loading 1 dimension at any time. This will decrease load-time significantly. To decrease load-time even more, it is strongly advised to load all comments, tags, info, etc. when the user requests it instead of loading it all at once.

## Scaling
![](https://lh6.googleusercontent.com/opKoIH7Rm3PsRhFPKzGnkD8eax5ZSC6QyZZpcSor_5b3cpueWTQ-KnzdAkRVVI3DOLi3o3I_0J65au6Zj0hWqgLOcQPmhvX9BZCkBJw)

This solution will easily be able to scale due to its recycler view nature. In Android Development, a recycler view is a list that loads its components before and after the actual view displayed to the user. The diagram above illustrates this.

The diagram illustrates all of the components that are pre-loaded before and after the actual view the user sees (light grey) as well as the ones the user actually sees (black). Everything outside the recycler view is not loaded.
## UI + UX to Accommodate this Solution
![](https://lh4.googleusercontent.com/TiMqkkd32z5slpSoQ50VCPCCCg7tm5_ChfvDdCRiN6mPiif2P9abOA748f1EtLsEmU44yZRiDbxtGTiI0IEJxrVtpWYk3ZgUufH_Xn4)

Due to such a drastic change in the graph implementation to ensure scalability, new mockups of VisualGits graph needed to be made. In the picture above, a more static approach for the nodes has been taken to increase the readability of tags, commit messages, etc. In this design, the user will be able to vertically scroll along the timeline to see a visualization of the commit and merge history. This scroll feature is the very thing that is replacing the clustering that is currently implemented. It will allow users to easily see the history without having to zoom in to the nth dimension.

The more commits and merges the graph gets, the longer the tree will get overtime. This is why the scrolling feature on the right side of the mockup was added. Similar to Sublime Text’s scrolling feature, it shows a preview of where the user is in the tree. Thus, allowing them to easily find a certain part of the tree that was made at a previous time. It is worth noting that an actual search bar paired with this feature would also be useful.
## Required Tools + Libraries
Vis.js (Already imported for current graph support)
## Solution Tasks + Sub-tasks
* Implement Tree Arrangement (Large)
  * Align commits and merges associated with their respective branch.
  * Implement styling for nodes and edges.
    * Open Nodes: Commits
    * Closed Nodes: Merges
    * Dashed Nodes: Stashes
  * Assign a distinctive color for each branches nodes (As seen in the mock-up).

* Implement recycler view concept as described in Scaling (Large)
  * Implement node and edge loader for before and after the displayed view.

* Implement Commit/Merge/Stash Info Tags (Medium)
*Dependent On: Implement Tree Arrangement*
  * Implement OnHover listener for each node.
    * Preview the information
      * Merge Preview: Author Github photo, title, current branch → new branch.
      * Commit Preview: Author Github photo, partial commit message (Only displaying part of the message ensure readability for the rest of the graph).
      * Stash Preview: Author Github photo, stash ID, Partial stash message.
  * Implement details button.
    * OnClick listener will display further details about the commit, merge, or stash.

* Implement Graph Scroll View (Medium)
* Dependent On: Implement recycler view concept as described in Scaling*
  * Display a preview of the current tree.
  * Implement transparent box to show where the user currently is in the tree.
  * Implement scrolling when the user drags transparent box up and down.

