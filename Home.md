# Mapping of Java Type Definitions to EMF Ecore Metamodel Definitions

The Ecore metamodel examples are documented using the textual concrete syntax of [OCLinEcore](https://wiki.eclipse.org/OCL/OCLinEcore). For installation in Eclipse ([Modeling Tools](https://www.eclipse.org/downloads/packages/release/2022-12/r/eclipse-modeling-tools)) go to menu: Help -> Eclipse Marketplace ... -> search and install Eclipse OCL. After restarting Eclipse, an *.ecore file can be opened by right click -> Open With -> OCLinEcore Editor.
 
## Java Class:

Java:
~~~
public/protected/private class A {
}
~~~

Ecore:
* EClasses do not have a visibilty.
~~~
class A {
}
~~~

## Java Interface:

TODO...