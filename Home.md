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
Goal: detecting if implemented function could be simplified by already available functions
- Input: project
- parsing project and breaking down into smallest functions
  - smallest functions are primitive operator calls, and calls to external libaries
- store functions raw data as sum of smallest functions
- sorting functions by 
  - input/output type
  - number of operations
- Input2: select available function containing code that could be replaced by calling already existing functions 
- Search for duplication:
  - search for same operations (same input/output and operations)
  - split into pairs. Search for functions made out of operations pairs
  - split into sum of three operations. Search ...
  - split into sum of ...
- output replacement reducing highest number of lost operations

## Stretch
- propose names by machine learning out of names of called functions, arguments and function names called with the result

## Work already there
https://github.com/lukhnos/refactorial/
http://llvm.org/viewvc/llvm-project/cfe/trunk/examples/Tooling/RemoveCStrCalls/RemoveCStrCalls.cpp?revision=132374&view=markup&pathrev=132374

## Inspiration
https://www.youtube.com/watch?v=mVbDzTM21BQ
https://www.youtube.com/watch?v=U98rhV6wONo