Welcome to **NoDrop**! Nodrop is a provenance collector which addresses the “data integrity vs. efficiency dilemma” without introducing significant extra overhead.If this is your first time trying to use NoDrop, then you've come to the right place.
## Install
First, if you haven't already, you'll need to [install sysdig](https://github.com/PKU-ASAL/NoDrop/wiki/How-to-Install-NoDrop-from-the-Source-Code).
## Running NoDrop
After installing NoDrop, you can start monitoring processes using the nodrop command-line interface.

NoDrop runs a kernel module and a user-space monitor that captures system events and optionally processes them with Lua scripts (Chisels).

### Start NoDrop
To start NoDrop monitoring:
```shell
nodrop start
```
By default, NoDrop runs without any analysis script and simply prepares the monitoring environment.

You can also start NoDrop with a Lua script (Chisel):
```shell
nodrop start /path/to/script.lua
```
In this mode, captured events will be processed by the provided Lua script.

### Stop NoDrop
To stop NoDrop monitoring:
```shell
nodrop stop
```
This will:

- Stop event monitoring
- Terminate the user-space monitor

### Next Steps

Once NoDrop is running, you can:

- Learn how to use NoDrop in the [User Guide](https://github.com/PKU-ASAL/NoDrop/wiki/NoDrop-User-Guide)
- Explore real-world usage examples
- Write custom analysis scripts using [Chisels](https://github.com/PKU-ASAL/NoDrop/wiki/Chisels-User-Guide)
