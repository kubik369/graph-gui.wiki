Every command appends an appropriate message (success, failure, relevant information) to the TextArea present under the panel. 

* Save (String) _filename_ : Saves current graph to the file named _filename_, or _filename_.graph if _filename_ does not have said extension.
* Load (String) _filename_ : Loads graph from file named _filename_, or _filename_.graph if _filename_ does not have said extension.
*  Add Vertex (optional (double) _x_ (double) _y_) : Adds a new vertex to the graph. If no coordinates are given, vertices are added in a grid-like fashion spaced out on the panel. Otherwise it adds a new vertex to the graph with the given coordinates.
* Add Edge (int) _from_ (int) _to_ : Adds an edge from the vertex with id _from_ to vertex with id _to_.
* Select Vertex (int) _vertexId_ : Selects the vertex with id _vertexId_.
* Select Edge (int) _from_ (int) _to_) : Selects edge with originId _from_ and destinationId _to_.
* Edit Vertex (int) _vertexId_ (int) _value_: Sets the value of vertex with id _vertexId_ to _value_.
* Edit Vertex (int) _vertexId_ (String) _color_: Sets the color of vertex with id _vertexId_ to _color_.
* Edit Edge (int) _from_ (int) _to_ (int) _value_: Sets the value of edge with oridingId _from_ and destinationId _to_ to _value_.
* Edit Edge (int) _from_ (int) _to_ (String) _color_: Sets the color of edge with oridingId _from_ and destinationId _to_ to _color_.
* Remove Vertex (int) _vertexId_ : Removes the vertex with id _vertexId_.
* Remove Edge (int) _from_ (int) _to_ : Removes edge with originId _from_ and destinationId _to_.
* Move (int) _vertexId_ (double) _x_ (double) _y_) : Moves vertex with id vertexId _vertexId_ to new coordinates (_x_, _y_).
* Deselect Edge : Deselects currently selected edge
* Deselect Vertex : Deselects currently selected vertex
* Run : Runs controller.runGraphAlgorithm().
* Dialog: Runs controller.runDialog().
* Exit : Exits the application.
* Help : Displays help alert.