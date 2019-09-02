## Introduction

I built this code generator because I couldn't find anything that would generate whatever code I wanted the way that I wanted. Even now, more than fifteen years later, most of the generators you will find are only able to output very specific files for very specific uses. This generator, on the other hand, should be thought of more as text generator than just a code generator.

To be honest, though, there is a downside.  To take advantage of code generation, you will have to learn what is something like a markup/programming language.  The plus side is that the "language" is pretty small.

Here are the first tier, core tags:

* text
* config variable
* if-elseif-else
* foreach
* file

The second tier tags are:

* custom code block
* first-else
* type convert
* tab [settings, marker, stop]
* variable block
* counter

The third tier (i.e. rarely used) tags are:

* decrement counter
* outer context (and eval)

And finally, the totally optional text formatting tags:

* camel case
* first letter to lower case

The first tier tags are the ones that you will absolutely have to use to get started creating templates.  The second tier tags will give you much more control over the code generation.  You may never need the the third tier or optional tags.

The basic documentation for each tag can be found in the java doc files that are included in the release doc.zip file.  This wiki will have try to explain the higher-level concepts about using the tags to build templates.  The examples will let you see working usage of most, if not all, of the tags that you can modify and regenerate to see things change.
