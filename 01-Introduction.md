## Introduction

I built this code generator because I couldn't find anything that would generate whatever code I wanted the way that I wanted. Even now, more than fifteen years later, most of the generators you will find are only able to output very specific files for very specific uses. This generator, on the other hand, should be thought of more as text generator than just a code generator.

To be honest, though, there is a downside.  To take advantage of code generation, you will have to learn what is something like a markup/programming language.  The silver lining is that the "language" is pretty small.

### Template markup tags

Here are the first tier, core tags:

* header
* text
* config variable
* foreach
* file
* if-elseif-else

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

The basic documentation for each tag can be found in the javadoc files that are included in the release doc.zip file.  This wiki will try to explain the higher-level concepts about using the tags to build templates.  The examples will let you see working usage of most, if not all, of the tags that you can modify and regenerate to see things change.


### Config file

The generator requires two iputs: the template files and their matching config values file.  One is meaningless without the other.  The config values have multiple aspects: some are directly substituted into the template output, some serve as flag values to control generation, and overall, the config values have a structure that mimics what they are describing.  For example, a config value file describing a database will have table nodes, the table nodes will have column nodes and the column nodes will have flags such as "isPrimaryKey" and sub-nodes like "foreignKey" that describe relationships to other tables.  An API config will have function nodes, function nodes will have parameter nodes, etc.

