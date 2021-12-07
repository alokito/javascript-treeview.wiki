Before jumping in to Javascript TreeView, let us refresh our memory on Java Treeview.

# Startup of LinkedViewApp

The main entrypoint is the LinkedViewApp class. This does the following
* The plugins directory is scanned (defaults to <code base>+"plugins")
* Registration is suggested, if appropriate
* If a file is specified it is loaded view LinkedViewFrame.loadFileSetNW()
* If an export is specified, the export is created and the app closes
* Otherwise a new window is displayed

That is kind of it for app startup. The LinkedViewFrame handles loading of the FileSet and provides the data to the plugins.
