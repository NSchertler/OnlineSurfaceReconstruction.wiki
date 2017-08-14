The `osr::HierarchyMortonMultiPass` is the only hierarchy that has been fully developed.
In principle, it is an octree with a constant height (over every branch).
As more scans are added to the hierarchy, the height will be modified in order to encompass new data points.
The original points reside in the finest level of the hierarchy, where they are conceptually grouped into grid cells.
The next-coarser level will have nodes that average the points of a single cell.
All nodes of coarser levels will average their (up to eight) child nodes.
In the 1D case, this hierarchy looks as follows:

![Hierarchy Overview](res/MortonHierarchyOverview.jpg)

Level Data Structure
--

Every level is stored separately in `std::vector<LevelInfo> HierarchyMortonMultiPass::mLevels`.
Every entry in this vector represents a single level, where the first entry (index 0) is the finest level with the original points.
The links between the levels are kept entirely implicit through the Morton Code-based addressing scheme, which will be explained shortly.
In essence, each level contains a `DataContainer originalData` where the data of all nodes of that level is stored sequentially.
New nodes will just be appended to the end of this structure and node removal leaves gaps in the list.

Additionally, each level will also contain a number of shifted representations of its data in `MortonContainer<ShiftedRepresentation> shiftedSequences[SHIFTS]`, which will be used for neighbor queries.
These lists contain representations of the original level data (realized as indices into `originalData`) sorted by their Morton Codes.
Each shifted sequence will use a different underlying grid to calculate the Morton Codes.
Thus, the order of elements will be different.
*Implementation Note*: The container for the shifted sequence is a simple `std::vector<T>`. Changing this container to a segment-based one that guarantees to visit only a limited number of entries when adding new data can potentially increase performance for larger data sets.

Finally, every level contains an integer 3D vector `toLocalOffset` (encoded as a Morton Code).
This offset is used to convert between global and tree-local coordinates, which will be explained shortly.

Hierarchy Initialization
--

*The following explanations refer to osr::HierarchyMortonMultiPass::Hierarchy::updateHierarchy()` in an empty hierarchy.*

When new points are added to the hierarchy for the first time, the hierarchy's `origin` is set such that all points lie in the positive octant.
At the same time, a reasonable `gridSize` is approximated that achieves a desired number of points per grid cell.
With these information, all points' positions can be quantized and their integer grid cell coordinate can be calculated, which also gives the extent of the grid (`gridMin, gridMax`).
These quantized grid coordinates are the *global* coordinates, which will never change.
On the other hand, there will also be tree-local coordinates.
These tree-local coordinates may change whenever the global coordinates become negative.
We will outline this functionality shortly.
For now, let us assume that all coordinates are positive (and thus global coordinates are equal to tree-local coordinates).

Every node in every level (including single points in the finest level) will be assigned a global integer 3D node coordinate, which will be stored in the shifted sequences (encoded as a Morton Code).
For the nodes in level 1 (the second-finest level), this is the quantized grid coordinate calculated ealier.
Every coarser level will increase the grid size used for quanitzation by a factor of 2, yielding larger cells.
Between the finest and second-finest level, the factor is `2^CELL_OVER_SUBDIV` (at the point of this writing, `CELL_OVER_SUBDIV=4`) in order to account for the larger number of points within a grid cell in the finest level.
This over-subdivision will is used to increase the diversity of Morton Codes in the finest level, resulting in a more faithful approximated neighbor graph.
It does not guarantee that every point has a unique Morton Code, though.
On coarser levels, every node has a unique Morton code, i.e. there is only a single node that represents a cell.

After the initialization, the new points are sorted by their Morton Code and appended to the `originalData` list of the finest level.
At the same time, parent nodes of the next-coarser level will be allocated.
Finally, the shifted sequences will be calculated (the first shifted sequence already exists due to the initial sort).

This approach is repeated for every level (i.e. new nodes are added and new parents are allocated) until the hierarchy is complete.

Global vs. Tree-Local Coordinates
--

In a hierarchy whose nodes lie completely in the positive octant, the integer 3D coordinates of the parent and children can be calculated entirely implicitly (basically dividing or multiplying by 2).
With coordinates represented as Morton codes, this can be done efficiently with a single bit shift operation.
However, this cannot be done for negative indices as the eight octans will always be separated (dividing a negative number by 2 always remains negative).
Therefore, we introduced the notion of tree-local coordinates, which are all-positive and thus allow the implicit calculation of parent/child relations.

The central part of this concept is the `toLocalOffset`, a positive integer 3D vector that is defined for every level.
The following relation always holds:

    globalCoord + toLocalOffset = treeLocalCoord
I.e. the `toLocalOffset` can be used to turn global coordinates into all-positive tree-local coordinates.

Let us consider the following example:
At this point, all nodes are in the positive octant and, thus, global coordinates equal tree-local cordinates with `toLocalOffset = 0`:

[![Local vs. Global 1][LG1]][LG1]

Now we want to add more points on the left side of the origin.
We want to preserve the structure of the already existing tree.
Hence, we need to add a new root node that spans over both sides of the axis:

[![Local vs. Global 2][LG2]][LG2]

However, as explained before, this will break parent/child relationship calculations.
Therefore, we change the coordinate system of the tree.
We move the tree's origin to the left, such that all nodes have a positive coordinate.
Therefore, the old tree will be a right child of the new root.

[![Local vs. Global 3][LG3]][LG3]

Note that the global coordinates are preserved.
The local coordinates are kept implicit by storing only the to-local offset.
Hence, extending a tree in the negative direction has a cost that scales with the tree's height (since the offsets for all levels must be updated).

To find the parent/children of a node, we simply convert the node's global coordinate to a tree-local coordinate, do the relationship calculations there, and convert it back to a global coordinate.

*Implementation Note / Bug*:
The method for calculating the children of a node has the following signature:

    void children(const nse::math::MortonCode64 idx, int parentNodeLevel, nse::math::MortonCode64& childLowerInclusive, nse::math::MortonCode64& childUpperExclusive) const; 
This method assumes that all children will have Morton Codes from a contiguous range.
This is true when the global grid is aligned with the local grid for the relevant levels.
However, it is not true for e.g. the coarsest level in the above example, which might result in wrong children calculations.
Luckily, this situation occurs only very rarely. 
A workaround for this bug is in place in `HierarchyMortonMultiPass::Hierarchy::OptimizePart<>()` that checks the inverse relation (which is bug-free).
The workaround will report errors as *false hits*.
Apparently, this bug does not affect the overall functionality.
Still, correcting it is on our TODO list.
	

  [LG1]: res/LocalVsGlobal1.jpg
  [LG2]: res/LocalVsGlobal2.jpg
  [LG3]: res/LocalVsGlobal3.jpg