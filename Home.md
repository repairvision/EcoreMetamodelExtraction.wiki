# Mapping of Java Types to an EMF Ecore Metamodel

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

Java:
~~~
public interface A {
… 
}
~~~

Ecore:
* Interfaces do not have a visibility. They are represented in Ecore as abstract classes.
~~~
abstract class A { interface }
{
…
}
~~~

## Abstract classes:

Java:
~~~ 
public/protective/private abstract class A {
…
}
~~~

Ecore: 
~~~
abstract class A
{
…
}
~~~

## Enum

Java:
~~~ 
public enum A {
a,
b;
}
~~~ 

Ecore: 
* The constants of an enum in Ecore have a literal keyword
~~~ 
enum A { serializable }
{
literal a;
literal b;
}
~~~ 

## Methods

Java:
~~~ 
public void isFieldArrayCorrect() {
…
}
~~~ 

Ecore:
* Ecore has no representation of the return value of a method. They also don't have a visibility modifier.
~~~ 
operation isFieldArrayCorrect();
~~~ 

## Attributes

Java:
~~~ 
public/protected/private int uselessTestVar = 5;
~~~ 

Ecore:
* Attributes have no visibility in Ecore.
~~~ 
attribute uselessTestVar : ecore::EInt[1];
~~~ 
