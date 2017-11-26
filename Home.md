# Goal
Often API users do not know about all helper functions and reimplement part of them. There are also cases where code is written in multiple places and extracting that to a helper function would be useful.

This tool detects code duplication. Not only obvious duplication but also  hidden e.g. using different methods but doing the same. The duplication is listed and a possible solution is offered. One solution is usage of already existing functions summarizing the duplicated code. Another solution is creating a helper functions encapsulating that code.

# How it should work
- parsing source to find similar code
 - input: header with methods to find
 - for each method:
  - break down to smallest level ("inline" every function call). This allow to find duplications.
  - find duplicated code
- for duplicated code
  - replace with already existing function summarizing code
  - if no function available proposing new function encapsulating that code

# First implementation
Goal: detecting if implemented new function could be simplified by already available functions
- Input1: project -> output1: DB with available functions
- parsing project and breaking down into smallest functions
 - smallest functions are primitives, operator calls,  external libaries


## Stretch
- propose names by machine learning out of names of called functions, arguments and function names called with the result

## Work already there
https://github.com/lukhnos/refactorial/
http://llvm.org/viewvc/llvm-project/cfe/trunk/examples/Tooling/RemoveCStrCalls/RemoveCStrCalls.cpp?revision=132374&view=markup&pathrev=132374

## Inspiration
https://www.youtube.com/watch?v=mVbDzTM21BQ
https://www.youtube.com/watch?v=U98rhV6wONo