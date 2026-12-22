# 0112. Taken names are refused

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Every object in a Blender file has a unique name. Creating a second object called `cam` makes `cam.001`, and no tool checks this. Names are the only way callers refer to objects, so the next call that names `cam` edits, moves or renders the first one, without an error, and a record names an object nobody chose.

## Decision

Creating a camera, a light or any other object with a name that is already taken in the scene is an error that names the existing object and its type. Nothing is created. The caller picks another name, or edits or deletes the existing object.

The check is made in Blender, in the same call that creates the object, so another client cannot take the name in between. An object that is imported with its parts (0023) is checked by the name of its new parent; its parts keep the names of the file.

Replacing the existing object was rejected because it deletes without asking. Keeping the name Blender gives was rejected because it is the cause of the problem.

## Consequences

A name always means the object that was created under it. A script that runs twice has to delete or rename what the first run made.
