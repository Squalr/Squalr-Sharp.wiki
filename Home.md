I'll just give a super brief overview of how this works while I try and get the wiki together.

Here is a (**very** crude, perhaps slightly inaccurate) image of the architecture. Just follow the different colors for the different use cases:

![Architecture](http://i.imgur.com/n8Zb5as.png)

### Purple - Engine:
Exposes the following APIs:
- Input: Access to user input (mouse, controller, keyboard)
- Graphics: To be used for graphics injection. Right now only DirectX injection kinda works, but even then it needs a lot of work.
- Managed object resolver: Resolves the addresses of .NET or (in the future) Java objects in an external process.
- OS Adapter: Abstraction layer over the Operating System, allowing for a standardized interface to read/write memory and whatnot.
- Processes: Access to processes running on the system (ie opening a process and whatnot)
- Thread Speed Hook: Not implemented yet, going to be a speed hack
- Random Library Hook: Not implemented yet, going to be an unrandomizer
- Architecture: Assembler/disassembler

### Blue - Scripts:

The scripting engine provides an adapter over the engine for more convenient functions when scripting.

### Green - Standalone tools:

Small wrappers over components of the engine to provide small useful tools


### Red - Scanning:

The flow of scanning goes like this:

1. A prefilter reduces search space. Most memory is constant, so we chunk it up, loop over them in the background and hash them to see if they have ever changed.

2. Scanners request the current snapshot from the Snapshot Manager. If none is there, one will be created based on the state of the current prefilter.

3. Results are displayed after a scan.

4. Additional scans can be performed, or results can be added to the Project Explorer.