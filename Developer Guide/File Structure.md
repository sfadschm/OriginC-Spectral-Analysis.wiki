# File Structure

In principle, the file and folder structure of the plugin project is up
to the developer if all references are defined correctly. For packaging,
it is however more than useful to have all script files enclosed in a
single parent directory named as the plugin itself.

As all source files will be copied to the *User File Folder* during
install, not providing a parent directory will create a mess and could
lead to problems with ambiguous *include* calls.
