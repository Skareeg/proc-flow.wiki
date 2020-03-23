# NodeGraphs

## What is a NodeGraph

A nodegraph is a collection of instances of nodes that are connected together to compute zero or many outputs from zero or many inputs. These inputs and outputs can be any data type that Proc Flow supports, including image data, vertex data, and audio. The nodegraph itself acts as a node template and can you can create instances of the nodegraph in other nodegraphs.

### What is a NodeGraph Template

A nodegraph template is simply a nodegraph that you save to a library. The nodegraph defines the functionality of the would be node instance.

### What is a NodeGraph Instance

A nodegraph instance is an instance of a node template that you create in another nodegraph.

### What are NodeGraph Versions

Nodegraph templates are actually versioned, and you can create a new version of a nodegraph that will be saved separately alongside the previous version. This allows you to make breaking changes to your nodes functionality that would otherwise cause other nodegraphs using it to stop working. If you know that a change will break another node, simply save as a new version to keep the old nodes working while allowing yourself to extend the functionality of the old node. Simple instance the new nodegraph version instead of the old one.

## How are NodeGraph Templates Structured

Nodegraph templates are stored in a folder of their name, with a "node.json" file inside of it. This file describes some basic information about the nodegraph including the name, the author, and the nodegraph latest version.

### Versions of a NodeGraph Template

The folders within a nodegraph template folder are numbers representing the version of the nodegraph template, and a new one is created whenever you save a nodegraph template as a new version.
