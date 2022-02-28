# Basics

We'll look first at the files in `sst/elements/ariel/frontend/pin3`.

Ariel has a parameter called `arieltool`. The error message for this is "The arieltool parameter specifying which PIN tool to run was not specified" (`pin3frontend.cc`). This implies that the pintool (what memtrace would call a client) can be changed by changing the Ariel configuration.

We do not typically specify this parameter, so there must be a way for SST to pick a default pintool. The location of the default is not specified in the macro declaring this parameter (`pin3frontend.h`). It is instead provided in the `.cc` file. The default is `tool_path`, which is set to `ARIEL_TOOL_DIR/fesimple.so` (`.dylib` on mac).

`ARIEL_TOOL_DIR` is defined in the makefile as `$(libexecdir)`. This is a standard variable defined by the [Makefile manual](https://www.gnu.org/prep/standards/html_node/Directory-Variables.html) as:

> The directory for installing executable programs to be run by other programs rather than by users. This directory should normally be /usr/local/libexec, but write it as $(exec_prefix)/libexec. (If you are using Autoconf, write it as ‘@libexecdir@’.)
>
>The definition of ‘libexecdir’ is the same for all packages, so you should install your data in a subdirectory thereof. Most packages install their data under $(libexecdir)/package-name/, possibly within additional subdirectories thereof, such as $(libexecdir)/package-name/machine/version.

As I installed in a custom directory, this directory is located at `~/morrigan/install/libexec/`. 

# Pin Client - Current

We want to extend Ariel to capture more information from the program trace. First off, what does the pin client capture?

