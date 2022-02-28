# Basics

We'll look first at the files in `sst/elements/ariel/frontend/pin3`.

Ariel has a parameter called `arieltool`. The error message for this is "The arieltool parameter specifying which PIN tool to run was not specified" (`pin3frontend.cc`). This implies that the pintool (what memtrace would call a client) can be changed by changing the Ariel configuration.

We do not typically specify this parameter, so there must be a way for SST to pick a default pintool. The location of the default is not specified in the macro declaring this parameter (`pin3frontend.h`). It is instead provided in the `.cc` file. The default is `tool_path`, which is set to `ARIEL_TOOL_DIR/fesimple.so` (`.dylib` on mac).

`ARIEL_TOOL_DIR` is defined in the makefile as `$(libexecdir)`. This is a standard variable defined by the [Makefile manual](https://www.gnu.org/prep/standards/html_node/Directory-Variables.html) as:

> The directory for installing executable programs to be run by other programs rather than by users. This directory should normally be /usr/local/libexec, but write it as $(exec_prefix)/libexec. (If you are using Autoconf, write it as ‘@libexecdir@’.)
>
>The definition of ‘libexecdir’ is the same for all packages, so you should install your data in a subdirectory thereof. Most packages install their data under $(libexecdir)/package-name/, possibly within additional subdirectories thereof, such as $(libexecdir)/package-name/machine/version.

As I installed in a custom directory, this directory is located at `~/morrigan/install/libexec/`. The `fesimple.so` frontend is located there.

What files are in fesimple.so? Judging by the Makefile, the only input file is `fesimple.cc`. This file includes pin.H so this appears to be the pintool file we want.

# Pin Client - Current

We want to extend Ariel to capture more information from the program trace. First off, what does the pin client capture? The file `fesimple.cc` is over 1911 lines long and appears to capture much more information that just memory info. 


# ArielCore 

Looking at `arielcore.cc`.

The `coreQ` holds `ArielEvent`s. Various functions push to this queue, all of which are dispatched by `refillQueue`. This reads from a tunnel between the pintool and the SST component, called `tunnel`. It reads into a variable `ac` (for ArielCommand). 

It looks for ac.command == ARIEL_START_INSTRUCTION. When it sees this, the next commands should be a number of ARIEL_PERFORM_READ and ARIEL_PERFORM_WRITE instructions, followed by ARIEL_END_INSTRUCTION.  This seems a reasonable place to add another type of instruction. We could put all call/ret instructions here, and add a new "createXEvent" function to handle them. 

So, how do we get those instructions on the tunnel?

This is passed in to the constructor. 

# ArielCPU

Looking at `arielcpu.cc`.

This file gets the tunnel from fesimple. It then passes the tunnel to each ArielCore. It seems to be the same tunnel. Need to investigate if all the traced threads just push all their info to this one tunnel, and if there is anyway to figure out where the transactions came from. 

This file creates all the cores, one ArielCore each, and passes in the tunnel.

# Back to fesimple

fesimple.cc writes to the tunnel. 

InstrumentTrace loops over every basic block and if it ends in a call instruction, instruments it to call ariel_stack_call for each one. It pushes this information to arielStack[thr]. Similar for returns. 

For writing to the tunnel, the function InstrumentInstruction is used. For memory operations, an appropriate callback is used, e.g. WriteInstructionReadOnly. For all other instructions, the WriteNoOp function is used as a callback. 

So, that's where we'd have to start. 

# Plan

We need a conditional branch vector (CBRV). 

## Option 1: Send CBRV Information over the Tunnel

In fesimple.cc, extend `InstrumentInstruction` to also capture information about call 

## Option 2: Reverse engineer the instruction pointers though a map of the basic block extents and knowledge of where each conditional branch is. This might be faster, but will require more engineering. 
