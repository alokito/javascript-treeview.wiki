Hello Gentlepeople! Welcome to the javascript-treeview wiki!

This is intended to be a rewrite of [Java Treeview](http://jtreeview.sourceforge.net/), itself a rewrite of the original Treeview by Mike Eisen.

# Motiviation

* Java Treeview was written over 20 years ago and is beginning to show its age. It's increasingly difficult to get it running on multiple platforms. In particular it is increasingly difficult to run Java/Swing applications on Mac in a way that comply with Gatekeeper and other modern security features.
* There is a longstanding unmet need to share visualizations via the web. The Java applet has long been disabled due to security concerns, and there is no successor in the Java world.
* The Javascript world has moved forward, introducing Typescript as a way to code with type safety, and Electron as a platform to deploy desktop applications. 
The time has come for another rewrite.

# Vision

* Despite the name, Javascript Treeview should be written in Typescript and transpiled to Javascript.
* Javascript TreeView should be able to open the same files as Java TreeView. We can even use the .jtv extension (see how I did that?)
* In addition to a desktop application, we should make web components available that make it easy to embed treeview visualizations in webpages.

