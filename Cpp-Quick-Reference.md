
Class NGT::Index
================

## Member Functions

### Index(NGT::Property &property)
Construct the index object for the index specified with the NGT::Property.

___property___   
Specify the index properties.

### Index(const std::string &indexPath)
Open the specified index.

___indexPath___   
Specify an existing index path.

### size_t append(std::vector\<TYPE\> &object)
Append the specified object at the end of the index repository. Not build the index for the object. The function createIndex() below should be called to build the index after appending objects with this function. Float, double and uint8_t are available for the TYPE.

___Returns___   
ID for the appended object.

### size_t insert(std::vector\<TYPE\> &object)
Insert the specified object into the index repository. Not build the index for the object. The function createIndex() below should be called to build the index after inserting objects with this function. Float, double and uint8_t are available for the TYPE.

___Returns___   
ID for the inserted object.

### void createIndex(size_t numThreads)
Build the index for the objects that have been inserted by using the function insert.

___numThreads___  
Specify the number of threads to build the index.

### void saveIndex(const std::string indexPath)
Save the index.

___indexPath___   
Specify the path of the created index to be saved.

### void search(SearchQuery &searchQuery)
Search the nearest objects with the specified query.

___searchQuery___   
Specify a query to search.

Class NGT::Property
================

Define the index property.

## Member Variables

___int dimension___   
The dimensionality of the inserted object.

___int16_t edgeSizeForCreation___   
The initial number of edges for each node.

___DistanceType distanceType___   
The distance function for the objects.
- __DistanceTypeL1__: L1 distance
- __DistanceTypeL2__: L2 distance (default)
- __DistanceTypeAngle__: Angle distance
- __DistanceTypeNormalizedAngle__: Normalized angle distance. The specified data are automatically normalized to be appended to the index.
- __DistanceTypeCosine__: Cosine similarity
- __DistanceTypeNormalizedCosine__: Normalized cosine similarity. The specified data are automatically normalized to be appended to the index.
- __DistanceTypeHamming__: Hamming distance
- __DistanceTypeJaccard__: Jaccard distance

___ObjectSpace::ObjectType objectType___   
The data type of the objects.
- __Float__: 4 byte floating point number
- __Uint8__: 1 byte unsigned integer


Class NGT::SearchQuery
=====================
Define the search query to search.

## Member Functions

### SearchQuery(std::vector\<TYPE\> &query)
Construct the search query object including the specified query object. 

___query___   
Specify the query. Float, double and uint8_t are available for _TYPE_.

### void setResults(ObjectDistances *results)

Specify an object that is stored search results. 

### void setSize(size_t size)

Specify the number of resultant search objects.

### void setEpsilon(float epsilon)

Specify epsilon that defines an explored search range.


Class NGT::ObjectDistance
==========================
A pair of an object ID and a distance to a query.

## Member Variables

___uint32_t id___   

___float distance___   

Class NGT::ObjectDistances
==========================
A vector container of object IDs with distances. This class inherits vector\<ObjectDistance\>.


Class NGT::GraphOptimizer
=========================
Construct an optimized graph from the specified graph.

## Member Variables

___numOfOutgoingEdges___   
The number of outgoing edges for each node of an optimized graph.

___numOfIncomingEdges___   
The number of incoming edges for each node of an optimized graph.


## Member Functions

### execute(const string &optimizedGraph, const string &inputGraph)
Construct an optimized graph from the specified graph.

_optimizedGraph_   
Specify the path of the optimized graph to be saved.

_inputGraph_   
Specify the path of the existing graph.


