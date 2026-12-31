# The real Eternity II puzzle
This is the real eternity ii puzzle instance. See the [json schema](https://github.com/michal-dobrogost/eii-puzzles/blob/main/README.md#schema). There are two files for the real board, you most likely want to use eii.json.

## eii.json
Grey edges are numbered 0.
All other edges get a unique number based on the order they are encountered in the real puzzle tile layout.

## namespace-eii.json
Grey edges are numbered 0.
Edges get a unique number based on the order they are encounted in the real puzzle tile layout and also based on the namespace they are in (internal tile edge or corner/border tile edge). This means that 1 represents both pink-yell-thre and oran-pblue-circ depending on whether this is an internal tile or a corner/border tile.

## Original coordinate system
(The .json files use numbered rows instead for placing the hint tiles)

&nbsp;&nbsp;&nbsp;1 2 3 ... 16\
A\
B\
C\
...\
P

## Starter and hint tile relative locations

Clue4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clue2\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Starter\
Clue1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clue3
