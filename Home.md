Welcome to the GridGen wiki!

# Basic principles 

The finite elements/volumes are defined as irregular hexahedral cells. A hexahedron is defined by its eight corner nodes. Therefore, the position of such an element is completely known by the coordinates of the corner nodes. For this to be in
a logical way, the numbering of the nodes must be done in a fixed sequence. Here we adopt the principle that the numbering is first anti clockwise in the base plane and then, starting above the first node, anti-clockwise in the top plane. However, what is down (the base plane) and up (the upper plane) is free to decide by the user. Since it is rather tedious to compose such information for a large number of elements and nodes, a finite element grid generator is a useful tool. 

The grid generator works as follows. First we have to define the coordinate system:
* It is a right-handed 3D cartesian coordinate system;
* The z-axis is vertical and pointing upwards; 
* The x and y axes can be chosen arbitrarily in a horizontal plane.

The study area is divided into a structured finite element grid. By *structured* we mean that the grid can be considered as a 3D matrix, such that nodes can be numbered and identified by three indices, the first one is *i*, a column number going from *1* to *ni*, the second one is *j*, a row number going from *1* to *nj*, and the third one *l* is a layer number going from *1* to *nl*. By convention we consider *i* to go from left to right, *j* to go from front to back, and *l* to go from top to bottom. In a structured mesh *ni*, *nj*, and *nl* are constants independent of the row, column or layer positions. 

The fact that structured grids are less adaptable to real physical space dimensions of study areas, is of no concern here, because the user will have the possibility to exclude elements from the mesh in the simulations later. 

It is further assumed that projections of all elements into a horizontal plane coincide with each other, and lead to a cubiform draughtboard structure, with rows *i* and columns *j*. In the horizontal plane quadrilateral elements can be distinguished such that all rows contain the same number of elements , *ni−1*, and each column contains *nj−1* number of elements. This implies that x and y coordinates are independent of the layer number *l*. 

# Grid Generation Guidelines 

Each node is defined by an *i*-index, a *j*-index and a *l*-index, indicating respectively, the column, row and layer containing the node. The coordinates of a node are denoted by *x(i, j)*, *y(i, j)* and *z(i, j, l)*. Notice that the *x* and *y* coordinates are independent of the vertical position. 

The finite volume/element generator consists of two parts. The first part of the mesh generation constructs a two-dimensional mesh in the horizontal plane, such that all *x* and *y* coordinates are defined. There are two types of nodes:
nodes with coordinates fixed by the user as desired, and nodes automatically interpolated by the mesh generator.

Fixed nodes can be specified individually one by one, but in order to speed up the procedure, series of nodes lying on a line segment can be fixed simultaneously. In the first case, the user will provide for each fixed node the indices *i* and *j* and the coordinates *x(i, j)* and *y(i, j)*. In the second case, the user gives the indexes and coordinates of the first node and the last node, and the program will fix the coordinates of intermediate nodes, such that they are spaced at equal distances from one another. Notice that this only makes sense when other nodes exist between the two end-nodes.

The rule for identifying intermediate nodes is as follows:
* Let the first node be *(i1, j1)*, and the last node *(i2, j2)*;
* Calculate *ia* and *ja* as the absolute values of *i2 − i1* and *j2 − j1*, and *md* as the max divider of *ia* and *ja* (if *ia = 0* then *md = ja* and vice versa);
* Now, there are *md − 1* intermediate nodes, which can be denoted by: *[i1 + sign(i2 − i1) × n × ia/md, j1 + sign(j2 − j1) × n × mdja ]*

For instance between nodes (4,5) and (4,9) there are 3 intermediate nodes (4,6), (4,7) and (4,8); between (4,5) and (5,9) there are no in-between points, between (4,5) and (6,9) there is one node (5,7), between (4,5) and (8,9) there are 3 nodes (5,6), (6,7) and (7,8), etc.

The grid generator takes these rules into consideration, and will fix the positions of all intermediate nodes accordingly. For all nodes for which the coordinates have not been specified, the program will calculate the coordinates by means of a Laplace interpolation. This technique involves iterative updating of the nodal positions with following equations: 