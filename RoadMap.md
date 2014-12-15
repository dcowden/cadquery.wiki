
Currently, CQ has a reasonable base feature set, but there is a lot of work left to do! This page lists some of the future work needed.

# Architecture Changes

## Next Version OCE Based 
The current version of CQ is based on a FreeCAD backend, because that was easier to get started with. But FreeCAD imposes a number of limitations. Some of these include flakey behavor, a fairly slow release schedule, and no direct access to the OpenCascade layer.  FreeCAD is itself based on OpenCascade, so the next major version should be based directly on OpenCascade.  To stay with python, the closest we can get is https://github.com/tpaviot/oce and pythonOCC.

## Stand Alone GUI
Using FreeCAD as a backend, we are able to easily build a FreeCAD module that provides a GUI for CQ.  That's ( https://github.com/jmwright/cadquery-freecad-module).  But we want to go further, providing a stand-alone GUI.  In fact, pythonOCC should make this fairly easy, as there are example viewers already available.

## Separate Selector model from feature tree. 
Today's CQ implementation uses a simple stack to provide a powerful selector model. This model, combined with a fluent API, makes writing code much simpler.  The stack, however, has proven insufficient to model the feature tree of the part, and has resulted in very hard to understand code and behavior.

What's needed is a separate notion of a feature tree in addition to the selector stack.  It is analogous to the way that jQuery selects against an HTML DOM-- we need both a tree, which respresents the geometric features that are created, and a way to select them.

One scenario that create this need is the ability to select features created in the most recent operation, rather than all of the features for the resulting solid.  This is a common need-- for example to select the face I've just created, while ignoring all of the other faces that were already there an unchanged.  This can be done only if we can differentiate which features were available in various versions of the solid as it was created.



