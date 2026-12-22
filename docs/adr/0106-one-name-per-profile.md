# 0106. One name per profile

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

A profile has two names: the name of its file, such as `iphone_15_pro`, which every call uses, and a `name` inside it, such as `iPhone 15 Pro`. 0027 says a custom profile cannot reuse a built-in name, but a custom file with the name of a built-in one silently takes its place. Inside a file, a lens written twice under one name keeps only the last one, without an error.

## Decision

The name of the file is the only name of a profile. It is unique among the built-in and the custom profiles together. A custom file with the name of a built-in one is not loaded, and is listed as broken with a message that asks to rename it.

The text inside the file becomes `maker` and `model`, such as `Apple` and `iPhone 15 Pro`. It says which hardware the profile describes, so two profiles may have the same, such as a built-in phone and a changed copy of it.

A name written twice in one object of a file, such as two lenses or two captures with one name, is an error when the file is loaded.

This replaces the sentence of 0098 that deleting a custom profile brings back the built-in one of that name.

## Consequences

A name always means the same profile, whichever folder it is in. Reading a file has to look at the JSON before pydantic does, because pydantic keeps the last of two equal keys.
