Before jumping in to Javascript TreeView, let us refresh our memory on Java Treeview.

# Startup of LinkedViewApp

The main entrypoint is the LinkedViewApp class. This does the following
* The plugins directory is scanned (defaults to <code base>+"plugins")
* Registration is suggested, if appropriate
* If a file is specified it is loaded view LinkedViewFrame.loadFileSetNW()
* If an export is specified, the export is created and the app closes
* Otherwise a new window is displayed

That is kind of it for app startup. The LinkedViewFrame handles loading of the FileSet and provides the data to the plugins.

## LinkedViewFrame FileSet Loading

Fileset loading is handled separately for Knn vs regular filesets. 
* loadFileSet will load FileSet into a TVModel, potentially deep copying a ConfigNode
* There is an elaborate TVModelLoader2 class to handle the progress bars during loading
* loadKnnModel is similar, but relies on a subclass of TVModelLoader2 to create a KnnModel which extends TVModel and implements DataModel

After the DataModel is set,
* extractors are defined to generate urls for gene and array links
* selection objects are set up to manage gene and array selections
* the views are populated according to the configNode. If there are no views specified, a Dendroview is added.

## MainPanel interface

Plugins provide PluginFactory classes which expose a restorePlugin method that returns a MainPanel. MainPanels expose the following functionality
* populate analysis, settings and export menus
* scroll to indicated arrays and genes
* export
* expected to implement JComponent (will be cast to JComponent later)

There is a special MainPanel called LinkedPanel which ecapsulates multiple MainPanels and also 
* allows the MainPanels to be "popped out" into their own windows. 
* allows additional MainPanels to be added via Analysis menu
* delegates populating the Settings and Export menu to the loaded plugins

# Dendroview Plugin

The most familiar interface to most users is actually provided by the Dendroview plugin.

