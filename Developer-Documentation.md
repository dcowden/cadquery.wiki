# Editing CQ 2 Feature Tree Test Cases

This section describes some basic test cases for how CQ would work when Feature trees are implemented

## Use Case 1-- Cylinder with hole in it

# Future Ideas

Based on PM conversations with Dave we're a ways from getting serious about a GUI, but I wanted to capture these thoughts somewhere.

**UI**
* Full featured editor capabilities (syntax highlighting, auto-indent, auto-complete, etc). Sublime Text could be a good model for this feature set.
  * Could this be done with a plugin to PyCharm where the solid is rendered in a new tab? https://plugins.jetbrains.com/pycharm
* Good syntax error highlighting. Closely tied to the item above, but could be integrated into the editor, or just be a separate status pane.
* Tight integration between the code window and 3D view. If you click on a feature, edge, etc, the corresponding code would be highlighted and vice versa. It would also be nice to get a context sensitive menu in the 3D view to tell the GUI to generate certain code for you for things like fillets.
* Common keys such as F5 to render? This would keep it similar to OpenSCAD and several IDEs that use that key to compile/build the code.
* "New Project" menu item for generating the directory structure and stub in files for a project. I outlined a possible project directory structure on the OpenSCAD forums. http://forum.openscad.org/OpenSCAD-Usage-Standards-td7774.html
* Integrated support for a parameters file that all parts and assemblies within a project can reference. Closely tied to the item above.
* Workplane visualization.
* Integration with ParametricParts.com.
* Integration with version control systems such as git, Mercurial and SVN.
* Support for themes. Just having both a light and a dark theme would help.
* Collaborative real-time editing. This could be done using something like Screenhero instead of making it a feature.
* Light weight and real-time preview of the changes the code is making to the 3D model(s).
* 3D mouse support: http://www.3dconnexion.com/products/spacenavigator.html
* BOM auto-generation

**3D Functionality**
* Ability to easily handle exploded assemblies (could be done in straight Python code too)
* Interference detection and highlighting between assembly parts
* Hole mis-alignment detection and highlighting between assembly parts

**2D Functionality**
* Easily generated drawings that update automatically when the assemblies are changed
* Separate "record" from "display" (LaTex style). This would allow drawing information to be embedded in the CadQuery file so that drawings could be auto-generated.
  * Record = Doesn't assume manufacturing: tolerance, material selection, etc. If the user meets these specs, it will do what the designer says.
    * Overall - Material, heat treat, etc
    * Feature - Tolerances
    * Template - Title block display information
* LaTex uses an imported template. You have to write the template first.
  * Has built-in language commands
* Internationalization could be supported
* Meta data should show that code was auto generated