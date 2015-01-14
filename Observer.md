A Behavorial Pattern

## Synonyms
* Dependents
* Publish-subscribe
* Listener (maybe?)

## Problem
A monolithic application does not behave well when you need some monitoring, graphing or anything that needs to be updated on some state change

## Intent
So, the intent of the pattern is to define a one-to-many dependency so when one object changes its state, all its dependents get notified and possibly update themselves.

## Entities
The main entities enrolled in this patterns are:
* Subject (Observable) - The keeper of the data. It delegates something to the Observers whenever its state change in some manner.
* Observer - Register itself with the Subject when created and gets notified whenever it changes.

![http://sourcemaking.com/design_patterns](http://sourcemaking.com/files/v2/content/patterns/Observer-2x.png)

## Applicability
* Whenever a change in an object implies in a change of objects that you have no direct control of.
* Whenever an abstraction has dependent aspects.
* Whenever an object should be able to notify other objects whitout making any assumptions about who they are.

## References

*Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides. 1995. Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley Longman Publishing Co., Inc., Boston, MA, USA.*

*http://sourcemaking.com/design_patterns/observer*