Chisels are small scripts that extend NoDrop with programmable event analysis.

Instead of building custom monitoring tools from scratch, you can write a Chisel to process system events captured by NoDrop and extract useful information such as statistics, logs, or security insights.

NoDrop Chisels are written in Lua, making them lightweight, easy to write, and fast to execute.

### Running a Chisel

A Chisel can be loaded when starting NoDrop:
```shell
nodrop start /path/to/script.lua
```
Once loaded, the Lua script will receive events from NoDrop and execute user-defined logic.

### Relationship to Sysdig Chisels

The design of NoDrop Chisels is inspired by the scripting model used in Sysdig.

Similar to Sysdig:

Chisels are written in Lua
Scripts process events as they are captured
Event fields can be accessed from Lua
Users can write custom monitoring logic without modifying NoDrop itself

This approach makes it easy for users familiar with Sysdig to quickly adopt NoDrop.

### Learn More

This page only provides a brief overview of Chisels.

To learn how to use and write Chisels, see:

- [Chisels User Guide](https://github.com/PKU-ASAL/NoDrop/wiki/Chisels-User-Guide)
- [How to Write a Chisel](https://github.com/PKU-ASAL/NoDrop/wiki/Writing-a-NoDrop-Chisel,-a-Tutorial)
- [Chisel API Reference Manual](https://github.com/PKU-ASAL/NoDrop/wiki/NoDrop-Chisel-API-Reference-Manual)
