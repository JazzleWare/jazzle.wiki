#Introduction
A "yield container", or YC for short, is a node containing a yield expression.
a yield container could either be a "simple" container, or a "non-simple" one; either way, it can have an array of "container elements".

#Container elements
A container element, or contelem, is either:
* a statement without a yield expression
* a yield container
* a yield expression
container elements are treated much like a statement while emitting.
 
#Simple Containers
A simple container is a YC whose children are not yield containers. a yield expression, if any, is always the last
container element they may contain.

#Non-simple Containers
A non-simple container is a YC whose children are other yield containers.

#State range
