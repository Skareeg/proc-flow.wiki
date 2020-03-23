# Libraries and the File System

## What is a Library

A library is, for all intents and purposes, the various nodegraphs that you can refer to in other nodegraphs. Libraries can have dependencies on one another so that the node graphs within them can refer to the functionality that they provide, much like a programming library.

A library has an Name, Version, Author, and list of Dependencies that are found in the root folder of the library the "lib.json" file.

## Where are these Libraries

The user created libraries will typically go into your Documents/ProcFlow/Libraries directory. Note that the default base nodegraphs that come with ProcFlow will be located where your ProcFlow application is.

## How is "lib.json" structured

The file "lib.json" is a simple json object that holds the name of the library, what version of library structure the library takes, the author of the library, and the list of libraries that the current one depends on. When ProcFlow starts it looks for this file in every folder in the Documents/ProcFlow/Libraries path.

The fields of the root JSON object are as follows:

```json
{
    "name": "name-of-library",
    "author": "your-user-name",
    "version": 1.0,
    "dependencies": [
        "library1",
        "library2",
        "leave-as-empty-array-for-no-dependencies",
    ]
}
```

## Library NodeGraph Templates

The nodegraph templates within a library are found in named folders recursively anywhere within the library's directory. ProcFlow will search for folders containing a "node.json" file. This directory represents the entire nodegraph template.

## TODO
