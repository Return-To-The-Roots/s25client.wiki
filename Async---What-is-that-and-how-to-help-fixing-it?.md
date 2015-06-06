**WORK IN PROGRESS**

# Asyncs

## What is that?

In order to understand what an _Async_ is and why it poses a problem for the game you have to understand how the game works: Each player runs the simultation of the game at their local computer and makes inputs like building a road or attack another player. If you play alone, everything is fine, but if you play with other players their computers also have to know that, for example, you build a road on your computer. As it would be too much data to transfer if the whole state of the game would be constantly transmitted, only the given commands are exchanged between each client. Everything else can be computed from these inputs. This only works if each client obtains the same result for the same inputs. Due to programming errors this might not be the case. This means that two players see different results of the same action. For example, one player attacks another (this command is transmitted), but the attacked player's computer .....

## How to help fixing it?

If you encounter an async state in the game you will be immeadiatly notified and the game is stopped. The hosting player will 

* async logs+savegame
* try to reproduce with minimal (better: no) interaction required
* report



## How to fix it myself?

* look at async log, find obj id
* add code to observe behaviour of object id
* load game, reproduce async
add more code to backtrack source

## Example of finding cause for Async https://github.com/Return-To-The-Roots/s25client/issues/6