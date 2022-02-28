# Basics

We'll look first at the files in `sst/elements/ariel/frontend/pin3`.

Ariel has a parameter called `arieltool`. The error message for this is "The arieltool parameter specifying which PIN tool to run was not specified" (`pin3frontend.cc`). This implies that the pintool (what memtrace would call a client) can be changed by changing the Ariel configuration.

We do not typically specify this parameter, so there must be a way for SST to pick a default pintool. The location of the default is not specified in the macro declaring this parameter (`pin3frontend.h`). It is instead provided in the `.cc` file. The default is `tool_path`, which is `ARIEL_TOOL_DIR/fesimple.so` (`.dylib` on mac).

# Pin Client - Current

We want to extend Ariel to capture more information from the program trace. First off, what does the pin client capture?

