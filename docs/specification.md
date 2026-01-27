---
sidebar_position: 1
slug: /
---

# Specification

`HSS` stands for `Hierarchical String Syntax` and is really just that - a general-purpose
and highly simplistic notation to define string-based key-value-pairs in a hierarchical manner
without any interpretation of said strings whatsoever. Besides of maps, lists are also
supported.

The main idea behind this simplicity is that instead of needlessly adding mental ballast by
enforcing quotes around strings which again leads to the requirement of escaping special
characters, or to automatically interpret strings like `true` as a boolean and values like
`5.5` as a number, all values remain as plain strings to be then run through a parser of choice
separately. I will be using it with
[ComponentMarkup](https://github.com/BlvckBytes/ComponentMarkup), both for markup
as well as for expressions, decided based on key-suffixes.

## Indentation

In order to reduce visual noise, indentation marks hierarchy, opposite to additional
control-characters as used in - for example - JSON (`{}` and `[]`). One level of indentation
is made up of exactly two spaces, no exception. While going with a single space would be
easier to reason about in some cases, it definitely decreases readability.

## Strings

Since all keys and all leaf-node values are strings, there is absolutely no need to quote
or escape, which highly increases readability and user-friendliness. In total, there are three types of strings, as follows.

Those used as keys, which may not contain spaces, colons or linebreaks and must not start
with a dash, as that notation is reserved for list-items; otherwise, keys are not restricted.

```
myKey:
another_key:
yet-another-key:
```

Then, there are single-line values, which cannot contain linebreaks but also are not
otherwise restricted.

```
myKey: my single line string-value
```

Last but not least, there are multiline string-values, which are marked by including the
pipe `|` as a first character, followed by an immediate linebreak.
All following lines which are indented one level deeper than the bearing key or dash
will be collected into the value, including the line-separating newline-character
itself; the indentation which is used to mark subsequent lines as still belonging to the
multiline string are trimmed automatically.

```
myKey: |
  This string-value may span
  multiple lines.

myList:
  - Single-line string-value
  - |
    Yet another value that spans
    multiple lines.
```

When parsing multiline strings, their type will be remembered in the AST such that, even if the
value does not contain a newline, it will be once again serialized as a multiline value, thereby
making a parse/dump-cycle remain idempotent.

Due to the already established convention of this language abstaining from interpreting data, this
also holds true for the `\n`-sequence. When serializing from an AST-node, if it contains newlines,
the value will automatically be elevated to a multiline string, as there is no other way of
preserving this information. A plain, literal `\n` in a single-line string will not emit a
linebreak character into the parsed input, by design.

## Maps

A map corresponds keys to values, where keys are always strings and values can be one of the
following: string, map, list. Each key may only occur once, no matter its casing. The top level
scope of a file is always a map itself.

A map corresponds string-keys to string-values, as follows

```
first: This is my first string.
second: This is my second string.
```

Next up, the value of a map may also be yet another map, marked by said value being indented
one level deeper than the bearing key.

```
myMap:
  first: This is my first string.
  second: This is my second string.
```

Last but not least, the value of a mapping may be a list, with one list-item per line, having
each item indented one level deeper than the bearing key.

```
myMap:
  - My first item
  - My second item
```

## Lists

Lists represent collections of values, where each item resides on a separate line and is
marked by a preceding dash `-`. They cannot be placed directly into the top level scope of
a file and must always be the value of either a map's key, or another list.

```
myList:
  - This is my first item.
  - This is my second item.
```

Next to simple strings, the value of one such list-item may also be a map, being indented
one level deeper than the bearing dash.

```
myList:
  -
    myMap:
      first: This is my first string.
      second: This is my second string.
```

Last but not least, a list-item may also contain yet another list, being once again indented
one level deeper than the bearing dash.

```
myList:
  -
    - My sub-list's first item
    - My sub-list's second item
```

## Comments

Comments are not merely used to let the editor of the file make important mental notes or for
the developer of the software using this syntax for configuration-files to explain details of
their options, but also represent a first-class node-type that is treated with just as
much importance as all other entities of the language. This way, they can be used to convey
meta-information and, most importantly, persist a parse/dump-cycle.

A comment always occupies a whole line, no exceptions; we do not support trailing comments,
seeing how they serve very little to no purpose but add needless complexity to the parser.

There are a few well-defined spots at which comments may be appended, each supporting multiple
comments, one per line.

Comments above the key of a mapping are attached to said key.

```
# This comment is attached to myKey.
# The same holds true for this second line.
myKey: My value.
```

Commenting indented keys requires said comments to be indented also.

```
myMap:
  # This comment is indented and attached to myKey.
  # The same holds true for this second line.
  myKey: My value.
```

Last but not least, list-items may also be attached with a comment, residing
right above the item's dash. Due to this feature, a list-item represents a
separate node within the AST, as to be attachable by comments.

```
myList:
  # This comment is attached to the list-item below.
  # The same holds true for this second line.
  - My first list-item
  # And this comment is attached to the list-item that
  # is made up of another list.
  -
    - My second list-item
    - My third list-item
```

From the fact that comments are always attached to an AST-node, two consequences
immediately follow: firstly that an empty file cannot contain comments and secondly,
that there cannot be any trailing comment-lines past the very last key. Both of these
represent cases that serve little to no purpose in real-world scenarios which is why
they remain unsupported; separating into header/footer comment-blocks as YAML does
adds needless case-decisions which once again elevate the complexity of the parser.
