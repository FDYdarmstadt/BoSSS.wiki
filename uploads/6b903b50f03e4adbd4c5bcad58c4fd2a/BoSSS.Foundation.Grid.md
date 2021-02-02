# BoSSS.Foundation.Grid.dll v.1.0.0.0 API documentation

Created by 
[mddox](https://github.com/loxsmoke/mddox) on 02/02/2021

# All types

|   |   |   |
|---|---|---|
| [GridRefinementController Class](#gridrefinementcontroller-class) | [NodeTrackingVoronoiMesher Class](#nodetrackingvoronoimesher-class) | [Convolution\<T\> Class](#convolutiont-class) |
| [OpenFOAMGrid Class](#openfoamgrid-class) | [PeriodicMap Class](#periodicmap-class) | [ConvolutionEnumerator\<T\> Class](#convolutionenumeratort-class) |
| [Grid1D Class](#grid1d-class) | [PeriodicMapGenerator Class](#periodicmapgenerator-class) | [CountingEnumerable Class](#countingenumerable-class) |
| [Grid2D Class](#grid2d-class) | [RGBColor Struct](#rgbcolor-struct) | [CountingEnumerator\<T\> Class](#countingenumeratort-class) |
| [Grid3D Class](#grid3d-class) | [Settings Class](#settings-class) | [CyclicInterval Class](#cyclicinterval-class) |
| [Param2XYTopology Class](#param2xytopology-class) | [State Class](#state-class) | [LinkedListDictionary\<TKey, TValue\> Class](#linkedlistdictionarytkey-tvalue-class) |
| [PointsFunc Class](#pointsfunc-class) | [TrackableNode Class](#trackablenode-class) | [Pair\<T\> Struct](#pairt-struct) |
| [VoronoiGrid2D Class](#voronoigrid2d-class) | [Transformation Class](#transformation-class) | [ReverseEnumerator\<T\> Class](#reverseenumeratort-class) |
| [Boundary\<T\> Class](#boundaryt-class) | [Vertex Class](#vertex-class) | [MICHDelaunayCell\<T\> Class](#michdelaunaycellt-class) |
| [BoundaryLine Class](#boundaryline-class) | [VoronoiMesher Class](#voronoimesher-class) | [MICHVertex\<T\> Class](#michvertext-class) |
| [BoundaryTransformation Class](#boundarytransformation-class) | [VoronoiMesher\<T\> Class](#voronoimeshert-class) | [MICMesher\<T\> Class](#micmeshert-class) |
| [ColorPalette Class](#colorpalette-class) | [BoundaryConverter Class](#boundaryconverter-class) | [MIConvexHullMeshGenerator Class](#miconvexhullmeshgenerator-class) |
| [Corner Struct](#corner-struct) | [BoundaryFace Struct](#boundaryface-struct) | [VariableCell\<T\> Class](#variablecellt-class) |
| [Domain\<T\> Class](#domaint-class) | [Edge Class](#edge-class) | [BoundaryCellMerger\<T\> Class](#boundarycellmergert-class) |
| [Edge\<T\> Class](#edget-class) | [EdgePairer Class](#edgepairer-class) | [BoundaryEdgeEnumerator\<T\> Class](#boundaryedgeenumeratort-class) |
| [EdgeComparer\<T\> Class](#edgecomparert-class) | [GridConverter\<T\> Class](#gridconvertert-class) | [BoundaryElementEnumerator\<T\> Class](#boundaryelementenumeratort-class) |
| [ICloneable\<T\> Class](#icloneablet-class) | [IVoronoiNodeCastable Class](#ivoronoinodecastable-class) | [BoundaryNodeMirrorer\<T\> Class](#boundarynodemirrorert-class) |
| [IDMesh\<T\> Class](#idmesht-class) | [PeriodicBoundaryConverter Class](#periodicboundaryconverter-class) | [BoundaryRecomposer\<T\> Class](#boundaryrecomposert-class) |
| [ILocatable Class](#ilocatable-class) | [PeriodicBoundaryConverterMap Class](#periodicboundaryconvertermap-class) | [CellDetacher\<T\> Class](#celldetachert-class) |
| [IMesh\<T\> Class](#imesht-class) | [AfterCutEdgeEnumerator Class](#aftercutedgeenumerator-class) | [CellPairCollecter\<T\> Class](#cellpaircollectert-class) |
| [InsideCellEnumerator\<T\> Class](#insidecellenumeratort-class) | [BoundaryLineEnumerator Class](#boundarylineenumerator-class) | [CellPairCollection\<T\> Class](#cellpaircollectiont-class) |
| [Line Class](#line-class) | [Cutter\<T\> Class](#cuttert-class) | [CornerCleaner Class](#cornercleaner-class) |
| [MappedVoronoiGrid Class](#mappedvoronoigrid-class) | [CutterState\<TEdge\> Class](#cutterstatetedge-class) | [Crossing Struct](#crossing-struct) |
| [MatlabColor Class](#matlabcolor-class) | [Divider\<T\> Class](#dividert-class) | [CrossingFinder Class](#crossingfinder-class) |
| [MatlabColorPalette Class](#matlabcolorpalette-class) | [FirstCutInfo Class](#firstcutinfo-class) | [EdgeCombo Class](#edgecombo-class) |
| [MatlabPlotter Class](#matlabplotter-class) | [IntersectionCase Enum](#intersectioncase-enum) | [IndiceEdge Struct](#indiceedge-struct) |
| [Mesh\<T\> Class](#mesht-class) | [LineIntersect Class](#lineintersect-class) | [MeshEdgeDivider\<T\> Class](#meshedgedividert-class) |
| [MeshCell\<T\> Class](#meshcellt-class) | [MeshIntersecter\<T\> Class](#meshintersectert-class) | [NodeLocation Class](#nodelocation-class) |
| [MeshCellType Enum](#meshcelltype-enum) | [MeshMethods Class](#meshmethods-class) | [PeriodicBoundaryHandler\<T\> Class](#periodicboundaryhandlert-class) |
| [MeshElementCloner Class](#meshelementcloner-class) | [MultiNeighRidgesAfterCutEnum Class](#multineighridgesaftercutenum-class) | [PeriodicCornerBoundaryAssigner\<T\> Class](#periodiccornerboundaryassignert-class) |
| [MeshGenerator\<T\> Class](#meshgeneratort-class) | [OnEdgeCutter\<T\> Class](#onedgecuttert-class) | [PeriodicCornerBoundaryIdentifier\<T\> Class](#periodiccornerboundaryidentifiert-class) |
| [MeshingAlgorithm Class](#meshingalgorithm-class) | [ArrayEnumerator\<T\> Class](#arrayenumeratort-class) | [Position Enum](#position-enum) |
| [Node Class](#node-class) | [ArrayMap\<TValue\> Class](#arraymaptvalue-class) | [TwinEdgeComparer\<T\> Class](#twinedgecomparert-class) |
| [NodeConnection Struct](#nodeconnection-struct) | [ArrayMethods Class](#arraymethods-class) | [Welder Class](#welder-class) |
# GridRefinementController Class

Namespace: BoSSS.Foundation.Grid

Basic algorithms for refinement and coarsening.

## Constructors

| Name | Summary |
|---|---|
| **GridRefinementController(GridData currentGrid, CellMask cutCells, CellMask cellsNotOK2Coarsen, bool EnsureHighestLevelAtPeriodicBoundary)** | Constructor for the grid refinement controller, defines input cells |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **ComputeGridChange(Func\<int, int, int\> levelIndicator, out List\<int\> cellsToRefine, out List\<int[]\> cellsToCoarsen)** | bool | Computes refinement and coarsening lists <br>(inputs for **BoSSS.Foundation.Grid.Classic.GridData.Adapt(System.Collections.Generic.IEnumerable{System.Int32},System.Collections.Generic.IEnumerable{System.Int32[]},BoSSS.Foundation.Grid.Classic.GridCorrelation@)**),<br>based on a refinement indicator. If the calculation should work parallel it is recommend to use **ComputeGridChange(GridData, List&lt;Tuple&lt;int, CellMask&gt;&gt;, out List&lt;int&gt;, out List&lt;int[]&gt;)**. |
| **ComputeGridChange(int[] CellDesiredLevel, out List\<int\> cellsToRefine, out List\<int[]\> cellsToCoarsen)** | bool | Computes refinement and coarsening lists <br>(inputs for **BoSSS.Foundation.Grid.Classic.GridData.Adapt(System.Collections.Generic.IEnumerable{System.Int32},System.Collections.Generic.IEnumerable{System.Int32[]},BoSSS.Foundation.Grid.Classic.GridCorrelation@)**),<br>based on the max refinement level provided by the calling solver. This method is fully parallized. |
# OpenFOAMGrid Class

Namespace: BoSSS.Foundation.Grid

Base class: GridCommons

Instantiation of BoSSS grids

## Properties

| Name | Type | Summary |
|---|---|---|
| **GridDataObject** | GridData | The grid metrics |
| **EdgeTagNames** | IDictionary\<byte, string\> |  |
| **PredefinedGridPartitioning** | IDictionary\<string, GridPartitioningVector\> |  |
| **Description** | string |  |
| **StorageGuid** | Guid |  |
| **BcCellsStorageGuid** | Guid |  |
| **PeriodicTrafo** | IList\<AffineTrafo\> |  |
| **InversePeriodicTrafo** | IList\<AffineTrafo\> |  |
| **NoOfUpdateCells** | int |  |
| **NoOfBcCells** | int |  |
| **NumberOfCells_l** | long |  |
| **NumberOfBcCells** | int |  |
| **RefElements** | RefElement[] |  |
| **EdgeRefElements** | RefElement[] |  |
| **SpatialDimension** | int |  |
| **CellPartitioning** | Partitioning |  |
| **BcCellPartitioning** | Partitioning |  |
| **MyRank** | int |  |
| **Size** | int |  |
| **NodePartitioning** | Partitioning |  |
| **iGridData** | IGridData |  |
| **GridData** | GridData |  |
| **AllDataVectorIDs** | IReadOnlyCollection\<Guid\> |  |
| **CreationTime** | DateTime |  |
| **WriteTime** | DateTime |  |
| **ID** | Guid |  |
| **Name** | string |  |
| **NumberOfCells** | int |  |
| **Database** | IDatabaseInfo |  |
| **GridSerializationHandler** | IGridSerializationHandler |  |
## Constructors

| Name | Summary |
|---|---|
| **OpenFOAMGrid(int nCells, int[][] faces, int[] neighbour, int[] owner, double[,] points)** | Create a BoSSS grid from an OpenFOAM mesh |
| **OpenFOAMGrid(int nPoints, int nCells, int nFaces, int nInternalFaces, Int32** faces, Int32* vertices_per_face, Int32* neighbour, Int32* owner, Double* points)** | Create a BoSSS grid from an OpenFOAM mesh |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **_GetForeignPointer()** | IntPtr | % |
| **_SetForeignPointer(IntPtr ptr)** | void | % |
| **GetGridData()** | GridData | **BoSSS.Foundation.Grid.OpenFOAMGrid.GridDataObject** |
| **TestMethod(int a)** | int |  |
# Grid1D Class

Namespace: BoSSS.Foundation.Grid.Classic

Base class: GridCommons

onedimensional grid

## Properties

| Name | Type | Summary |
|---|---|---|
| **EdgeTagNames** | IDictionary\<byte, string\> |  |
| **PredefinedGridPartitioning** | IDictionary\<string, GridPartitioningVector\> |  |
| **Description** | string |  |
| **StorageGuid** | Guid |  |
| **BcCellsStorageGuid** | Guid |  |
| **PeriodicTrafo** | IList\<AffineTrafo\> |  |
| **InversePeriodicTrafo** | IList\<AffineTrafo\> |  |
| **NoOfUpdateCells** | int |  |
| **NoOfBcCells** | int |  |
| **NumberOfCells_l** | long |  |
| **NumberOfBcCells** | int |  |
| **RefElements** | RefElement[] |  |
| **EdgeRefElements** | RefElement[] |  |
| **SpatialDimension** | int |  |
| **CellPartitioning** | Partitioning |  |
| **BcCellPartitioning** | Partitioning |  |
| **MyRank** | int |  |
| **Size** | int |  |
| **NodePartitioning** | Partitioning |  |
| **iGridData** | IGridData |  |
| **GridData** | GridData |  |
| **AllDataVectorIDs** | IReadOnlyCollection\<Guid\> |  |
| **CreationTime** | DateTime |  |
| **WriteTime** | DateTime |  |
| **ID** | Guid |  |
| **Name** | string |  |
| **NumberOfCells** | int |  |
| **Database** | IDatabaseInfo |  |
| **GridSerializationHandler** | IGridSerializationHandler |  |
## Constructors

| Name | Summary |
|---|---|
| **Grid1D()** | constructs an empty 1D grid. |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **ExponentialSpaceing(double loBound, double hiBound, int N, double alpha)** | double[] | creates exponentially distributed nodes between two points |
| **LineGrid(double[] Nodes, bool periodic)** | [Grid1D](#grid1d-class) | constructs a 1D-grid. |
| **LineGrid(ICollection\<double[]\> nodeSets, bool periodic)** | [Grid1D](#grid1d-class) | constructs a 1D-grid consisting of multiple (not connected) segments |
| **TanhSpacing(double loBound, double hiBound, int N, double alpha, bool loBoundStP)** | double[] | creates points with hyperbolic tangent distribution. |
| **TanhSpacing_DoubleSided(double loBound, double hiBound, int N, double alpha)** | double[] | creates points with double sided symmetric hyperbolic tangent distribution. |
# Grid2D Class

Namespace: BoSSS.Foundation.Grid.Classic

Base class: GridCommons

a two-dimensional grid.

## Properties

| Name | Type | Summary |
|---|---|---|
| **EdgeTagNames** | IDictionary\<byte, string\> |  |
| **PredefinedGridPartitioning** | IDictionary\<string, GridPartitioningVector\> |  |
| **Description** | string |  |
| **StorageGuid** | Guid |  |
| **BcCellsStorageGuid** | Guid |  |
| **PeriodicTrafo** | IList\<AffineTrafo\> |  |
| **InversePeriodicTrafo** | IList\<AffineTrafo\> |  |
| **NoOfUpdateCells** | int |  |
| **NoOfBcCells** | int |  |
| **NumberOfCells_l** | long |  |
| **NumberOfBcCells** | int |  |
| **RefElements** | RefElement[] |  |
| **EdgeRefElements** | RefElement[] |  |
| **SpatialDimension** | int |  |
| **CellPartitioning** | Partitioning |  |
| **BcCellPartitioning** | Partitioning |  |
| **MyRank** | int |  |
| **Size** | int |  |
| **NodePartitioning** | Partitioning |  |
| **iGridData** | IGridData |  |
| **GridData** | GridData |  |
| **AllDataVectorIDs** | IReadOnlyCollection\<Guid\> |  |
| **CreationTime** | DateTime |  |
| **WriteTime** | DateTime |  |
| **ID** | Guid |  |
| **Name** | string |  |
| **NumberOfCells** | int |  |
| **Database** | IDatabaseInfo |  |
| **GridSerializationHandler** | IGridSerializationHandler |  |
## Constructors

| Name | Summary |
|---|---|
| **Grid2D(RefElement _RefElement)** | Constructs an empty 2D grid. |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **AcuteCornerTriangleGrid(double baseL, double theta, int lvl, bool inlet)** | [Grid2D](#grid2d-class) |  |
| **BilinearSquareGrid(double[] xNodes, double[] yNodes, double factor, double threshold, double Rotation, [PointsFunc](#pointsfunc-class) pf)** | [Grid2D](#grid2d-class) | standard constructor;<br>performs basic checks on array dimensions; |
| **Cartesian2DGrid(double[] xNodes, double[] yNodes, CellType type, bool periodicX, bool periodicY, Func\<Vector, Vector\> NonlinearGridTrafo, BoundingBox[] CutOuts)** | [Grid2D](#grid2d-class) | constructs a new 2D Grid |
| **CurvedSquareGrid(double[] rNodes, double[] sNodes, CellType CellType, bool PeriodicS)** | [Grid2D](#grid2d-class) | Generates a Grid Consisting of a Ring. from Coordinates in<br>Parametric Description**BoSSS.Foundation.Grid.Classic.Grid2D.Param2XY(System.Double,System.Double)**. Later<br>Arbitrary Transformation Functions might be introduced. |
| **CurvedSquareGridChannel(double[] rNodes, double[] sNodes, CellType CellType, bool PeriodicR, [Param2XYTopology](#param2xytopology-class) Topology)** | [Grid2D](#grid2d-class) | Generates a Grid Consisting of a curved Surface from Coordinates in<br>Parametric Description**BoSSS.Foundation.Grid.Classic.Grid2D.Param2XY(System.Double,System.Double)**. Later<br>Arbitrary Transformation Functions might be introduced. |
| **HangingNodes2D(GridBox[] gridBoxes)** | GridCommons |  |
| **HangingNodes2D(bool periodicX, bool periodicY, GridBox[] gridBoxes)** | GridCommons |  |
| **HelicalHangingNodes(double rmin, double rmax, double ximin, double ximax, int NoOfRnodes, int NoOfXinodes0, int NoOfXiRefinements, int XiRefinementGrades)** | [Grid2D](#grid2d-class) |  |
| **ObtuseCornerTriangleGrid(double baseL, double theta, double lvl)** | [Grid2D](#grid2d-class) |  |
| **Ogrid(double CenterSectionWidth, double Radius, int NoOfCenterNodes, int NoOfRadialNodes, CellType type)** | [Grid2D](#grid2d-class) | Generates a so-called O-grid of a circular domain. |
| **Trapezoidal2dGrid(double widthBottom, double widthTop, int NoOfNodesX, double[] yNodes, CellType type)** | [Grid2D](#grid2d-class) | Constructs a new 2D Grid. |
| **UnstructuredTriangleGrid(double[] xNodes, double[] yNodes, double JitterScale)** | [Grid2D](#grid2d-class) | creates an unstructured triangle grid on a Cartesian mesh. |
# Grid3D Class

Namespace: BoSSS.Foundation.Grid.Classic

Base class: GridCommons

three-dimensional grids

## Properties

| Name | Type | Summary |
|---|---|---|
| **EdgeTagNames** | IDictionary\<byte, string\> |  |
| **PredefinedGridPartitioning** | IDictionary\<string, GridPartitioningVector\> |  |
| **Description** | string |  |
| **StorageGuid** | Guid |  |
| **BcCellsStorageGuid** | Guid |  |
| **PeriodicTrafo** | IList\<AffineTrafo\> |  |
| **InversePeriodicTrafo** | IList\<AffineTrafo\> |  |
| **NoOfUpdateCells** | int |  |
| **NoOfBcCells** | int |  |
| **NumberOfCells_l** | long |  |
| **NumberOfBcCells** | int |  |
| **RefElements** | RefElement[] |  |
| **EdgeRefElements** | RefElement[] |  |
| **SpatialDimension** | int |  |
| **CellPartitioning** | Partitioning |  |
| **BcCellPartitioning** | Partitioning |  |
| **MyRank** | int |  |
| **Size** | int |  |
| **NodePartitioning** | Partitioning |  |
| **iGridData** | IGridData |  |
| **GridData** | GridData |  |
| **AllDataVectorIDs** | IReadOnlyCollection\<Guid\> |  |
| **CreationTime** | DateTime |  |
| **WriteTime** | DateTime |  |
| **ID** | Guid |  |
| **Name** | string |  |
| **NumberOfCells** | int |  |
| **Database** | IDatabaseInfo |  |
| **GridSerializationHandler** | IGridSerializationHandler |  |
## Constructors

| Name | Summary |
|---|---|
| **Grid3D(RefElement _RefElement)** | Constructs an empty 3D grid. |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Cartesian3DGrid(double[] xNodes, double[] yNodes, double[] zNodes, CellType _CellType, bool periodicX, bool periodicY, bool periodicZ, BoundingBox[] CutOuts)** | [Grid3D](#grid3d-class) | Constructs a Cartesian 3D Grid |
| **CylinderGrid(double[] rNodes, double[] sNodes, double[] zNodes, CellType type, bool PeriodicZ, bool PeriodicS)** | [Grid3D](#grid3d-class) |  |
| **HangingNodes3D(bool periodicX, bool periodicY, bool periodicZ, GridBox[] gridBoxes)** | GridCommons |  |
| **Ogrid(double CenterSectionWidth, double Radius, int NoOfCenterNodes, int NoOfRadialNodes, double[] zNodes, CellType type)** | [Grid3D](#grid3d-class) | Generates a so-called O-grid of a cylindrical domain. |
# Param2XYTopology Class

Namespace: BoSSS.Foundation.Grid.Classic

Base class: MulticastDelegate

This Method convert Points in the Parametric r-s-Space into Points in the x-y-Space

## Properties

| Name | Type | Summary |
|---|---|---|
| **Target** | Object |  |
| **Method** | MethodInfo |  |
## Constructors

| Name | Summary |
|---|---|
| **Param2XYTopology(Object object, IntPtr method)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **BeginInvoke(double rPoint, double sPoint, AsyncCallback callback, Object object)** | IAsyncResult |  |
| **EndInvoke(IAsyncResult result)** | double[] |  |
| **Invoke(double rPoint, double sPoint)** | double[] |  |
# PointsFunc Class

Namespace: BoSSS.Foundation.Grid.Classic

Base class: MulticastDelegate



## Properties

| Name | Type | Summary |
|---|---|---|
| **Target** | Object |  |
| **Method** | MethodInfo |  |
## Constructors

| Name | Summary |
|---|---|
| **PointsFunc(Object object, IntPtr method)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **BeginInvoke(MultidimensionalArray Nodes, AsyncCallback callback, Object object)** | IAsyncResult |  |
| **EndInvoke(IAsyncResult result)** | void |  |
| **Invoke(MultidimensionalArray Nodes)** | void |  |
# VoronoiGrid2D Class

Namespace: BoSSS.Foundation.Grid.Voronoi

Static methods to create Voronoi Meshes

## Methods

| Name | Returns | Summary |
|---|---|---|
| **Polygonal(Vector[] polygonBoundary, int noOfLyyodsIter, int noOfNodeSeed)** | VoronoiGrid | Creates a random voronoi mesh inside a polygon. |
| **Polygonal(VoronoiBoundary boundary, int noOfLyyodsIter, int noOfNodeSeed)** | VoronoiGrid | Creates a voronoi mesh inside a polygon. |
| **Polygonal(MultidimensionalArray nodePositions, Vector[] polygonBoundary, int noOfLyyodsIter, int firstCellNodeIndice)** | VoronoiGrid | Creates a voronoi mesh inside a polygon. |
| **Polygonal(MultidimensionalArray nodePositions, VoronoiBoundary boundary, int noOfLyyodsIter, int firstCellNodeIndice)** | VoronoiGrid |  |
| **Rectangle(double[] xTics, double[] yTics)** | VoronoiGrid | Create a regular checkerboard mesh |
| **Rectangle(double width, double height, int numberOfNodes)** | VoronoiGrid | Create a random voronoi mesh inside a rectangle |
# Boundary\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Fields

| Name | Type | Summary |
|---|---|---|
| **FirstCorner** | [MeshCell](#meshcellt-class)\<T\> |  |
| **BoundaryLines** | [BoundaryLine](#boundaryline-class)[] |  |
# BoundaryLine Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing

Base class: [Line](#line-class)


## Properties

| Name | Type | Summary |
|---|---|---|
| **Start** | [Vertex](#vertex-class) |  |
| **End** | [Vertex](#vertex-class) |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Copy()** | [BoundaryLine](#boundaryline-class) |  |
| **Copy([BoundaryLine](#boundaryline-class)[] source)** | [BoundaryLine](#boundaryline-class)[] |  |
| **GetReverse([BoundaryLine](#boundaryline-class) line)** | [BoundaryLine](#boundaryline-class) |  |
| **Length()** | double |  |
| **ToLines(Vector[] polygon)** | [BoundaryLine](#boundaryline-class)[] |  |
# BoundaryTransformation Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing

Base class: [Transformation](#transformation-class)


## Properties

| Name | Type | Summary |
|---|---|---|
| **Matrix** | MultidimensionalArray |  |
| **AffineTransformation** | Vector |  |
## Constructors

| Name | Summary |
|---|---|
| **BoundaryTransformation([BoundaryLine](#boundaryline-class) source, [BoundaryLine](#boundaryline-class) target)** |  |
# ColorPalette Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Lightblue()** | [RGBColor](#rgbcolor-struct) |  |
| **Silver()** | [RGBColor](#rgbcolor-struct) |  |
| **Slategrey()** | [RGBColor](#rgbcolor-struct) |  |
# Corner Struct

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Equals([Corner](#corner-struct) other)** | bool |  |
| **Equals(Object otherObject)** | bool |  |
| **GetHashCode()** | int |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **FirstEdge** | int |  |
| **SecondEdge** | int |  |
# Domain\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Properties

| Name | Type | Summary |
|---|---|---|
| **Mesh** | [IDMesh](#idmesht-class)\<T\> |  |
| **Boundary** | [Boundary](#boundaryt-class)\<T\> |  |
| **CornerNode** | T |  |
| **Cells** | List\<[MeshCell](#meshcellt-class)\<T\>\> |  |
| **Nodes** | List\<T\> |  |
| **CornerNodeIndice** | int |  |
# Edge\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing

Base class: [Line](#line-class)


## Properties

| Name | Type | Summary |
|---|---|---|
| **Twin** | [Edge](#edget-class)\<T\> |  |
| **Cell** | [MeshCell](#meshcellt-class)\<T\> |  |
| **Start** | [Vertex](#vertex-class) |  |
| **End** | [Vertex](#vertex-class) |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **IsBoundary** | bool |  |
| **BoundaryEdgeNumber** | int |  |
# EdgeComparer\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing

Base class: EqualityComparer<[Edge](#edget-class)<T>>


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Equals([Edge](#edget-class)\<T\> x, [Edge](#edget-class)\<T\> y)** | bool |  |
| **GetHashCode([Edge](#edget-class)\<T\> edge)** | int |  |
# ICloneable\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Clone()** | T |  |
# IDMesh\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing

Base class: [Mesh](#mesht-class)<T>


## Methods

| Name | Returns | Summary |
|---|---|---|
| **AddCell([MeshCell](#meshcellt-class)\<T\> cell)** | int |  |
| **AddVertex([Vertex](#vertex-class) vert)** | int |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **Vertices** | List\<[Vertex](#vertex-class)\> |  |
# ILocatable Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Properties

| Name | Type | Summary |
|---|---|---|
| **Position** | Vector |  |
# IMesh\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Properties

| Name | Type | Summary |
|---|---|---|
| **CornerNode** | T |  |
| **CornerNodeIndice** | int |  |
| **Cells** | List\<[MeshCell](#meshcellt-class)\<T\>\> |  |
| **Nodes** | List\<T\> |  |
# InsideCellEnumerator\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Constructors

| Name | Summary |
|---|---|
| **InsideCellEnumerator\<T\>([Domain](#domaint-class)\<T\> mesh)** |  |
| **InsideCellEnumerator\<T\>([Mesh](#mesht-class)\<T\> mesh, [Boundary](#boundaryt-class)\<T\> boundary)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **EnumerateCellsInConcentricCircles()** | IEnumerable\<[MeshCell](#meshcellt-class)\<T\>\> |  |
| **GetFirstCell()** | [MeshCell](#meshcellt-class)\<T\> |  |
| **GetInsideCells([MeshCell](#meshcellt-class)\<T\> cell)** | IEnumerable\<[MeshCell](#meshcellt-class)\<T\>\> |  |
| **SetFirstCell(Vector start)** | void |  |
# Line Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Properties

| Name | Type | Summary |
|---|---|---|
| **Start** | [Vertex](#vertex-class) |  |
| **End** | [Vertex](#vertex-class) |  |
# MappedVoronoiGrid Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Fields

| Name | Type | Summary |
|---|---|---|
| **Result** | VoronoiGrid |  |
| **InputNodesToResultNodes** | ConnectionMap |  |
| **ResultNodesToInputNodes** | ConnectionMap |  |
# MatlabColor Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Constructors

| Name | Summary |
|---|---|
| **MatlabColor([RGBColor](#rgbcolor-struct) color)** |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **color** | string |  |
| **cultureInfo** | CultureInfo |  |
# MatlabColorPalette Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Lightblue()** | [MatlabColor](#matlabcolor-class) |  |
| **Silver()** | [MatlabColor](#matlabcolor-class) |  |
| **Slategrey()** | [MatlabColor](#matlabcolor-class) |  |
# MatlabPlotter Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Plot([Mesh](#mesht-class)\<T\> mesh)** | void |  |
| **Plot([Domain](#domaint-class)\<T\> mesh, string name)** | void |  |
| **Plot([Mesh](#mesht-class)\<T\> mesh, string name)** | void |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **CellColor** | [MatlabColor](#matlabcolor-class) | MatlabColor |
| **NodePlotSettings** | string | https://de.mathworks.com/help/matlab/ref/scatter.html |
| **Path** | string |  |
# Mesh\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Fields

| Name | Type | Summary |
|---|---|---|
| **Cells** | List\<[MeshCell](#meshcellt-class)\<T\>\> |  |
| **Nodes** | List\<T\> |  |
# MeshCell\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Properties

| Name | Type | Summary |
|---|---|---|
| **ID** | int |  |
| **Vertices** | [Vertex](#vertex-class)[] |  |
| **Edges** | [Edge](#edget-class)\<T\>[] |  |
| **IntersectionVertex** | int |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **Type** | [MeshCellType](#meshcelltype-enum) |  |
| **Node** | T |  |
# MeshCellType Enum

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Values

| Name | Summary |
|---|---|
| **Inside** |  |
| **NotDetermined** |  |
| **Outside** |  |
# MeshElementCloner Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Clone(IList\<[MeshCell](#meshcellt-class)\<T\>\> cells)** | [MeshCell](#meshcellt-class)\<T\>[] |  |
| **Clone(List\<[MeshCell](#meshcellt-class)\<T\>\> cells)** | List\<[MeshCell](#meshcellt-class)\<T\>\> |  |
| **Clone([MeshCell](#meshcellt-class)\<T\> cell)** | [MeshCell](#meshcellt-class)\<T\> |  |
| **Clone(T node)** | T |  |
| **Clone(IList\<[Edge](#edget-class)\<T\>\> edges)** | [Edge](#edget-class)\<T\>[] |  |
| **Clone([Edge](#edget-class)\<T\> edge)** | [Edge](#edget-class)\<T\> |  |
| **Clone(IList\<[Vertex](#vertex-class)\> vertices)** | [Vertex](#vertex-class)[] |  |
| **Clone([Vertex](#vertex-class) vertex)** | [Vertex](#vertex-class) |  |
# MeshGenerator\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Constructors

| Name | Summary |
|---|---|
| **MeshGenerator\<T\>([State](#state-class) settings)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Generate(IList\<T\> nodes, [MeshCell](#meshcellt-class)\<T\> firstCorner)** | [Domain](#domaint-class)\<T\> |  |
| **Generate(IList\<T\> nodes, int firstCornerNodeIndice)** | [Domain](#domaint-class)\<T\> |  |
# MeshingAlgorithm Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Methods

| Name | Returns | Summary |
|---|---|---|
| **ComputeMesh(IList\<T\> nodes, [State](#state-class) settings)** | [Domain](#domaint-class)\<T\> |  |
# Node Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Properties

| Name | Type | Summary |
|---|---|---|
| **Position** | Vector |  |
## Constructors

| Name | Summary |
|---|---|
| **Node(VoronoiNode node)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **AsVoronoiNode()** | VoronoiNode |  |
# NodeConnection Struct

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Fields

| Name | Type | Summary |
|---|---|---|
| **Type** | Connection |  |
| **J** | int |  |
# NodeTrackingVoronoiMesher Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing

Base class: [VoronoiMesher](#voronoimeshert-class)<[TrackableNode](#trackablenode-class)>


## Constructors

| Name | Summary |
|---|---|
| **NodeTrackingVoronoiMesher(Settings settings)** |  |
| **NodeTrackingVoronoiMesher(VoronoiBoundary boundary)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateGrid(VoronoiNodes nodes, int firstCornerNodeIndice)** | [MappedVoronoiGrid](#mappedvoronoigrid-class) |  |
# PeriodicMap Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Fields

| Name | Type | Summary |
|---|---|---|
| **PeriodicBoundaryCorrelation** | IDictionary\<int, int\> |  |
| **PeriodicBoundaryTransformations** | IDictionary\<int, [Transformation](#transformation-class)\> |  |
| **PeriodicCornerCorrelation** | IDictionary\<[Corner](#corner-struct), int\> |  |
# PeriodicMapGenerator Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Methods

| Name | Returns | Summary |
|---|---|---|
| **GeneratePeriodicMap([State](#state-class) settings, VoronoiBoundary boundary)** | [PeriodicMap](#periodicmap-class) |  |
# RGBColor Struct

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Fields

| Name | Type | Summary |
|---|---|---|
| **Red** | byte |  |
| **Green** | byte |  |
| **Blue** | byte |  |
# Settings Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Fields

| Name | Type | Summary |
|---|---|---|
| **Boundary** | VoronoiBoundary |  |
| **NumberOfLloydIterations** | int |  |
# State Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Fields

| Name | Type | Summary |
|---|---|---|
| **BoundingBox** | Vector[] |  |
| **Boundary** | Vector[] |  |
| **PeriodicMap** | [PeriodicMap](#periodicmap-class) |  |
| **NumberOfLloydIterations** | int |  |
| **FirstCellNodeIndice** | int |  |
# TrackableNode Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing

Base class: [Node](#node-class)


## Properties

| Name | Type | Summary |
|---|---|---|
| **Type** | [NodeConnection](#nodeconnection-struct) |  |
| **Position** | Vector |  |
## Constructors

| Name | Summary |
|---|---|
| **TrackableNode(VoronoiNode node, int j, Connection type)** |  |
# Transformation Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Properties

| Name | Type | Summary |
|---|---|---|
| **Matrix** | MultidimensionalArray |  |
| **AffineTransformation** | Vector |  |
## Constructors

| Name | Summary |
|---|---|
| **Transformation(int dim)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Combine([Transformation](#transformation-class) a, [Transformation](#transformation-class) b)** | [Transformation](#transformation-class) | Combine a(x) and b(x) to c(x) = a(b(x)) |
| **Transform(Vector vtx)** | Vector |  |
# Vertex Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Properties

| Name | Type | Summary |
|---|---|---|
| **Position** | Vector |  |
| **ID** | int |  |
# VoronoiMesher Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing

Base class: [VoronoiMesher](#voronoimeshert-class)<[Node](#node-class)>


## Constructors

| Name | Summary |
|---|---|
| **VoronoiMesher(Settings settings)** |  |
| **VoronoiMesher(VoronoiBoundary boundary)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateGrid(VoronoiNodes nodes, int firstCornerNodeIndice)** | VoronoiGrid |  |
# VoronoiMesher\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing


## Constructors

| Name | Summary |
|---|---|
| **VoronoiMesher\<T\>(VoronoiBoundary boundary)** |  |
| **VoronoiMesher\<T\>(Settings settings)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateGrid(List\<T\> nodes, int firstCornerNodeIndice)** | VoronoiGrid |  |
# BoundaryConverter Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Converter


## Constructors

| Name | Summary |
|---|---|
| **BoundaryConverter(VoronoiBoundary boundary, [PeriodicMap](#periodicmap-class) periodicMap)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Clear()** | void |  |
| **RegisterBoundaries(Cell cell, List\<[BoundaryFace](#boundaryface-struct)\> tags)** | void |  |
| **RegisterEdgesTo(GridCommons grid)** | void |  |
# BoundaryFace Struct

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Converter


## Fields

| Name | Type | Summary |
|---|---|---|
| **Face** | int |  |
| **BoundaryEdgeNumber** | int |  |
| **ID** | int |  |
| **NeighborID** | int |  |
# Edge Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Converter


## Properties

| Name | Type | Summary |
|---|---|---|
| **CellID** | long |  |
| **NeighCell_GlobalID** | long |  |
## Constructors

| Name | Summary |
|---|---|
| **Edge(int tagIndice, CellFaceTag[] tags, long cellID)** |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **tags** | CellFaceTag[] |  |
# EdgePairer Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Converter


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Clear()** | void |  |
| **SetNeighborCell(int faceID, int tagIndice, CellFaceTag[] tags, long cellID)** | void |  |
# GridConverter\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Converter


## Constructors

| Name | Summary |
|---|---|
| **GridConverter\<T\>(VoronoiBoundary boundary, [PeriodicMap](#periodicmap-class) periodicMap)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **ConvertToVoronoiGrid([IMesh](#imesht-class)\<T\> mesh)** | VoronoiGrid |  |
# IVoronoiNodeCastable Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Converter


## Methods

| Name | Returns | Summary |
|---|---|---|
| **AsVoronoiNode()** | VoronoiNode |  |
# PeriodicBoundaryConverter Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Converter


## Constructors

| Name | Summary |
|---|---|
| **PeriodicBoundaryConverter(VoronoiBoundary boundary, [PeriodicMap](#periodicmap-class) map)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Clear()** | void |  |
| **GetEdgeTagOf(int boundaryEdgeNumber)** | byte |  |
| **RegisterPeriodicBoundariesTo(GridCommons grid)** | void |  |
| **SetPeriodicData(int tagIndice, CellFaceTag[] tags, int boundaryNumber, long globalCellID, int edgeID, int edgeTwinID)** | void |  |
# PeriodicBoundaryConverterMap Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Converter


## Methods

| Name | Returns | Summary |
|---|---|---|
| **GetTransformation(byte edgeTag)** | AffineTrafo |  |
| **IsPeriodicInverse(int boundaryEdgeNumber)** | bool |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **PeriodicTrafos** | IDictionary\<byte, AffineTrafo\> |  |
| **PeriodicInverseMap** | IDictionary\<int, bool\> |  |
# AfterCutEdgeEnumerator Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Properties

| Name | Type | Summary |
|---|---|---|
| **Current** | [Edge](#edget-class)\<T\> |  |
| **System.Collections.IEnumerator.Current** | Object |  |
| **Cell** | [MeshCell](#meshcellt-class)\<T\> |  |
## Constructors

| Name | Summary |
|---|---|
| **AfterCutEdgeEnumerator([Edge](#edget-class)\<T\>[] Edges, [Edge](#edget-class)\<T\> StartEdge)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Dispose()** | void |  |
| **MoveNext()** | bool |  |
| **Reset()** | void |  |
# BoundaryLineEnumerator Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter

Base class: [CountingEnumerator](#countingenumeratort-class)<[BoundaryLine](#boundaryline-class)>


## Properties

| Name | Type | Summary |
|---|---|---|
| **Counter** | int |  |
| **Current** | [BoundaryLine](#boundaryline-class) |  |
## Constructors

| Name | Summary |
|---|---|
| **BoundaryLineEnumerator(IEnumerator\<[BoundaryLine](#boundaryline-class)\> enumerator, int Length)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **GetEnumerator(Vector[] polygon)** | [BoundaryLineEnumerator](#boundarylineenumerator-class) |  |
| **GetEnumerator([BoundaryLine](#boundaryline-class)[] polygon)** | [BoundaryLineEnumerator](#boundarylineenumerator-class) |  |
| **LineIndex()** | [CyclicInterval](#cyclicinterval-class) |  |
# Cutter\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Methods

| Name | Returns | Summary |
|---|---|---|
| **CutOut([IDMesh](#idmesht-class)\<T\> mesh, [Boundary](#boundaryt-class)\<T\> boundary)** | void |  |
# CutterState\<TEdge\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Reset()** | void |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **ActiveEdge** | TEdge |  |
| **Case** | [IntersectionCase](#intersectioncase-enum) |  |
| **AlphaCut** | double |  |
| **ActiveLine** | [BoundaryLine](#boundaryline-class) |  |
# Divider\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Constructors

| Name | Summary |
|---|---|
| **Divider\<T\>([Domain](#domaint-class)\<T\> mesh)** |  |
| **Divider\<T\>([Mesh](#mesht-class)\<T\> mesh, [Boundary](#boundaryt-class)\<T\> boundary)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **GetFirst([BoundaryLine](#boundaryline-class) boundaryLine)** | [MeshCell](#meshcellt-class)\<T\> |  |
| **RemoveOutsideCells()** | void |  |
# FirstCutInfo Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Fields

| Name | Type | Summary |
|---|---|---|
| **linesFirstCell** | List\<[BoundaryLine](#boundaryline-class)\> |  |
| **firstCellCutRidge** | [Edge](#edget-class)\<T\> |  |
| **CutCase** | [IntersectionCase](#intersectioncase-enum) |  |
# IntersectionCase Enum

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Values

| Name | Summary |
|---|---|
| **NotIntersecting** |  |
| **InMiddle** |  |
| **EndOfLine** |  |
| **EndOfEdge** |  |
| **EndOfEdgeAndLine** |  |
| **StartOfLine** |  |
# LineIntersect Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Find([Line](#line-class) edge, [Line](#line-class) line, ref [IntersectionCase](#intersectioncase-enum) intersectionCase, out double alpha)** | bool |  |
| **FindFirst([Line](#line-class) edge, [Line](#line-class) line, ref [IntersectionCase](#intersectioncase-enum) intersectionCase, out double alpha)** | bool |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **accuracy** | double |  |
# MeshIntersecter\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Constructors

| Name | Summary |
|---|---|
| **MeshIntersecter\<T\>([IDMesh](#idmesht-class)\<T\> idMesh)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **AddEdge([Edge](#edget-class)\<T\> edge, [CyclicInterval](#cyclicinterval-class) boundaryCount)** | void |  |
| **AddLineSegment([Edge](#edget-class)\<T\> edge, double alpha, [CyclicInterval](#cyclicinterval-class) boundaryCount)** | [Edge](#edget-class)\<T\> |  |
| **CloseMesh([Edge](#edget-class)\<T\> firstCutEdge, [CyclicInterval](#cyclicinterval-class) boundaryCount)** | void |  |
| **CloseMesh(List\<[BoundaryLine](#boundaryline-class)\> lines, [Edge](#edget-class)\<T\> firstCutEdge, [CyclicInterval](#cyclicinterval-class) boundaryCount)** | void |  |
| **DivideEdge([Edge](#edget-class)\<T\> edge, double alpha, out [Edge](#edget-class)\<T\> newEdge)** | [Vertex](#vertex-class) |  |
| **FirstCut([Edge](#edget-class)\<T\> edge, double alpha)** | [Edge](#edget-class)\<T\> |  |
| **GetAfterCutEdgeEnumerator([Edge](#edget-class)\<T\>[] edges, [Edge](#edget-class)\<T\> edge)** | AfterCutEdgeEnumerator |  |
| **GetConnectedEdgeEnum([Edge](#edget-class)\<T\> edge)** | IEnumerator\<[Edge](#edget-class)\<T\>\> |  |
| **GetFirstEnumerator([MeshCell](#meshcellt-class)\<T\> first)** | IEnumerator\<[Edge](#edget-class)\<T\>\> |  |
| **GetNeighborFromEdgeNeighbor([Edge](#edget-class)\<T\> edge)** | IEnumerator\<[Edge](#edget-class)\<T\>\> |  |
| **GetNeighborFromLineDirection([Edge](#edget-class)\<T\> edge, [BoundaryLine](#boundaryline-class) line)** | AfterCutEdgeEnumerator |  |
| **Subdivide([Edge](#edget-class)\<T\> edge, List\<[BoundaryLine](#boundaryline-class)\> lines, double alpha, [CyclicInterval](#cyclicinterval-class) boundaryCount)** | [Edge](#edget-class)\<T\> |  |
| **SubdivideWithoutNewVertex([Edge](#edget-class)\<T\> edge, List\<[BoundaryLine](#boundaryline-class)\> lines, [CyclicInterval](#cyclicinterval-class) boundaryCount)** | [Edge](#edget-class)\<T\> |  |
| **VertexCut([Edge](#edget-class)\<T\> edge, double alphaCut)** | void |  |
# MeshMethods Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateBoundaryEdge([Vertex](#vertex-class)[] vertices, [MeshCell](#meshcellt-class)\<T\> cell, [MeshCell](#meshcellt-class)\<T\> neighborCell, out [Edge](#edget-class)\<T\>[] ridges, out [Edge](#edget-class)\<T\>[] twinEdges, [CyclicInterval](#cyclicinterval-class) boundaryCount)** | void |  |
| **GetNeighbour([Edge](#edget-class)\<T\> ridge)** | [MeshCell](#meshcellt-class)\<T\> |  |
| **InsertEdgesAndVertices([Edge](#edget-class)\<T\>[] additionalEdges)** | void |  |
| **InsertEdgesAndVertices([Edge](#edget-class)\<T\>[] newEdge, [Edge](#edget-class)\<T\>[] newNeighborEdges)** | void |  |
# MultiNeighRidgesAfterCutEnum Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Properties

| Name | Type | Summary |
|---|---|---|
| **Current** | [Edge](#edget-class)\<T\> |  |
| **System.Collections.IEnumerator.Current** | Object |  |
## Constructors

| Name | Summary |
|---|---|
| **MultiNeighRidgesAfterCutEnum(IList\<[Edge](#edget-class)\<T\>\> edges, IList\<int\> blockInFirstRun)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Dispose()** | void |  |
| **MoveNext()** | bool |  |
| **Reset()** | void |  |
# OnEdgeCutter\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.Cutter


## Constructors

| Name | Summary |
|---|---|
| **OnEdgeCutter\<T\>([MeshIntersecter](#meshintersectert-class)\<T\> meshIntersecter, [BoundaryLineEnumerator](#boundarylineenumerator-class) boundary)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **CutOut(IEnumerator\<[Edge](#edget-class)\<T\>\> edgeEnum, [Edge](#edget-class)\<T\> outerEdge, [CutterState](#cutterstatetedge-class)\<[Edge](#edget-class)\<T\>\> state)** | (IEnumerator\<[Edge](#edget-class)\<T\>\>, [IntersectionCase](#intersectioncase-enum)) |  |
# ArrayEnumerator\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Properties

| Name | Type | Summary |
|---|---|---|
| **Current** | T |  |
| **System.Collections.IEnumerator.Current** | Object |  |
## Constructors

| Name | Summary |
|---|---|
| **ArrayEnumerator\<T\>(IList\<T\> array)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Dispose()** | void |  |
| **MoveNext()** | bool |  |
| **Reset()** | void |  |
# ArrayMap\<TValue\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Properties

| Name | Type | Summary |
|---|---|---|
| **Capacity** | int |  |
| **Keys** | ICollection\<int\> |  |
| **Values** | ICollection\<TValue\> |  |
| **Count** | int |  |
| **IsReadOnly** | bool |  |
| **Item** | TValue |  |
## Constructors

| Name | Summary |
|---|---|
| **ArrayMap\<TValue\>(int capacity)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Add(KeyValuePair\<int, TValue\> item)** | void |  |
| **Add(int key, TValue value)** | void |  |
| **Clear()** | void |  |
| **Contains(KeyValuePair\<int, TValue\> item)** | bool |  |
| **ContainsKey(int key)** | bool |  |
| **CopyTo(KeyValuePair\<int, TValue\>[] array, int arrayIndex)** | void |  |
| **GetEnumerator()** | IEnumerator\<KeyValuePair\<int, TValue\>\> |  |
| **Remove(int key)** | bool |  |
| **Remove(KeyValuePair\<int, TValue\> item)** | bool |  |
| **TryGetValue(int key, out TValue value)** | bool |  |
# ArrayMethods Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Methods

| Name | Returns | Summary |
|---|---|---|
| **GetReverseOrderArray(IList\<S\> list)** | S[] |  |
# Convolution\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Constructors

| Name | Summary |
|---|---|
| **Convolution\<T\>(IEnumerable\<T\> enumerable)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **GetEnumerator()** | IEnumerator\<[Pair](#pairt-struct)\<T\>\> |  |
# ConvolutionEnumerator\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Properties

| Name | Type | Summary |
|---|---|---|
| **System.Collections.Generic.IEnumerator\<BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures.Pair\<T\>\>.Current** | [Pair](#pairt-struct)\<T\> |  |
| **currentPair** | [Pair](#pairt-struct)\<T\> |  |
| **System.Collections.IEnumerator.Current** | Object |  |
## Constructors

| Name | Summary |
|---|---|
| **ConvolutionEnumerator\<T\>(IEnumerator\<T\> enumerator)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Dispose()** | void |  |
| **MoveNext()** | bool |  |
| **Reset()** | void |  |
# CountingEnumerable Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Wrap(IEnumerable\<T\> enumerable)** | IEnumerable\<(int i, T value)\> |  |
# CountingEnumerator\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures

Wrapper arround IEnumerator object that counts the enumerated objects

## Properties

| Name | Type | Summary |
|---|---|---|
| **Counter** | int |  |
| **Current** | T |  |
| **System.Collections.IEnumerator.Current** | Object |  |
## Constructors

| Name | Summary |
|---|---|
| **CountingEnumerator\<T\>(IEnumerator\<T\> Enumerator)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Dispose()** | void |  |
| **MoveNext()** | bool |  |
| **Reset()** | void |  |
# CyclicInterval Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Constructors

| Name | Summary |
|---|---|
| **CyclicInterval(int start, int end, int index)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Current()** | int |  |
| **Next()** | void |  |
| **Previous()** | void |  |
# LinkedListDictionary\<TKey, TValue\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Properties

| Name | Type | Summary |
|---|---|---|
| **Keys** | ICollection\<TKey\> |  |
| **Values** | ICollection\<TValue\> |  |
| **Count** | int |  |
| **IsReadOnly** | bool |  |
| **Item** | TValue |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Add(KeyValuePair\<TKey, TValue\> item)** | void |  |
| **Add(TKey key, TValue value)** | void |  |
| **Clear()** | void |  |
| **Contains(KeyValuePair\<TKey, TValue\> item)** | bool |  |
| **ContainsKey(TKey key)** | bool |  |
| **CopyTo(KeyValuePair\<TKey, TValue\>[] array, int arrayIndex)** | void |  |
| **GetEnumerator()** | IEnumerator\<KeyValuePair\<TKey, TValue\>\> |  |
| **Remove(TKey key)** | bool |  |
| **Remove(KeyValuePair\<TKey, TValue\> item)** | bool |  |
| **TryGetValue(TKey key, out TValue value)** | bool |  |
# Pair\<T\> Struct

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Fields

| Name | Type | Summary |
|---|---|---|
| **Current** | T |  |
| **Previous** | T |  |
# ReverseEnumerator\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.DataStructures


## Properties

| Name | Type | Summary |
|---|---|---|
| **Current** | T |  |
| **System.Collections.IEnumerator.Current** | Object |  |
## Constructors

| Name | Summary |
|---|---|
| **ReverseEnumerator\<T\>(IList\<T\> array)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Dispose()** | void |  |
| **MoveNext()** | bool |  |
| **Reset()** | void |  |
# MICHDelaunayCell\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.MICHMesher

Base class: TriangulationCell<[MICHVertex](#michvertext-class)<T>, [MICHDelaunayCell](#michdelaunaycellt-class)<T>>


## Properties

| Name | Type | Summary |
|---|---|---|
| **Circumcenter** | [Vertex](#vertex-class) |  |
| **Adjacency** | [MICHDelaunayCell](#michdelaunaycellt-class)\<T\>[] |  |
| **Vertices** | [MICHVertex](#michvertext-class)\<T\>[] |  |
| **Normal** | double[] |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Clear()** | void |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **ID** | int |  |
| **done** | bool |  |
# MICHVertex\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.MICHMesher


## Properties

| Name | Type | Summary |
|---|---|---|
| **Position** | double[] |  |
## Constructors

| Name | Summary |
|---|---|
| **MICHVertex\<T\>(Vector position, T node)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Clear()** | void |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **Node** | T |  |
| **ID** | int |  |
# MICMesher\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.MICHMesher


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Create(IList\<[MICHVertex](#michvertext-class)\<T\>\> startNodes)** | [IDMesh](#idmesht-class)\<T\> |  |
# MIConvexHullMeshGenerator Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.MICHMesher


## Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateMesh(IList\<T\> nodes)** | [IDMesh](#idmesht-class)\<T\> |  |
# VariableCell\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.MICHMesher

Base class: [MeshCell](#meshcellt-class)<T>


## Properties

| Name | Type | Summary |
|---|---|---|
| **ID** | int |  |
| **Vertices** | [Vertex](#vertex-class)[] |  |
| **Edges** | [Edge](#edget-class)\<T\>[] |  |
| **IntersectionVertex** | int |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Init()** | void |  |
| **Insert([Edge](#edget-class)\<T\> a)** | void |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **boundary** | bool |  |
# BoundaryCellMerger\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Link([MeshCell](#meshcellt-class)\<T\> source, int sourceEdgeIndice, [MeshCell](#meshcellt-class)\<T\> target, int targetEdgeIndice)** | void |  |
| **Merge([MeshCell](#meshcellt-class)\<T\> source, int sourceEdgeIndice, [MeshCell](#meshcellt-class)\<T\> target, int targetEdgeIndice)** | void |  |
| **MergeAtBoundary(IList\<([MeshCell](#meshcellt-class)\<T\> cell, bool)\> source, IList\<([MeshCell](#meshcellt-class)\<T\> cell, bool)\> target, IList\<(int sourceEdgeIndice, int targetEdgeIndice, bool glue)\> glueMap)** | void |  |
# BoundaryEdgeEnumerator\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Methods

| Name | Returns | Summary |
|---|---|---|
| **GetFirstEdgeOfBoundaryNegative([MeshCell](#meshcellt-class)\<T\> cornerCell)** | [Edge](#edget-class)\<T\> |  |
| **GetFirstEdgeOfBoundaryPositive([MeshCell](#meshcellt-class)\<T\> cornerCell)** | [Edge](#edget-class)\<T\> |  |
| **NegativeEdgeRotationOfCellAfter([Edge](#edget-class)\<T\> first, int offset)** | CyclicArray\<[Edge](#edget-class)\<T\>\> |  |
| **NegativeRotationOfBoundaryEdgesBeginningWith([Edge](#edget-class)\<T\> first, int offset)** | IEnumerable\<[Edge](#edget-class)\<T\>\> |  |
| **PositiveEdgeRotationOfCellAfter([Edge](#edget-class)\<T\> first, int offset)** | CyclicArray\<[Edge](#edget-class)\<T\>\> |  |
| **PositiveRotationOfBoundaryEdgesBeginningWith([Edge](#edget-class)\<T\> first, int offset)** | IEnumerable\<[Edge](#edget-class)\<T\>\> |  |
# BoundaryElementEnumerator\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **BoundaryElementEnumerator\<T\>([Domain](#domaint-class)\<T\> mesh)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **CycleCells()** | IEnumerable\<[MeshCell](#meshcellt-class)\<T\>\> |  |
| **CycleEdges()** | IEnumerable\<[Edge](#edget-class)\<T\>\> |  |
| **FollowBoundaryEdges([MeshCell](#meshcellt-class)\<T\> cell)** | IEnumerable\<[Edge](#edget-class)\<T\>\> |  |
| **FollowBoundaryEdges([Edge](#edget-class)\<T\> edge)** | IEnumerable\<[Edge](#edget-class)\<T\>\> |  |
# BoundaryNodeMirrorer\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **BoundaryNodeMirrorer\<T\>([PeriodicMap](#periodicmap-class) map)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **CloneAndMirrorNodesOf(IEnumerable\<[Edge](#edget-class)\<T\>\> edges)** | List\<T\> |  |
# BoundaryRecomposer\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **BoundaryRecomposer\<T\>([PeriodicMap](#periodicmap-class) map)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **RecomposePeriodicEdges([Domain](#domaint-class)\<T\> mesh, IEnumerable\<[Edge](#edget-class)\<T\>\> periodicEdges)** | void |  |
# CellDetacher\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **CellDetacher\<T\>([Domain](#domaint-class)\<T\> mesh, [PeriodicMap](#periodicmap-class) map)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **DetachCells(IList\<([MeshCell](#meshcellt-class)\<T\>, bool)\> cells, int boundaryEdgeNumber, int pairedBoundaryEdgeNumber)** | void |  |
| **MoveBoundary(IList\<([MeshCell](#meshcellt-class)\<T\>, bool)\> cells, int boundaryEdgeNumber, int pairedBoundaryEdgeNumber)** | void |  |
# CellPairCollecter\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **CellPairCollecter\<T\>([PeriodicMap](#periodicmap-class) map)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **FollowBoundaryAndCollectCandidates(IEnumerable\<[Edge](#edget-class)\<T\>\> periodicEdges)** | [CellPairCollection](#cellpaircollectiont-class)\<T\> |  |
# CellPairCollection\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Methods

| Name | Returns | Summary |
|---|---|---|
| **AddInnerSplitCell([MeshCell](#meshcellt-class)\<T\> cell, int boundaryEdgeNumber)** | void |  |
| **AddInnerUnsplitCell([MeshCell](#meshcellt-class)\<T\> cell, int boundaryEdgeNumber)** | void |  |
| **AddOuterSplitCell([MeshCell](#meshcellt-class)\<T\> cell, int boundaryEdgeNumber)** | void |  |
| **AddOuterUnsplitCell([MeshCell](#meshcellt-class)\<T\> cell, int boundaryEdgeNumber)** | void |  |
| **GetCollectedEdgeComboPairs([PeriodicMap](#periodicmap-class) map)** | IEnumerable\<[Pair](#pairt-struct)\<EdgeCombo\>\> |  |
| **GetCollectedEdgeCombos()** | EdgeCombo[] |  |
| **TryGetEdgeComboOf(int boundaryNumber, out EdgeCombo edgeCombo)** | bool |  |
| **TryGetOuterCells(int boundaryEdgeNumber, out List\<([MeshCell](#meshcellt-class)\<T\>, bool)\> cells)** | bool |  |
# CornerCleaner Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **CornerCleaner(int corners)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **RemoveAlreadyDealtWithCornerCellMergePairsFrom(EdgeCombo edge)** | void |  |
# Crossing Struct

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Fields

| Name | Type | Summary |
|---|---|---|
| **First** | [Edge](#edget-class)\<T\> |  |
| **Second** | [Edge](#edget-class)\<T\> |  |
| **Third** | [Edge](#edget-class)\<T\> |  |
# CrossingFinder Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Properties

| Name | Type | Summary |
|---|---|---|
| **Visited** | Stack\<[Edge](#edget-class)\<T\>\> |  |
| **Crossing** | Crossing |  |
## Constructors

| Name | Summary |
|---|---|
| **CrossingFinder([Edge](#edget-class)\<T\> edge)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **MoveForwardAndCheckForCrossing()** | bool |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **map** | [PeriodicMap](#periodicmap-class) |  |
# EdgeCombo Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **EdgeCombo(int edgeNumber)** |  |
## Fields

| Name | Type | Summary |
|---|---|---|
| **EdgeNumber** | int |  |
| **Inner** | List\<([MeshCell](#meshcellt-class)\<T\> cell, bool isSplit)\> |  |
| **Outer** | List\<([MeshCell](#meshcellt-class)\<T\> cell, bool isSplit)\> |  |
| **GlueMap** | List\<(int outerEdge, int innerEdge, bool glue)\> |  |
# IndiceEdge Struct

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Fields

| Name | Type | Summary |
|---|---|---|
| **Edge** | [Edge](#edget-class)\<T\> |  |
| **Indice** | int |  |
# MeshEdgeDivider\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **MeshEdgeDivider\<T\>([IDMesh](#idmesht-class)\<T\> mesh)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **DivideBoundary(IEnumerable\<([MeshCell](#meshcellt-class)\<T\>, bool)\> cells)** | void |  |
| **DivideBoundary([MeshCell](#meshcellt-class)\<T\> first, [MeshCell](#meshcellt-class)\<T\> last)** | void |  |
# NodeLocation Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Methods

| Name | Returns | Summary |
|---|---|---|
| **NodeIsOnRightSideOfEdge(T Node, [Edge](#edget-class)\<T\> edge)** | bool |  |
# PeriodicBoundaryHandler\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Properties

| Name | Type | Summary |
|---|---|---|
| **ContainsPeriodicBoundaries** | bool |  |
## Constructors

| Name | Summary |
|---|---|
| **PeriodicBoundaryHandler\<T\>([PeriodicMap](#periodicmap-class) map)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **CloneNodesAlongPeriodicBoundaries([Domain](#domaint-class)\<T\> mesh)** | IList\<T\> |  |
| **RecomposePeriodicEdges([Domain](#domaint-class)\<T\> mesh)** | void |  |
# PeriodicCornerBoundaryAssigner\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **PeriodicCornerBoundaryAssigner\<T\>([PeriodicMap](#periodicmap-class) map)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **AssignBoundariesOfPeriodicCorners(IEnumerable\<[Edge](#edget-class)\<T\>\> periodicEdges, [Corner](#corner-struct) periodicCorner)** | void |  |
# PeriodicCornerBoundaryIdentifier\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Constructors

| Name | Summary |
|---|---|
| **PeriodicCornerBoundaryIdentifier\<T\>([PeriodicMap](#periodicmap-class) map)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **FindEdges([MeshCell](#meshcellt-class)\<T\> cornerCell)** | (Stack\<[Edge](#edget-class)\<T\>\>, [Corner](#corner-struct)) |  |
# Position Enum

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Values

| Name | Summary |
|---|---|
| **left** |  |
| **right** |  |
| **leftUnsplit** |  |
| **rightUnsplit** |  |
# TwinEdgeComparer\<T\> Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler

Base class: EqualityComparer<[Edge](#edget-class)<T>>


## Methods

| Name | Returns | Summary |
|---|---|---|
| **Equals([Edge](#edget-class)\<T\> x, [Edge](#edget-class)\<T\> y)** | bool |  |
| **GetHashCode([Edge](#edget-class)\<T\> edge)** | int |  |
# Welder Class

Namespace: BoSSS.Foundation.Grid.Voronoi.Meshing.PeriodicBoundaryHandler


## Methods

| Name | Returns | Summary |
|---|---|---|
| **TrySourceFirstWeldEdges(LinkedListNode\<[Edge](#edget-class)\<T\>\> source, LinkedListNode\<[Edge](#edget-class)\<T\>\> target)** | void |  |
| **TryTargetFirstWeldEdges(LinkedListNode\<[Edge](#edget-class)\<T\>\> source, LinkedListNode\<[Edge](#edget-class)\<T\>\> target)** | void |  |
