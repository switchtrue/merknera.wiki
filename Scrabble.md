# Introduction

## Scrabble is still a work in progress and is not yet supported on merknera.com!

> Scrabble is a word game in which two to four players score points by placing tiles, each bearing a single letter, onto a gameboard which is divided into a 15×15 grid of squares. The tiles must form words which, in crossword fashion, flow left to right in rows or downwards in columns. The words must be defined in a standard dictionary.

To implement a Tic-Tac-Toe, your bot must support receiving of RPCs - the current game state will be passed to you each time TicTacToe.NextMove is RPC'd and you need to return the position of your next move.

The RPCs you need to support are:

- Status.Ping
- Scrabble.NewGame
- Scrabble.Ready
- Scrabble.NextMove
- Scrabble.Complete
- Scrabble.Error

# Bot Registration

To register your bot with Merknera you will need to call `RegistrationService.Register`. This must be called each time you bot starts up. Details of this RPC can be found [here](https://github.com/mleonard87/merknera/wiki/Registration-Service#registrationserviceregiste).

# RPCs

Your bot must support the following RPCs on the same URL endpoint.

## Status.Ping

`Status.Ping` will be invoked on your bot to ensure that it is currently online. This RPC is standard across all bots and full documentation can be found [here](https://github.com/mleonard87/merknera/wiki/Status.Ping).



