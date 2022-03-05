# _Extending_ Spectral Analysis with OriginC

**Last Update:** 13.09.2021 (v1.2.0)

The _OriginC Spectral Analysis_ package can easily be extended in
functionality by installing plugin packages to _OriginPro_. The [GitHub
repository](https://github.com/sfadschm/OriginC-Spectral-Analysis) of
the project holds an exemplary plugin in the _src_ directory. A packaged
version is also provided with the releases in the _build_ directory.

Plugins should be installable in the same way as the main package. I.e.,
they should be provided as _OriginPro_ packages in the `opx` format.

## File Structure

In principle, the file and folder structure of the plugin project is up
to the developer if all references are defined correctly. For packaging,
it is however more than useful to have all script files enclosed in a
single parent directory named as the plugin itself.

As all source files will be copied to the _User File Folder_ during
install, not providing a parent directory will create a mess and can
espacially lead to problems with ambiguous `include` calls.

## Referencing

When referencing methods or functions of the main package, the relative
path from the plugin directory must be given. E.g., if the plugin
resides in its own folder _Example Plugin_, the main project can be 
included like this:

    #include "..\Spectral Analysis\headers\lang.h"

## Building

After creating the plugin files, the plugin can be packaged via the
_OriginPro Package Manager_ in the _Tools_ menu. Pay attention to
include the whole source file folder and not only the included files to
keep the file structure alive. The _Example Plugin_ package provided
with the main package can be opened as a starting point. In the _after
installation_ dialog, the install script of the plugin should be
executed.

## Installation

Each plugin should be provided with an installation file, e.g.,
`install.ogs` in the _Example Plugin_. This script will make the plugin
functions available in the _OriginC_ workspace after installation.

In the example file, the plugin is supposed to be structured like the
main package, with a main script file in the top-level directory and
helper files in the _headers_ sub-directory. First, all old files
contained in the current or previous version of the plugin are removed
from the _Code Builder Workspace_ to prevent double loading of files and
classes. Afterwards, all files contained in the current version of the
package are referenced in the _User Autoload_ folder and compiled and
linked. This procedure makes the plugin methods available at every start
of an _OriginPro_ instance.

***

Copyright (c) 2017-2022 Alexander Schmitz-Wunderlich, University of Duisburg-Essen.
