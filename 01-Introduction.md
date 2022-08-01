## Introduction

I built this code generator because I couldn't find anything that would generate whatever code I wanted the way that I wanted. Even now, more than seventeen years later, most of the generators you will find are only able to output very specific files for very specific uses. This generator, on the other hand, should be thought of more as text generator than just a code generator.

To be honest, though, there is a downside.  To take advantage of code generation, you will have to learn what is something like a markup/programming language.  The silver lining is that the "language" is pretty small.

### Template markup tags

This is a quick listing of the tags to give you an idea what order you might want to focus on them.  I've divided them into tiers from "always used" to "maybe?".

Here are the first tier, core tags:

* header
* text
* file
* "config value" (the only tag that uses a config value name instead of a tag name like the rest of the tags)
* forEach
* file
* if-elseif-else

The second tier tags are:

* customCode
* first-else
* typeConvert
* tabSettings
* tabMarker
* tabStop
* variable block
* counter
* counterVariable
* include

The third tier (i.e. rarely used) tags are:

* --counter (decrement)
* ++counter (increment)
* outerContext 
* outerContextEval

And finally, the totally optional text formatting tags:

* camelCase
* firstLetterToLowerCase

The first tier tags are the ones that you will absolutely have to use to get started creating templates.  The second tier tags will give you much more control over the code generation.  You may never need the the third tier or optional tags.

The basic documentation for each tag can be found in the javadoc files that are included in the release *_javadoc.zip file.  This wiki will try to explain the higher-level concepts about using the tags to build templates.  The examples will let you see working usage of most, if not all, of the tags that you can modify and regenerate to see things change.


### Config file

The generator requires two inputs: the template files and their matching config values file.  One is meaningless without the other.  The config values have multiple aspects: some are directly substituted into the template output, some serve as flag values to control generation, and overall, the config values have a structure that mimics what they are describing.  For example, a config value file describing a database will have table nodes, the table nodes will have column nodes and the column nodes will have flags such as "isPrimaryKey" and sub-nodes like "foreignKey" that describe relationships to other tables.  An API config will have function nodes, function nodes will have parameter nodes, etc.


### A note on diff'ing

By diff'ing, I mean using a diff tool to compare files to see what changes have been made.  While I use it for all of my work-flow, it makes template editing, in particular, much easier and safer.  I've been using Beyond Compare (https://scootersoftware.com) since about 2002 and I swear by it.  It is an excellent diff tool and it works on Linux, Windows and Mac.

If you look at one of the config values files in the examples you will notice that I put the output path in a value under "global".  Then you can use it in your file tag's destDir attribute like this:

<%file template=ddl.template filename="<%root.global.databaseName%>.ddl" destDir="<%root.global.outputPath%>/ddl" %>

This lets you send the generated output to any directory you want, not just the current directory.  I always generate to a separate location and then diff that tree against my "work" tree.  I would highly recommend that you also do this, especially when you are changing the templates.  There are plenty of ways to cause the generation to fail in the middle of a file and if you are generating over the top of your working code directly, you can loose un-checked-in changes.  Once you've stabilized your templates, then you can switch to generating directly in your work folders if you desire.
