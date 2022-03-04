# Installation

Each plugin should be provided with an installation file, e.g.,
*install.ogs* in the *Example Plugin*. This script will make the plugin
functions available in the *OriginC* workspace after installation.

In the example file, the plugin is supposed to be structured like the
main package, with a main script file in the top-level directory and
helper files in the *headers* sub-directory. First, all old files
contained in the current or previous version of the plugin are removed
from the *Code Builder Workspace* to prevent double loading of files and
classes. Afterwards, all files contained in the current version of the
package are referenced in the *User Autoload* folder and compiled and
linked. This procedure makes the plugin methods available at every run
of *OriginPro*.
