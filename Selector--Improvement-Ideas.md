# Philosophy

CadQuery selectors are inspired by jQuery selectors.  The concepts are nearly the same-- only with jQuery you are querying an HTML document, and in CadQuery you are querying a feature tree.

Before writing cadQuery selectors, it is good to have a look at how they work in jQuery. Its been an incredibly easy to use, powerful, and flexible approach:

http://api.jquery.com/category/selectors/


# Selector Chaining
You should be able to chain selectors, similar to how you can do it with jQuery:
    
     Workplane("XY").box(1,2,3).faces(">Z <X >Y" ) # s

# Ordinal selectors
You should be able to select the nth object in a collection, rather than the first or last, like:

    .faces('>>Z')  #maximize to the next face
    .faces('<<Z')  #minimize to the next face
    .faces('n>Z')  #maximize to the nth face
    .faces('n<Z')  #minimize to the nth face


# interior of
would take a container: a closed wire, face, or solid, and return things interior or exterior to that container.
      >[somecontainer]< # next inner thing
      >>[somecontainer]<< # innermost thing

# exterior of
     <[somecontainer]> # next outer thing
     <<[somecontainer]>> # outermost thing

# Compass Selector
would select things based on the cardinal directions (N,W,E,S,NW...)
could take an optional plane-like argument (default is the nearest plane-like parent)
directions relative to the coordinate system of that argument (i.e. N is always in the direction of (1, 0) in local coordinates.
think this would look something like ".NW"
read this to mean "north-west-most thing"
so it' really a short-hand for "maximize in the direction of"

# nearest to (solid / point / plane / edge)
sometimes you just need to pick an arbitrary object and get the nearest things to it.
will be useful for models based on skeletal geometry -- i.e. where the model is constructed from a series of reference planes.
will also be needed in situations where there's simply no other way to select what you want -- i.e. all the selectors return no matches or multiple matches, and no combination reliably gets you just the thing you want.

# member of
for a vertex, the faces and edges it's a part of
for an edge or face, the solids it's part of
for a solid, perhaps the larger group or assembly it belongs to.

# siblings / neighbors
i.e., for a vertex, the other vertices along the same edges / faces / wires it composes
for an edge, the other edges along the same face it composes
for a face, the other faces adjacent to it in the same solid

# Feature Ids
It would be highly useful if you could tag any feature you create with an ID, and then later limit selectors to that feature. for example consider this:

       r = Workplane("XY").circle(2.0).extrude(2.0,featureId="myCylinder")  \      
            .faces(">Z").circle(0.5).cut(-1.0,featureId="MyHole")

# Select by parent id

    .faces('featureID')  #select a feature by ID
    .faces('featureType')  #select all the features of type
    .faces('parentID.*')  #select all child faces of the parent