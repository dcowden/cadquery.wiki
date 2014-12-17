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

# Feature Ids
It would be highly useful if you could tag any feature you create with an ID, and then later limit selectors to that feature. for example consider this:

       r = Workplane("XY").circle(2.0).extrude(2.0,featureId="myCylinder")  \      
            .faces(">Z").circle(0.5).cut(-1.0,featureId="MyHole")

# Select by parent id

    .faces('featureID')  #select a feature by ID
    .faces('featureType')  #select all the features of type
    .faces('parentID.*')  #select all child faces of the parent