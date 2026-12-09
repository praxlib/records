# praxlib records

praxlib is a public map of which methods are used in which fields, and for which problems, under one shared list of methods.

This repository is the map itself. Every record is a plain file.

## Status

Setup. The map holds 14 methods, 10 problems, 12 sources and 30 lines. Its tree of fields has 20 entries so far.

Every line was written by an AI run. None has yet been checked against its source by anyone else. Treat all of it as a draft.

## What a record is

| Record | What it holds |
|---|---|
| Method | One method under one shared name, with a one-sentence description in plain words |
| Problem | What is given and what is wanted |
| Field | A field of study, taken from a public list |
| Source | The paper, package or guide a line rests on |
| Line | One statement, such as "this method is used for this problem in this field" or "this field calls the method by this name" |

Every line names its source and the place in it. Who wrote it, when, what has checked it and its earlier wordings are being added.

## How the files are laid out

One file for each record, in a folder for its kind: `methods`, `problems`, `fields`, `sources` and `lines`.

Every record has a permanent id, a short code that never changes, and its file is named by it. An id looks like `m-4k7q2x`, which is an example and not a real record. The first letter gives the kind. The rest says nothing about the record, because names change and ids do not. `ids.txt` lists every id ever given, so that none is given twice.

The files call a line a "claim". It is the same thing.

## What praxlib does not do

- It does not explain how a method works. It links to places that do.
- It does not say whether a method will work for your problem.
- It does not rank methods, names or fields.

An empty spot in the map is not a finding. It may only mean that nobody has looked.

## What is not here yet

- **The sources' own words.** Each line names its source and the place in it. The passage itself is not stored yet.
- **A licence.** None is set. Until one is, assume no right to reuse.
- **A way to contribute.** It opens once there is a way to check and correct what people add.

## How it is built

The code, the checks and the roadmap are in [praxlib/site](https://github.com/praxlib/site).
